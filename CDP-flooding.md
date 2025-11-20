# Situation

<img width="1597" height="915" alt="image" src="https://github.com/user-attachments/assets/d1e15617-b9da-4cef-973e-c4812161315f" />

# CDP flooding

- Le protocole CDP est activé par défaut sur la plupart des routeurs et des commutateurs Cisco.
- Il est préférable de désactiver CDP sur les périphériques sur lesquels ce protocole est inutile.

```bash
interface range fastEthernet 0/1-18 
  no cdp enable # désactive CDP par interface 
no cdp run # désactive CDP partout
```
## Situation initiale

<img width="756" height="286" alt="image" src="https://github.com/user-attachments/assets/39e7d120-92e9-4a25-9422-6cd0c2c2b5b5" />

## Attaque CDP avec Yersinia

Un seul paquet envoyé

<img width="612" height="608" alt="image" src="https://github.com/user-attachments/assets/fc1edb7e-7420-49a0-896b-3e1ebd49b2e8" />

CDP flooding

<img width="655" height="247" alt="image" src="https://github.com/user-attachments/assets/fc6f14a6-1198-4cc2-98a5-e8f46827327d" />


On va remarquer la la liste `sh cdp neighbour` va se remplir jusqu'à surcharger le routeur et le faire planter .

<img width="873" height="700" alt="image" src="https://github.com/user-attachments/assets/9c4415d4-9a07-47af-adda-623f3089cb1b" />

Une surcharge peut être visualisée avec `sh processes cpu history` une fois l'attaque finie et le routeur rétablit.

<img width="1190" height="478" alt="image" src="https://github.com/user-attachments/assets/f8663685-f899-4569-98a0-d648fcf85222" />

Les captures montrent un grand nombre de paquets CDP vers le routeur.

<img width="1107" height="409" alt="image" src="https://github.com/user-attachments/assets/b93ddb15-59fd-421f-810d-ebf13c8102b1" />

## Limitations

- Fonctionne que sur le matériel Cisco
- S'applique par VLAN dans un segment local

## Type d'attaque et contre-mesures

Elle crée un DoS car le routeur met beaucoup de temps à analyser chaque paquet CDP entrant.
Il faut donc désactiver CDP sur les ports inutiles de type access, voire utiliser LLDP à la place qui est universel.