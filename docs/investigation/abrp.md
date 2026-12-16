# Configuration ABRP (OBD PID editor)

Objectif : une configuration fiable de l'éditeur de PIDs OBD d'A Better
Routeplanner pour la Renault 5 E-Tech 2026 (52 kWh), tirée des décodages
validés du dépôt. Lecture seule (service UDS `22`).

État au 16/12/2026 : proposition rédigée, pas encore essayée sur la voiture.

## Sources

- Aide ABRP, « OBD PID editor » :
  <https://abrp.featurebase.app/en/help/articles/2478825-obd-pid-editor>.
  La page décrit seulement le chemin dans l'application (Réglages, véhicule,
  connexions, éditeur, « Test Pids »). Elle ne dit rien du format.
- Dépôt public des listes de PIDs d'ABRP, `Iternio-Planning-AB/ev-obd-pids` :
  <https://github.com/iternio/ev-obd-pids>. Le README donne la structure d'une
  liste et la syntaxe des équations. La liste `renault/zoe2.json` (Zoe Ph2,
  même famille de BMS que la R5) sert de modèle.
- Clés de télémétrie : documentation de l'API Telemetry d'ABRP,
  <https://documenter.getpostman.com/view/7396339/SWTK5a8w>.
- Décodages : `signalsets/v3/default.json`, `tests/test_cases/2026/` et
  `pids-29bits/` de ce dépôt.

## Ce qu'ABRP sait faire

Une liste ABRP a trois parties :

- `init_commands` : commandes envoyées une fois à l'adaptateur ELM327.
- `data_commands` : commandes envoyées en boucle, dans l'ordre.
- un bloc par clé de télémétrie : la commande dont il lit la réponse, une
  équation, une valeur minimale et une valeur maximale.

Équations (README d'ABRP) : `A`, `B`, `C`… sont les octets de données de la
réponse, `A` étant le premier octet après l'écho `62 xx xx`. Opérateurs
`* / + -`, comparaisons, `<<`, `>>`, et les fonctions `Signed(A)` (octet signé
sur 8 bits), `Int16(A,B)`, `Int24(A,B,C)`, `{A:n}` (bit n de l'octet A). Il
n'y a pas de fonction 32 bits signée, et une équation ne lit qu'une seule
commande : on ne peut pas multiplier une tension et un courant lus par deux
commandes.

### Plusieurs calculateurs : oui, par des commandes AT dans la boucle

L'en-tête n'est pas un champ de la commande. La liste officielle de la Zoe Ph2
interroge pourtant deux calculateurs en plaçant les commandes AT dans
`data_commands` :

```
ATSHDADAF1, ATCRA18DAF1DA, ATFCSH18DADAF1, 222003, 2220FE, 2221CC,
ATSHDADBF1, ATCRA18DAF1DB, ATFCSH18DADBF1, 2291C8, 229003, 229001, 229002
```

ABRP peut donc lire plusieurs calculateurs, à condition de rebasculer
l'en-tête, le filtre de réception et l'en-tête de contrôle de flux à chaque
changement, et de rétablir le premier calculateur en tête de boucle. Les
commandes d'initialisation seules ne suffisent pas : elles ne fixent qu'un
calculateur.

Deux réserves :

- Le propriétaire indique (16/12/2026) que l'éditeur de l'application accepte
  les commandes `AT…` dans « Commandes de récupération ». Il reste à voir les
  valeurs des deux calculateurs remonter sur la voiture avec « Test Pids ».
- Chaque bloc porte un champ `ecu`, mais la liste Zoe Ph2 le renseigne de façon
  incohérente (`soc` lu sur `229002` avec `ecu: DADAF1`). Il ne semble pas
  servir au routage : c'est l'ordre des commandes qui compte.

Chaque bascule coûte trois commandes AT par tour de boucle. Une configuration
limitée au BMS reste la plus rapide et la plus sûre.

## Configuration actuelle du propriétaire

Initialisation : `ATZ`, `ATE0`, `ATAL`, `ATCP18`, `ATSP7`, `ATFCSD300000`,
`ATFCSM1`, `ATSHDADBF1`, `ATCRA18DAF1DB`, `ATFCSH18DADBF1`.

Boucle : `2291C8`, `229003`, `229013`, `229014`, `229002`, `229284`, `229006`.

Clés déjà attribuées (grisées dans le sélecteur) : `soe`, `soh`,
`batt_temp_min`, `batt_temp_max`, `soc`, `current`, `voltage`.

### Verdict

- L'initialisation est correcte : CAN 29 bits à 500 kbit/s, priorité `18`,
  BMS `DB`, contrôle de flux manuel. C'est celle de la liste Zoe Ph2, sans le
  `1003`, inutile ici (le BMS répond en session par défaut).
- Les sept commandes répondent toutes sur la voiture 2026 et les clés
  attribuées sont les bonnes. `2291C8` est bien une énergie disponible (`soe`)
  et non une capacité : la liste Zoe d'ABRP la range sous `kwh_charged`, ce qui
  est une erreur à ne pas reprendre.
- Les valeurs de l'écran « Données temps réel » sont cohérentes entre elles :
  73 % et 37 kWh donnent 50,7 kWh à 100 %, 370 V font 4,02 V par cellule sur
  92 cellules, 0,1 % de dégradation correspond à un SOH de 99,9 %.
- Les équations, relevées le 16/12/2026 sur l'application, sont toutes
  conformes aux décodages du dépôt (tableau ci-dessous). Seule réserve : le
  minimum de `voltage` à 300 V, trop haut pour un pack de 92 cellules en fin
  de décharge (276 V à 3,0 V par cellule) ; 250 V est plus sûr.
- Manquent : l'odomètre (ABRP le reçoit d'une autre source avec plusieurs
  heures de retard), l'énergie chargée, la vitesse et la température
  extérieure.

### Équations relevées dans l'application

L'éditeur de l'application n'écrit pas les fonctions comme le README d'ABRP :
les octets sont séparés par deux-points et une fonction `INT32` existe.
Chaque PID a aussi un type (`Number` ou `Boolean`) et une table
« Associations ». Aucun champ ne désigne le calculateur.

| Commande | Clé | Équation | Min | Max |
|---|---|---|---|---|
| `2291C8` | `soe` | `INT24(A:B:C)` | 0 | 90000 |
| `229003` | `soh` | `0.01*INT16(A:B)` | 50 | 105 |
| `229012` | `batt_temp` | `INT16(A:B)/16-40` | -40 | 80 |
| `229013` | `batt_temp_min` | `INT16(A:B)/16-40` | -40 | 80 |
| `229014` | `batt_temp_max` | `INT16(A:B)/16-40` | -40 | 80 |
| `229006` | `voltage` | `0.0009765625*INT32(SIGNED(A):B:C:D)` | 300 | 480 |
| `229284` | `current` | `0.001*INT32(SIGNED(A):B:C:D)*-1` | -2000 | 2000 |
| `229002` | `soc` | `0.01*INT16(A:B)` | -5 | 105 |

`soe` est envoyé en Wh, sans le facteur 0,001, et l'écran « Données temps
réel » affiche bien 37 kWh : ABRP semble attendre des Wh pour cette clé. À ne
pas « corriger » sans essai. Les équations de la section suivante sont écrites
dans la syntaxe du README ; dans l'application, préférer la forme
`INT16(A:B)`, `INT32(A:B:C:D)` déjà en place.

## Configuration proposée

### Étape 1 : BMS seul

Initialisation : inchangée.

Boucle, les valeurs rapides d'abord :

```
229002, 229284, 229006, 2291C8, 229013, 229014, 229003, 22925F, 229243
```

| Clé | Commande | Équation | Min | Max | Contrôle sur un relevé 2026 | Confiance |
|---|---|---|---|---|---|---|
| `soc` | `229002` | `0.01*(A*256+B)` | -5 | 105 | `1763` = 59,87 % (60 % affichés) | Validé |
| `current` | `229284` | `-0.001*(Signed(B)*65536+C*256+D)` | -400 | 600 | `FFFFF75E` = 2,21 A | Échelle validée, signe probable |
| `voltage` | `229006` | `(B*65536+C*256+D)/1024` | 200 | 450 | `000594E0` = 357,2 V | Validé |
| `soe` | `2291C8` | `0.001*(A*65536+B*256+C)` | 0 | 60 | `007AD3` = 31,44 kWh | Validé |
| `batt_temp_min` | `229013` | `(A*256+B)/16-40` | -40 | 80 | `0387` = 16,4 °C | Validé |
| `batt_temp_max` | `229014` | `(A*256+B)/16-40` | -40 | 80 | `0397` = 17,4 °C | Validé |
| `soh` | `229003` | `0.01*(A*256+B)` | 0 | 110 | `2703` = 99,87 % | Validé |
| `odometer` | `22925F` | `0.01*(A*16777216+B*65536+C*256+D)` | 0 | 1000000 | `0007D65F` = 5 136,31 km | Validé (un relevé) |
| `kwh_charged` | `229243` | `0.001*(A*16777216+B*65536+C*256+D)` | 0 | 1000000 | `000FEC6F` = 1 043,57 kWh | Probable, à suivre pendant une charge |

Remarques :

- Courant. ABRP attend un courant positif quand la batterie débite et négatif
  en charge. Le brut du BMS est de signe inverse, d'où le `-`. `Signed(B)`
  étend le signe sur 24 bits (plus ou moins 8 388 A), ce qui évite un calcul
  sur 32 bits qu'ABRP n'offre pas. Indice pour le signe : voiture branchée,
  charge terminée, le convertisseur 12 V tirait environ 1 A et le courant
  décodé était positif (1,6 à 7,8 A). Ce n'est pas une preuve.
- Puissance. Aucune commande du BMS ne donne la puissance, et une équation ne
  peut pas croiser deux commandes. ABRP l'affiche déjà sans que la clé `power`
  soit attribuée : il la calcule à partir de `voltage` et `current`. Un signe
  de courant faux fausse donc aussi la puissance et la consommation calibrée.
- Tension. `229006` (somme mesurée des cellules) est préférée à `229005`, que
  le signalset nomme tension à vide.
- Option : `batt_temp` sur `229012` (température moyenne), même équation que
  le mini et le maxi. `soc_bms` sur `229001` avec `0.01*(A*256+B)-3` (SOC réel,
  63,1 % pour 60 % affichés).

### Étape 2 : ajouter le superviseur (`DA`), à essayer ensuite

Boucle :

```
ATSHDADBF1, ATCRA18DAF1DB, ATFCSH18DADBF1,
229002, 229284, 229006, 2291C8, 229013, 229014, 229003, 22925F, 229243,
ATSHDADAF1, ATCRA18DAF1DA, ATFCSH18DADAF1,
22F40D, 22F446
```

| Clé | Commande | Équation | Min | Max | Relevé | Confiance |
|---|---|---|---|---|---|---|
| `vehicle_reported_speed` | `22F40D` | `A` | 0 | 255 | `00` = 0 km/h | Identifié, jamais lu en roulant |
| `ext_temp` | `22F446` | `A-40` | -40 | 80 | `36` = 14 °C | Identifié |

Si les valeurs ne remontent pas avec les commandes AT dans la boucle, rester à
l'étape 1 : ABRP prend la vitesse du GPS du téléphone.

### Non couvert

`is_charging`, `is_dcfc`, `is_parked` et `capacity` : aucun DID identifié à ce
jour. L'état de charge en cours (AC ou DC) est à chercher sur `DA` et `DD`
avec les relevés en charge du protocole d'essais.

## Vérifications à faire sur la voiture

1. Unité de `soe` : confirmer que la valeur affichée reste juste (Wh envoyés).
2. Signe du courant : en roulant à vitesse stabilisée, `current` et la
   puissance doivent être positifs ; en charge et en régénération, négatifs.
3. `kwh_charged` : noter la valeur avant et après une charge et comparer à
   l'énergie annoncée par la borne (la valeur est côté batterie, donc un peu
   plus faible).
4. Étape 2 : « Test Pids » avec les commandes AT dans la boucle, puis comparer
   `vehicle_reported_speed` au compteur.

## Liste au format ABRP (étape 1)

Pour mémoire, au format du dépôt `ev-obd-pids`. Non proposée à ABRP.

```json
{
  "init_commands": {
    "command": ["ATZ", "ATE0", "ATAL", "ATCP18", "ATSP7", "ATFCSD300000",
                "ATFCSM1", "ATSHDADBF1", "ATCRA18DAF1DB", "ATFCSH18DADBF1"]
  },
  "obd_protocol": "7",
  "data_commands": {
    "command": ["229002", "229284", "229006", "2291C8", "229013", "229014",
                "229003", "22925F", "229243"]
  },
  "soc": {"equation": "0.01*(A*256+B)", "minValue": "-5", "maxValue": "105", "type": "Number", "command": "229002", "ecu": "DADBF1"},
  "current": {"equation": "-0.001*(Signed(B)*65536+C*256+D)", "minValue": "-400", "maxValue": "600", "type": "Number", "command": "229284", "ecu": "DADBF1"},
  "voltage": {"equation": "(B*65536+C*256+D)/1024", "minValue": "200", "maxValue": "450", "type": "Number", "command": "229006", "ecu": "DADBF1"},
  "soe": {"equation": "0.001*(A*65536+B*256+C)", "minValue": "0", "maxValue": "60", "type": "Number", "command": "2291C8", "ecu": "DADBF1"},
  "batt_temp_min": {"equation": "(A*256+B)/16-40", "minValue": "-40", "maxValue": "80", "type": "Number", "command": "229013", "ecu": "DADBF1"},
  "batt_temp_max": {"equation": "(A*256+B)/16-40", "minValue": "-40", "maxValue": "80", "type": "Number", "command": "229014", "ecu": "DADBF1"},
  "soh": {"equation": "0.01*(A*256+B)", "minValue": "0", "maxValue": "110", "type": "Number", "command": "229003", "ecu": "DADBF1"},
  "odometer": {"equation": "0.01*(A*16777216+B*65536+C*256+D)", "minValue": "0", "maxValue": "1000000", "type": "Number", "command": "22925F", "ecu": "DADBF1"},
  "kwh_charged": {"equation": "0.001*(A*16777216+B*65536+C*256+D)", "minValue": "0", "maxValue": "1000000", "type": "Number", "command": "229243", "ecu": "DADBF1"}
}
```
