# PIDs du bus OBD 29 bits, classés par ECU

Renault 5 E-Tech 2026, finition techno, batterie 52 kWh. Classement du scan
bruteforce Pelican PID Detector du 16/12/2026 (`Scan OBD 29 bits.zip`).

Mise à jour du 19/12/2026 : les lignes du superviseur (`DA`) et du chargeur
(`DD`) intègrent les relevés en direct faits avec Car Scanner (roulage, états
annoncés, charge rapide et charge alternative). Les attributions confirmées,
corrigées ou retirées sont détaillées dans
[../bilan-2026-12-19.md](../bilan-2026-12-19.md) ; la colonne « Source ou
raison » de chaque ligne modifiée cite ces relevés. Les six autres
calculateurs en sont restés au scan à l'arrêt du 16/12/2026.

Ce document ne modifie pas `signalsets/v3/default.json`. Il sert à orienter la
suite de l'investigation : quoi publier tel quel, quoi vérifier en roulage, quoi
chercher.

## Résultat en chiffres

8 calculateurs répondent sur le bus 29 bits, pour 2 761 PIDs en service 22.
Le service 21 est refusé partout (NRC 0x11, service non supporté).

| ECU | Calculateur | PIDs | Identifiés | Probable fort (4-5) | Probable moyen (3) | Probable faible (1-2) | Inconnus | Détail |
|---|---|---|---|---|---|---|---|---|
| DB | BMS batterie de traction (LBC) | 428 | 306 | 6 | 16 | 11 | 89 | [ecu-db-bms-lbc.md](ecu-db-bms-lbc.md) |
| DC | BMS secondaire, isolement (LBC2) | 93 | 56 | 6 | 7 | 1 | 23 | [ecu-dc-bms-lbc2.md](ecu-dc-bms-lbc2.md) |
| DA | Superviseur VE (HEVC, Bosch) | 1 040 | 95 | 15 | 40 | 60 | 830 | [ecu-da-hevc.md](ecu-da-hevc.md) |
| DD | Chargeur + DC/DC (BCCM, EVTECH) | 133 | 30 | 9 | 12 | 31 | 51 | [ecu-dd-chargeur-dcdc.md](ecu-dd-chargeur-dcdc.md) |
| DF | Onduleur / moteur (Vitesco) | 663 | 170 | 10 | 11 | 21 | 451 | [ecu-df-onduleur.md](ecu-df-onduleur.md) |
| 2D | ABS / ESC (Continental MK C2) | 204 | 10 | 141 | 10 | 3 | 40 | [ecu-2d-abs-esc.md](ecu-2d-abs-esc.md) |
| 98 | HVAC2, second calculateur thermique (Denso probable) | 82 | 15 | 8 | 1 | 15 | 43 | [ecu-98-hvac2.md](ecu-98-hvac2.md) |
| D4 | Passerelle sécurisée (Bosch S-GW) | 118 | 15 | 10 | 2 | 2 | 89 | [ecu-d4-passerelle.md](ecu-d4-passerelle.md) |
| | Total | 2 761 | 697 | 205 | 99 | 144 | 1 616 | [pids-29bits.csv](pids-29bits.csv) |

Sur l'onduleur, 135 des 170 identifiés sont des masques « DIDs supportés », sans
valeur métier. Le fichier CSV reprend toutes les lignes pour tri et filtrage.

## Ce qu'il faut retenir

1. Les deux BMS (DB et DC) utilisent la même famille de DIDs que la Zoe Ph2.
   Les noms CanZE et OBDb s'appliquent, les longueurs concordent et les valeurs
   décodées sont cohérentes entre elles : 92 cellules à 3,88 V pour 357,2 V de
   pack, 31,4 kWh disponibles à 59,9 % de SOC utilisateur, soit 52,5 kWh à 100 %.
2. Le superviseur (DA) et l'onduleur (DF) ne suivent pas la Zoe. Ils répondent
   à des numéros de DID que CanZE connaît, mais avec d'autres longueurs et des
   valeurs incohérentes une fois décodées. Aucun nom Zoe n'a donc été repris
   pour ces deux calculateurs. C'est là que se trouve l'essentiel de
   l'inconnu (1 379 PIDs) et le travail de roulage.
3. L'ABS (2D) suit la Zoe Ph2 (CanZE ABS-VDC) et les Nissan d'OBDb, longueur
   identique pour 148 DIDs. L'odomètre interne `224B06` donne 5 136,31 km,
   comme le BMS. Classé « probable fort » et non « identifié », car presque
   rien ne bouge à l'arrêt et deux formules Zoe donnent des valeurs impossibles
   (`224B0C` vitesse de lacet, `22012F` tension d'alimentation) : les échelles
   sont à revalider une par une en roulage.
4. Trois commandes du fork ne répondent pas sur cette voiture : `DADA 222003`
   (vitesse), `2220FE` et `2221CC`. Le HEVC n'a aucun DID en 20xx ou 21xx.
   Cinq commandes `DADB` du fork sont aussi absentes : 22912E, 2291C9, 2291EF,
   2291F0, 22925A (ventilateur). Les 145 autres commandes `DADB` répondent en
   2026, alors que leur `dbgfilter` les limite à 2025.
5. Deux formules du fork semblent fausses pour cette batterie :
   `229005` (/100 donne 35,72 V, la bonne échelle est /10, soit 357,2 V) et
   `229006` (/69632 donne 5,25 V, la valeur est la somme des cellules en /1024).
6. La voiture était branchée en AC pendant tout le scan, avec une limite de
   charge réglée à 60 % (confirmé par le propriétaire). La charge était donc terminée :
   courant batterie proche de zéro, SOC utilisateur à 60 %, DC/DC actif.
   Conséquences : les PIDs du chargeur (DD) montrent un état « branché, secteur
   présent, sans puissance », le chargeur lit 230,5 V (`DADD 225000`) et
   `DADA 22502E` vaut 60, la consigne. Il manque un relevé débranché et un
   relevé en charge active pour séparer ce qui dépend du branchement.

## Métriques utiles à ABRP

| Métrique | Commande | Décodage | Valeur lue | Confiance |
|---|---|---|---|---|
| SOC utilisateur | `DADB 229002` | raw/100 % | 59,87 % | Identifié |
| SOC réel | `DADB 229001` | raw/100 - 3 % | 63,08 % | Identifié |
| SOC affiché (OBD) | `DADA 22F45B` ou mode 01 PID 5B | raw/2,55 % | 60,0 % | Identifié |
| SOH | `DADB 229003` | raw/100 % | 99,87 % | Identifié |
| Tension HT | `DADB 229005` | raw/10 V | 357,2 V | Identifié, formule du fork à corriger |
| Courant HT | `DADB 229284` | -(raw signé)/1000 A | -0,5 à +7,8 A | Identifié, signe confirmé en roulage et en charge |
| Courant HT, autre mesure | `DADB 22900D` | (raw - 48000) x 0,025 A | 0,175 A | Identifié (CanZE) |
| Énergie disponible | `DADB 2291C8` | raw/1000 kWh | 31,44 kWh | Identifié |
| Puissance de charge max admise | `DADB 229018` | raw/100 kW | 43,48 kW | Identifié (CanZE) |
| Puissance max en décharge / en régénération | `DADB 22900F` / `22900E` | raw/100 kW | 175,8 / 84,7 kW | Identifié (CanZE) |
| Température batterie moyenne, mini, maxi | `DADB 229012`, `229013`, `229014` | raw/16 - 40 °C | 16,6 / 16,4 / 17,4 °C | Identifié |
| Température d'entrée du liquide batterie | `DADB 2291CD` | raw/16 - 40 °C | 18,9 °C | Identifié |
| 12 sondes de température modules | `DADB 229131` à `22913C` | raw/16 - 40 °C | 16,4 à 17,4 °C | Identifié |
| Tensions des 92 cellules | `DADB 229021` à `22907E` | raw/1024 V | 3,877 à 3,889 V | Identifié |
| Odomètre | `DADB 22925F` | raw/100 km | 5 136,31 km | Identifié |
| Odomètre (OBD) | `DADA 22F4A6` | raw/10 km | 5 136,3 km | Identifié |
| Énergie chargée, déchargée, régénérée (cumul) | `DADB 229243`, `229245`, `229247` | raw/1000 kWh | 1 043,6 / 1 266,7 / 331,8 kWh | Identifié |
| Température extérieure | `DADA 22F446` | raw - 40 °C | 14 °C | Identifié (PID OBD) |
| Vitesse véhicule | `DA2D 224B04` | raw/100 km/h | 0 | Confirmé en roulage le 19/12/2026 (distance intégrée égale au compteur) |
| Vitesse véhicule (OBD) | `DADA 22F40D` | raw km/h | 0 | Identifié, confirmé en roulage le 19/12/2026 |
| Vitesses des 4 roues | `DA2D 224B00` à `224B03` | raw/100 km/h | 0 | Probable 4/5 |
| Tension 12 V | `DADB 229011` | raw/1024 V | 12,92 V | Identifié |
| Sortie DC/DC : tension, courant | `DADD 223004`, `223005` | raw/1000 V, raw/10 A | 13,45 V / 26,5 A | Tension identifiée le 19/12/2026, courant probable 3/5 ; `223006` n'est pas la puissance |
| Tension secteur, en charge alternative | `DADD 225000` | raw/10 V | 230,5 V | Identifié le 19/12/2026 (0 hors charge) |
| Charge en cours, type de charge | `DADA 22304B`, `DADA 22305A` | 1 en charge ; 1 alternatif, 2 continu | 0 | Probable 3/5 |
| Consigne de SOC de fin de charge | `DADA 22502E` | raw % | 60 % | Probable 4/5 |
| Historique des 10 dernières charges | `DADA 223063` à `223070` | tables de 10 valeurs | voir le fichier DA | Probable 3 à 4/5 |

Il manque encore, pour ABRP : la puissance et le couple moteur, le régime,
l'état de charge en cours (AC ou DC, puissance réelle), le rapport engagé, la
consommation du chauffage et de la climatisation (la climatisation habitacle
est sur le bus 11 bits, en 744). Ces grandeurs sont à zéro ou
figées à l'arrêt, elles se cachent dans les inconnus de DA, DF, DD et 98.

## Méthode de classement

Extraction : les réponses brutes de la base `db.sqlite` du scan ont été
réassemblées (ISO-TP) et rattachées à leur calculateur. Chaque PID a été lu une
ou deux fois à quelques secondes d'écart, sauf sur le BMS (jusqu'à 12 lectures
sur 7 h 30).

Statuts :

- **Identifié** : le DID figure dans une source ouverte pour le même calculateur
  de la même famille, avec la même longueur de réponse, ou il relève d'une norme
  (ISO 14229, SAE J1979), ou sa structure a été vérifiée sur le scan.
- **Probable**, avec un indice de 1 à 5 :
  - 5 ou 4 : source ouverte concordante sur un calculateur voisin, ou
    recoupement entre deux calculateurs ou deux instants ;
  - 3 : la valeur décodée égale une mesure connue au même moment (tension HT,
    odomètre, temps absolu) ;
  - 2 ou 1 : la valeur tombe dans la plage plausible d'une grandeur, sans autre
    preuve. Un octet entre 50 et 62 lu comme une température en fait partie :
    c'est une piste, pas un résultat.
- **Inconnu** : rien de tout cela. La remarque indique ce qui est visible :
  tout à zéro, ASCII, table, valeur qui varie.

Sources croisées, à leur révision du 16/12/2026 :

- ce fork, `signalsets/v3/default.json` (5baab73) ;
- OBDb : Renault (b39e2df), Renault-Scenic (d37b904), Renault-ZOE (f02a4e9),
  Renault-Captur, Renault-Clio, Renault-Symbioz, Dacia-Spring (e1c67cf),
  Nissan-Ariya (497107e), Nissan-Qashqai, Nissan-X-Trail, Nissan-Juke ;
- CanZE (e9554a6), fichiers `ZOE_Ph2/*_Fields.csv` : LBC, LBC2, ABS-VDC,
  EVC, INV-ME, BCB-OBC, S-GW3 ;
- OBDb/Renault-Megane-E-Tech ne contient que le tableau de bord en 11 bits,
  rien d'exploitable ici.

Valeurs de recoupement relevées sur le BMS pendant le scan : SOC réel 63,0 à
64,2 %, SOC utilisateur 59,9 à 60,2 %, tension HT 356,5 à 358,7 V, 12 V de 12,9
à 14,8 V, batterie de 13 à 18 °C, odomètre 5 136,31 km, temps absolu 199 724 à
199 989 min.

## Limites du scan

- Voiture à l'arrêt, une seule situation. Tout ce qui vaut zéro peut être une
  grandeur dynamique.
- Session de diagnostic par défaut uniquement : ce scan n'a demandé aucune
  ouverture de session aux 8 calculateurs 29 bits (le seul `10 C0` du journal
  vise le tableau de bord 743, qui le refuse). Une session étendue `10 03`
  peut ouvrir d'autres DIDs ; à ne tenter qu'en lecture.
- Les décomptes incluent les DIDs dont la réponse positive est arrivée
  tronquée. Sans eux : DA 1 020, DF 661, 98 80, D4 52.
- Réponses multi-trames tronquées, à relire : 66 sur la passerelle D4 (la
  plupart de ses DIDs longs), 20 sur DA (3146, A147 à A16B, E137, E18D, E191,
  FD00, FD02 à FD04), 2 sur 98 (FD00, FE06), 2 sur DF (EBFE, FD68).
- DIDs qui existent mais refusent la lecture : sur 2D, 4BD0 à 4BD4 et F0A2
  (NRC 0x22, conditions non remplies) ; sur DA, 84 DIDs de la plage F4xx et
  FD05 à FD0D (NRC 0x10).
- Le VIN, les numéros de série des calculateurs et de la batterie, et les blocs
  opaques de 256 octets sont masqués dans ces fichiers, le dépôt étant public.

## Pistes pour la suite

1. Convertir les inconnus de DA, DF, DD et 98 en signaux `UNK_` dans une branche
   du fork, puis enregistrer un roulage et une charge avec Pelican. Priorité aux
   PIDs de 2 et 4 octets qui varient déjà à l'arrêt.
2. Quatre situations suffisent pour trier la majorité : voiture débranchée à
   l'arrêt (pour comparer à ce scan), roulage avec accélérations et
   régénération, charge AC en cours, charge DC. Ajouter un essai
   chauffage et climatisation à l'arrêt pour 98 et DD.
3. Confirmer le signe du courant `229284` et l'échelle de `22900D` en charge.
4. Relire les réponses tronquées de D4 et DA avec le contrôle de flux activé.
5. Corriger `229005` et `229006`, ouvrir les commandes `DADB` à 2026 et retirer
   ou filtrer les trois commandes `DADA` qui ne répondent pas, une fois le
   classement validé.
