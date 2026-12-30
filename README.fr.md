<!-- translated-from: README.md 7ce7e2cbee9bb5f97741dd4c4e54e6a4974c9be2 -->
# lxc-portfwd

[English](README.md) · **Français**

Un petit outil Bash qui redirige des ports de l'**unique IP publique** d'un hôte vers des conteneurs (LXC, VM) placés sur un **pont privé avec NAT** : le cas classique du Proxmox qui n'a qu'une IP.

```console
# lxc-portfwd add 443 10.10.10.100 443 tcp "reverse proxy https"
Added: tcp 443 -> 10.10.10.100:443 (reverse proxy https)

# lxc-portfwd add 2222 10.10.10.101 22 tcp "ssh to a container"
# lxc-portfwd list
PROTO  PUB_PORT   CT_IP            CT_PORT  COMMENT
tcp    443        10.10.10.100     443      reverse proxy https
tcp    2222       10.10.10.101     22       ssh to a container
```

Au lieu d'accumuler des commandes `iptables` qui disparaissent au redémarrage suivant, vous gardez **un petit fichier de configuration**. L'outil reconstruit les règles à partir de lui, à la demande et au démarrage.

## Fonctions

- **Une règle par ligne** dans un simple fichier texte (`proto:port:ct_ip:ct_port:comment`), facile à lire, à comparer et à sauvegarder.
- **Ses propres chaînes iptables seulement** (`LXC_PORTFWD*`) : `apply` ne vide et ne reconstruit que celles-là, sans jamais toucher à vos autres règles de pare-feu. `flush` retire tout ce que l'outil a créé.
- **TCP, UDP ou les deux** pour chaque règle.
- **Hairpin NAT compris** : un conteneur qui appelle votre nom public (résolu en IP publique depuis l'intérieur) atteint quand même le bon conteneur. Sans cela, la réponse contourne le NAT et la connexion expire.
- **Persistant** : une unité systemd réapplique les règles au démarrage.
- **Saisie vérifiée** (ports, adresses IPv4, protocole). Ajouter une règle sur un port qui en a déjà une la remplace.
- **Sans doublon** : lancer `apply` deux fois ne duplique jamais les règles.
- Testé dans un espace de noms réseau jetable (`sudo ./test.sh`) : les tests ne touchent jamais à votre vrai pare-feu.

## Installation

```sh
sudo install -m 755 lxc-portfwd /usr/local/bin/lxc-portfwd
sudo install -m 644 lxc-portfwd.service /etc/systemd/system/lxc-portfwd.service
sudo systemctl daemon-reload
sudo systemctl enable --now lxc-portfwd.service
```

Prérequis : Bash, `iptables` (version historique ou couche nft), `iproute2`, root.

## Configuration

Des variables d'environnement, toutes facultatives (si vous les changez, mettez-les dans l'unité systemd avec `Environment=`) :

| Variable | Défaut | Rôle |
|---|---|---|
| `CONF` | `/etc/lxc-portfwd.conf` | fichier des règles |
| `WAN_IF` | `vmbr0` | interface publique (son adresse IPv4 sert au hairpin NAT) |
| `LAN_NET` | `10.10.10.0/24` | réseau privé de vos conteneurs |

Le fichier de configuration ressemble à [`lxc-portfwd.conf.example`](lxc-portfwd.conf.example). Vous pouvez le modifier à la main puis lancer `lxc-portfwd apply`.

## Commandes

```
lxc-portfwd add <port_public> <ip_ct> [port_ct] [tcp|udp|both] [commentaire]
lxc-portfwd del <port_public> [tcp|udp|both]
lxc-portfwd list
lxc-portfwd apply     # reconstruit les règles iptables depuis le fichier de configuration
lxc-portfwd flush     # retire toutes les règles et chaînes créées par l'outil
```

## Au préalable : le pont privé avec NAT

Cet outil s'occupe du trafic **entrant**. Vos conteneurs doivent aussi pouvoir **sortir**. Sur Proxmox, voici un bloc typique de `/etc/network/interfaces` pour le pont privé :

```
auto vmbr1
iface vmbr1 inet static
	address 10.10.10.1/24
	bridge-ports none
	bridge-stp off
	bridge-fd 0
	post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
	post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
	post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
	post-up   iptables -A FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
	post-down iptables -D FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
	post-up   iptables -A FORWARD -i vmbr0 -o vmbr1 -m state --state RELATED,ESTABLISHED -j ACCEPT
	post-down iptables -D FORWARD -i vmbr0 -o vmbr1 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

Les conteneurs utilisent alors `10.10.10.1` comme passerelle.

## À savoir

- **Ne redirigez que le nécessaire.** Chaque règle expose un port d'un conteneur à Internet. Un reverse proxy (80/443) devant tout le reste suffit en général.
- **`ifreload -a` rejoue les lignes `post-up`** : les règles NAT/FORWARD *ci-dessus* sont alors dupliquées (sans danger, mais pas très propre). Les chaînes de l'outil ne sont pas concernées : `apply` les reconstruit de zéro.
- **Politique `FORWARD`.** Proxmox utilise `ACCEPT` par défaut. Si la vôtre est `DROP`, il faut une règle qui accepte les réponses `RELATED,ESTABLISHED` des conteneurs, comme dans le bloc ci-dessus.
- **IPv4 seulement.** L'IPv6 n'est pas géré (les conteneurs ont en général une IPv6 publique routée, sans NAT).
- **Le hairpin** utilise `CONNMARK` (marque `0x2a`) et l'adresse publique de `WAN_IF`. Si cette interface n'a pas d'adresse IPv4, les règles hairpin sont ignorées.
- Pour déboguer : `iptables -t nat -S LXC_PORTFWD` et `iptables -S LXC_PORTFWD_FWD`.

## Pourquoi pas simplement `iptables` à la main ?

C'est possible. Mais une règle tapée à la main disparaît au redémarrage, personne ne se rappelle pourquoi elle existe, et la règle `FORWARD` s'oublie facilement. Un seul fichier de configuration avec des commentaires, reconstruit par une commande, règle les trois problèmes.

## Licence

MIT
