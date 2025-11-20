# Situation 

<img alt="image" src="https://github.com/user-attachments/assets/1d48a262-0187-4c2b-953d-8922dd1f7317" />

## [Configs de base](https://github.com/Raimanta-215/secu/wiki/CONFIGS-DE-BASE)

## PC-IT

```bash
network:
  version: 2
  ethernets:
    ens3:
      dhcp4: false
      addresses: [10.1.0.1/24]
      gateway4: 10.1.0.254
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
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

⚠ `sudo netplan apply`

# ARP (address resolution protocol)


Protocol permettant de traduire l'IP (couche 3) en adresse MAC, l'adresse du harware (couche 2, data link layer). Protocol sans état donc pas de mécanisme de sécurité pouvant être envoyé par n'importe qui.

<img alt="image" src="https://github.com/user-attachments/assets/51cc5da5-6d61-4087-9be5-2c0599bcb557" />

Reverse ARP: quand une nouvelle machine demande une IP dans un réseau LAN.

Inverse ARP: à partir de la MAC trouver l'IP (// ATM cash). ARP envoyé avant pour trouver la machine cible qui va compléter à la fin le ICMP (Internet control message protocol)

# ARP Spoofing 

RED envoie des fausses ARP au routeur et à la cible en se faisant passer pour les interlocuteurs. Redirectionne le trafic pour qu'ill passe d'abord par lui avant d'arriver à destination via ces broadcast ARP

 * À IT-01, il dit : "Je suis 10.1.0.254 (le routeur)".
 * À RT-01, il dit : "Je suis 10.1.0.1 (la victime)".

## Situation initiale

`arp -n` sur RED et IT 

<img alt="image" src="https://github.com/user-attachments/assets/7c7ff40e-091e-448c-b294-9d1b3b3754d6" />

`sh ip arp` sur RT-01 

<img  alt="image" src="https://github.com/user-attachments/assets/8ec3af7b-839b-4e6a-9c0c-1d5d05817eeb" />

**Les tables ARP sont correctement reliant les IP aux bonnes MAC.**

## Q3 Dans un fonctionnement standard quel trafic peut être intercepté par un terminal ?

Interceptions par un terminal standard:

- Le trafic de ses propres communications et qui lui sont destinés (DNS, ping,..)
- Les broadcast envoyé à tout le réseau (ARP, DHCP discoevr,..)
- Le multicast du groupe auquel il appartient

## IPv4 forwarding sur RED

`echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward`

Sans le forwarding actif, RED agit comme un simple terminal et ne lit que ce qui lui est destiné
Avec forwarding, il se comporte comme un routeur et relaie ce qui lui est pas destiné --> un PC du LAN peut utiliser RED en tant que gateway pour quand même accéder à Internet .
⚠ Fait passer les paquets d'une interface à une autre, ne remplace pas la NAT.

## Intercepter le trafic 

<img  alt="image" src="https://github.com/user-attachments/assets/e8141047-98c1-422c-a13e-338eb4f0663a" />

`sudo arpspoof -i ens3 -t 10.1.0.1 -r 10.1.0.254` --> IP cible et IP gateway et intercepte le trafic dans les deux sens 

<img  alt="image" src="https://github.com/user-attachments/assets/573f64a5-b48c-4af7-ad43-a81db727df4c" />

## Limites 

- Il peut y avoir de la concurrence avec la machine légitime, RT peut recevoir les ARP de la machine légitime mais aussi de RED ce qui crée des incohérences --> le plus rapide et plus proche est traité
- Champs d'action seulement dans la LAN, pas sur système distant
- RED est poussé à envoyer des ARP falsifiés en continue sinon la table ARP de la cible se rétablit, validité non assurée
- Anomalies présentes dans les tables de la victime, une même MAC pour deux IP différentes dans la table ARP.

<img  alt="image" src="https://github.com/user-attachments/assets/ccc29526-ee6c-4fce-9ed1-ab5c9c192d98" />

## Type d'attaque et contre-mesures

Man-in-the-Middle (MITM) par empoisonnement du cache ARP (ARP Cache Poisoning).


Contre-mesures :

1.Dynamic ARP Inspection (DAI): commutateur vérifie la validité de chaque ARP si ils correspondent bien à la MAC et IP valides.








