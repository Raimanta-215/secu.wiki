# Situation

<img  alt="image" src="https://github.com/user-attachments/assets/4e4fc9b9-f6df-4d70-8d0f-b68d61763d95" />

## DHCP snooping
Cisco, comme de nombreux fabricants ont introduit la notion de "dhcp-binding" afin de se prémunir contre les serveurs DHCP illégitimes.

Contre mesure de Cisco pour que les demandes DHCP ne puissent pas avoir de réponses d'un autre routeur comme ROGUE qui peut fournir d'autre paramètres
⚠ pas d'authentification nécessaire pour faire un échange DHCP donc n'importe qui peut prétendre être un serveur
⚠ contre DHCP starvation quand RED fait trop de demandes et le routeur loue toutes les IP dispo, les nouvelles demandes seront interceptées par ROGUE

Voici les commandes à exécuter sur SW-01 :

```bash
conf t
  ip dhcp snooping
  no ip dhcp snooping information option
  ip dhcp snooping vlan 1
  interface G0/3
  ip dhcp snooping trust
  ip dhcp snooping limit rate 100
```
Quand DHCP snooping est mit en place, seuls les ports fiables définis peuvent faire des demandes DHCP ou en recevoir, créant une table DHCP binding.

`clear ip dhcp binding *`

## Protection contre les serveurs DHCP illégitimes

Un switch avec DHCP Snooping activé inspecte tous les paquets DHCP sur les ports non-trustés.

Si un paquet DHCP OFFER ou ACK vient d’un port non-trusté, le switch le bloque.

Seuls les serveurs DHCP connectés aux ports trustés peuvent répondre aux clients.

<img alt="image" src="https://github.com/user-attachments/assets/bec0c06e-b87c-4132-ac1b-51f050567071" />

## Commandes

`no ip dhcp snooping information option`

DHCP snooping rajoute un TAG avant d'envoyer les paquet au serveur, cette commande sert à enlever donc le TAG Option82 car il pourrait créer des erreur sur d'autres appareils que Cisco.

`ip dhcp snooping limit rate`

Limite le nombre de paquets par seconde sur le port.

`sh ip dhcp snooping` et `sh ip dhcp snooping binding vlan 1`

<img width="700" height="800" alt="image" src="https://github.com/user-attachments/assets/b4cd0fb9-4e39-466f-97e3-6eb6ec14788b" />


## Limitations

- Dans le réseau même il peut y avoir des erreur de la distribution de DHCP légitimes impossibles à vérifier duplication ou clonage d'un paquet DHCP légitime.
- DHCP snooping assigné par VLAN 
- Ne détecte pas si la la source à une IP mise manuellement 
- Ne protège pas contre macof

# DAI (dynamic arp inspection)

Cisco offre une solution de surveillance des couples adresse MAC - adresse IP baptisée DAI (Dynamic Arp Inspection) qui s’appuie sur le DHCP snooping pour déterminer les couples valides. Si l’environnement réseau n’est pas configuré en DHCP, DAI se réfère à une ACL ARP.

```bash
 ip arp inspection vlan 1 # active DAI sur la vlan
#tout les paquets sont filtrés pour s'assurer que la relation IP - MAC correspondent, ne laissant que les ARP du bon port 

 interface G3/3  
 ip arp inspection trust # port de confiance pour les ARP donc légitime
 exit
```


## Cas : RED plus dans la binding list

DAI bloque les paquets ARP non valides provenant de RED-01, car :

* RED-01 n’a pas de DHCP binding autorisé

* RED-01 envoie des ARP suspects (spoofing / MIMT)

* Le port n’est pas trusté → donc DAI bloque

 RED-01 n’arrive plus à réaliser d’attaques MITM car tout son trafic est bloqué. La table empêche aussi le vol de IP.

```bash
arp access-list VL1-MAC-ALLOW # liste pour définir les règles
  permit ip host 10.10.1.100 host mac 02a8.7775.e023 # autorise les ARP que si la relation IP-MAC est valide
  ex
ip arp inspection filter VL1-MAC-ALLOW # aaplique la liste sur la vlan 1, le reste refusé
```








