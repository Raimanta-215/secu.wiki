# Situation

<img alt="image" src="https://github.com/user-attachments/assets/5e6b4659-cb80-4cd8-916a-b06556daf0f8" />


## [Configs de base](https://github.com/Raimanta-215/secu/wiki/CONFIGS-DE-BASE)

## ROGUE

```bash

en
conf t
hostname ROGUE
ip domain-name formation.lab

ip dhcp pool POOL_ROGUE
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.254
 exit

ip dhcp excluded-address 10.1.0.1 10.1.0.100
ip dhcp excluded-address 10.1.0.150 10.1.0.254
```

## RED 

```bash

network:
  version: 2
  ethernets:
    ens3:
      dhcp4: false
      addresses: [10.1.0.100/24]
      gateway4: 10.1.0.254
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```
⚠ sudo netplan apply

# DHCP flooding

Inondation de requêtes DHCP (DHCP Flooding)

La taille des adresses IP disponibles dans un serveur DHCP est limitée.

• Le pirate inonde le serveur DHCP légitime jusqu’à ce que sa zone de réservation soit saturée.

• Il peut alors active alors un serveur DHCP non autorisé sur le segment.

• Ce serveur DHCP non légitime répond aux requêtes des clients et fournis une adresse de passerelle erronée afin d'intercepter le trafic.

## Situation initiale

Le seul client DHCP est le PC-IT

<img  alt="image" src="https://github.com/user-attachments/assets/2389e8ae-5229-466e-bdb6-5c675765c2bc" />

## Yersinia

Outils de sécurité pour prévenir et analyser les vulnérabilités.
`sudo yersinia -I` --> faire une DHCP starvation

## DHCP starvation

Lancer des DHCP discover pour remplir la table des IP que le RT peut allouer. Une fois la table remplie, les nouvelles demandes sont rejetées.
Yersinia génère des MAC aléatoires pour simuler des machines qui demandent une addr DHCP.

Capture Wireshark qui montre une grande série de DHCP discover.

<img alt="image" src="https://github.com/user-attachments/assets/c6519945-47bf-4a72-8761-4c94102b43e3" />

## Légitimité

Les paquets légitimes ont une MAC addr qui identifie un vrai client pouvant procéder à un échange complet d'offre. 
Les paquets non légitimes sont envoyés avec des MAC addr aléatoires pas logiques et inconnues dans le réseau. Leur fréquence est anormal provenant d'un seul port.

## Installation d'un serveur DHCP pirate, ROGUE

Si PC-IT est redémarré, il va envoyer des broadcast DHCP discover. Comme RT n'a plus de IP à allouer, seul ROGUE pourra répondre à la demande. 

Si dans le réseau il y a 2 serveur DHCP, les clients acceptent la 1er offre et envoient leur DHCP request en broadcast pour faire savoir aux autres serveur qu'il ont eu une offre.

## Type d'attaque et contre-mesures

Cette attaque provoque un Déni de service, DoS.
Pour s'y protéger on met en place DHCP snooping sur le Switch : seuls les ports fiables définis peuvent faire des demandes DHCP ou en recevoir, créant une table DHCP binding.

## IP forwarding via RED

Rogue fournis plusieurs informations en plus de l'IP, comme le default gateway. Celui-ci peut indiquer alors l'IP de RED au lieu de celle du router. Si RED est actif en mode IP frowarding, les trafic sera intercepté par RED et continueront d'avoir accès à Internet.

`echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward`

```bash
ip dhcp pool POOL_ROGUE
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router **10.1.0.100**
 exit
```

Capture des paquets sur RED avec `sudo tcpdump -i ens3` ou WireShark.

## Options Yersinia

<img alt="image" src="https://github.com/user-attachments/assets/b857ae42-005b-4531-bd29-120d0bba89be" />

- Raw : le programme construit ses propres en-tête pour la couche 2 et 3 (MAC, IP, flags, options,..) et les injecte. Crée ainsi des simulations d'attaques différentes en malformant les vrais paquets et évite de passer par la pile OS.
- DHCP rogue server : créer un serveur qui répond aux requêtes DHCP des clients sans autorisation et fournis d'autres paramètres.
- RELEASE: envoie des paquets au serveur DHCP pour relâcher une IP et la rendre dispo dans la Pool des allocations.(Combiné avec ARP spoofing, un machine peut être redirigée vers ROGUE et imposer de nouveaux paramètres)

## Limitations

- La durée du bail fait que l'IP est allouée mais pou rune durée limitée.
- Si il y a plusieurs serveurs DHCP, il faut remplir leurs tables d'allocations à tous.

## Type d'attaque et contre-mesures

C'est une attaque MITM et pour se portéger il faudrait : 
- mettre en place un DHCP snooping sur le SW
- mettre un rate limit de demandes par interface 
- Dynamic ARP Inspection qui associe une IP à une MAC





