# Situation

<img alt="image" src="https://github.com/user-attachments/assets/79e2dfb4-4bb6-4b34-a4e6-51df0f1f390e" />

# MAC addr flooding

Inondation d’adresses MAC (Mac Address Flooding)
La taille des tables d’adresses MAC d'un commutateur est limitée
(exemple : Catalyst 2960 = 8192 MAC).
Si un pirate inonde d'adresses MAC le commutateur jusqu’à ce que la table d’adresses MAC soit saturée.

• Le commutateur passe alors en mode fail-open (concentrateur) et diffuse des paquets à tous les ordinateurs du réseau.
fail-open = service reste joignable mais faible sécu et laisse passer le trafic sur tout les ports

• La personne malveillante peut alors voir tout le trafic passant sur le concentrateur pour un même VLAN

## Situation initiale 

`sh mac address-table dynamic`

`sh mac address-table count`

<img alt="image" src="https://github.com/user-attachments/assets/a088fc3d-12d2-41f2-add6-811e6d04673f" />


## Attaque macof via DHCP starvation

`sudo macof -i ens3 -x 1`

<img  alt="image" src="https://github.com/user-attachments/assets/c27c6023-c409-44d9-9de8-aa98408534b3" />

Après l'attque on peut voir que la table se remplie cependant, il faut un nombre très grand de fausses MAC pour remplir une table MAC d'un SW.

<img alt="image" src="https://github.com/user-attachments/assets/f3cd0d41-ab19-4311-be92-fac974ed116b" />

## Légitimité

Chaque fabricant a un préfixe MAC (les 3 premiers octets), exemple :

* Cisco → 00:1B:54

* Intel → 3C:5A:B4

* Dell → F0:1F:AF

* Lenovo → A0:36:9F

Les MAC générées aléatoirement ont souvent :

* aucun OUI connu 
* des préfixes totalement aléatoires

## Type d'attaque et contre-mesures

Cette attaque mène à un DoS et il nécessite donc de mettre en place : 
- Port security pour limiter le nombre de MAC par port 
```bash
interface g0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky

```
- Séparation en VLAN 
- Désactiver les port pas utilisés
