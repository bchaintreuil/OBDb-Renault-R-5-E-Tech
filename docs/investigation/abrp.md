# Configuration ABRP (OBD PID editor)

Objectif : une configuration fiable de l'éditeur de PIDs OBD d'A Better
Routeplanner pour la Renault 5 E-Tech 2026 (52 kWh), tirée des décodages
validés du dépôt. Lecture seule (service UDS `22`).

État au 16/12/2026 : configuration actuelle du propriétaire relevée et
vérifiée, ajouts proposés, pas encore essayés sur la voiture.

## Sources

- Aide ABRP, « OBD PID editor » :
  <https://abrp.featurebase.app/en/help/articles/2478825-obd-pid-editor>.
  La page décrit seulement le chemin dans l'application. Elle ne dit rien du
  format.
- Dépôt public des listes de PIDs d'ABRP, `Iternio-Planning-AB/ev-obd-pids` :
  <https://github.com/iternio/ev-obd-pids>. Le README donne la structure d'une
  liste et une syntaxe d'équations. La liste `renault/zoe2.json` (Zoe Ph2, même
  famille de BMS que la R5) sert de modèle.
- Clés de télémétrie : documentation de l'API Telemetry d'ABRP,
  <https://documenter.getpostman.com/view/7396339/SWTK5a8w>.
- Captures de l'éditeur de l'application du propriétaire (16/12/2026).
- Décodages : `signalsets/v3/default.json`, `tests/test_cases/2026/` et
  `pids-29bits/` de ce dépôt.

## Ce qu'ABRP sait faire

L'éditeur de l'application comporte :

- la version du protocole OBD (`7`) ;
- une commande de maintien en direct ;
- les commandes d'initialisation, envoyées une fois à l'adaptateur ELM327 ;
- les commandes de récupération de données, envoyées en boucle dans l'ordre.
  Chacune porte une clé de télémétrie, une équation, un type (`Number` ou
  `Boolean`), un minimum, un maximum et une table « Associations ». Aucun champ
  ne désigne le calculateur ;
- « Identifiant du paramètre de test » pour essayer, et « Soumettre la
  configuration » pour l'envoyer à ABRP.

### Clés de télémétrie

Documentation de l'API Telemetry, relue le 16/12/2026 :

| Clé | Unité | Description d'ABRP |
|---|---|---|
| `soc` | % | État de charge, de préférence celui du tableau de bord |
| `power` | kW | Puissance instantanée, positive en sortie, négative en charge |
| `speed` | km/h | Vitesse du véhicule |
| `is_charging` | 0 ou 1 | 1 si la voiture est en charge |
| `is_dcfc` | 0 ou 1 | Si en charge, 1 pour une charge rapide DC |
| `is_parked` | 0 ou 1 | 1 si le rapport P est engagé ou si le conducteur a quitté la voiture |
| `capacity` | kWh | Capacité utilisable estimée |
| `soe` | kWh | Énergie présente dans la batterie, égale à SOC x capacité |
| `soh` | % | État de santé, 100 = aucune dégradation |
| `ext_temp` | °C | Température extérieure mesurée par la voiture |
| `batt_temp` | °C | Température de la batterie |
| `voltage` | V | Tension du pack |
| `current` | A | Courant du pack, même signe que `power` |
| `odometer` | km | Kilométrage |

`kwh_charged`, `soc_bms`, `soc_factor`, `batt_temp_min`, `batt_temp_max` et
`vehicle_reported_speed` figurent dans le sélecteur de l'application mais pas
dans cette documentation : leur unité et leur usage sont déduits.

Pour le calibrage individuel de la consommation, ABRP demande au moins
`speed`, `power` et `is_charging` toutes les 10 secondes ou plus vite, et
recommande un point toutes les 5 secondes. La boucle complète doit donc rester
courte.

### Équations

Dans une équation, `A`, `B`, `C`… sont les octets de données de la réponse, `A`
étant le premier octet après l'écho `62 xx xx`. Une équation ne lit qu'une
seule commande : on ne peut pas multiplier une tension et un courant lus par
deux commandes.

L'application n'écrit pas les fonctions comme le README d'ABRP. Les équations
en place utilisent `INT16(A:B)`, `INT24(A:B:C)` et `INT32(SIGNED(A):B:C:D)`,
avec les octets séparés par deux-points. Le README annonce `Int16(A,B)`,
`Int24(A,B,C)`, `Signed(A)` et `{A:n}`, sans fonction 32 bits. Ce document
suit la syntaxe de l'application.

### Plusieurs calculateurs : oui, par des commandes AT dans la boucle

L'en-tête n'est pas un champ de la commande, et l'initialisation ne fixe qu'un
calculateur. La liste officielle de la Zoe Ph2 en interroge pourtant deux en
plaçant les commandes AT dans la boucle :

```
ATSHDADAF1, ATCRA18DAF1DA, ATFCSH18DADAF1, 222003, 2220FE, 2221CC,
ATSHDADBF1, ATCRA18DAF1DB, ATFCSH18DADBF1, 2291C8, 229003, 229001, 229002
```

Il faut rebasculer l'en-tête, le filtre de réception et l'en-tête de contrôle
de flux à chaque changement, et rétablir le premier calculateur en tête de
boucle. Le propriétaire indique que l'éditeur accepte les commandes `AT…` à
cet endroit. La lecture effective de deux calculateurs reste à voir sur la
voiture.

L'adressage fonctionnel (`ATSHDB33F1` avec un filtre de réception large) n'est
pas retenu : seul le mode 01 a été vu en diffusion sur la R5, plusieurs DIDs
existent sur plusieurs calculateurs (`22F40D` sur `DA` et `DF`, la famille
9xxx sur `DB` et `DC`), et rien n'indique qu'ABRP trie les réponses par
émetteur.

## Configuration actuelle du propriétaire

Initialisation : `ATZ`, `ATE0`, `ATAL`, `ATCP18`, `ATSP7`, `ATFCSD300000`,
`ATFCSM1`, `ATSHDADBF1`, `ATCRA18DAF1DB`, `ATFCSH18DADBF1`.

C'est celle de la liste Zoe Ph2 d'ABRP, sans le `1003`, inutile ici (le BMS
répond en session par défaut). CAN 29 bits à 500 kbit/s, priorité `18`, BMS
`DB`, contrôle de flux manuel.

| Commande | Clé | Équation | Min | Max | Contrôle sur un relevé 2026 | Source du décodage | Fiabilité |
|---|---|---|---|---|---|---|---|
| `2291C8` | `soe` | `INT24(A:B:C)` | 0 | 90000 | `007AD3` = 31 443 Wh | Fork OBDb R5, OBDb Captur et Scenic, CanZE Zoe Ph2 | Validé |
| `229003` | `soh` | `0.01*INT16(A:B)` | 50 | 105 | `2703` = 99,87 % | Fork OBDb R5, CanZE | Validé |
| `229012` | `batt_temp` | `INT16(A:B)/16-40` | -40 | 80 | `0389` = 16,6 °C | Fork OBDb R5, CanZE | Validé |
| `229013` | `batt_temp_min` | `INT16(A:B)/16-40` | -40 | 80 | `0387` = 16,4 °C | Fork OBDb R5, CanZE | Validé |
| `229014` | `batt_temp_max` | `INT16(A:B)/16-40` | -40 | 80 | `0397` = 17,4 °C | Fork OBDb R5, CanZE | Validé |
| `229006` | `voltage` | `0.0009765625*INT32(SIGNED(A):B:C:D)` | 300 | 480 | `000594E0` = 357,2 V | Fork OBDb R5, corrigé d'après le scan (somme des cellules, /1024) | Validé |
| `229284` | `current` | `0.001*INT32(SIGNED(A):B:C:D)*-1` | -2000 | 2000 | `FFFFF75E` = 2,21 A | Fork OBDb R5, OBDb Nissan Ariya | Validé, signe confirmé en roulage |
| `229002` | `soc` | `0.01*INT16(A:B)` | -5 | 105 | `1763` = 59,87 % (60 % affichés) | Fork OBDb R5, CanZE | Validé |

« Validé » : la commande répond sur la voiture 2026 et la valeur décodée est
cohérente avec l'affichage ou avec un autre calculateur.

### Verdict

- Aucune erreur de décodage. Les valeurs de l'écran « Données temps réel »
  sont cohérentes entre elles : 73 % et 37 kWh donnent 50,7 kWh à 100 %, 370 V
  font 4,02 V par cellule sur 92 cellules, 0,1 % de dégradation correspond à
  un SOH de 99,9 %.
- `2291C8` est bien une énergie disponible (`soe`) et non une capacité. La
  liste Zoe d'ABRP la range sous `kwh_charged`, à ne pas reprendre.
- `soe` est envoyé en Wh, sans facteur 0,001, et ABRP affiche bien 37 kWh.
  Ne pas « corriger » sans essai.
- Seul réglage à changer : le minimum de `voltage` à 300 V est trop haut pour
  un pack de 92 cellules en fin de décharge (276 V à 3,0 V par cellule). 250 V
  est plus sûr.
- Courant. ABRP attend un courant positif quand la batterie débite. Le brut
  du BMS est de signe inverse, d'où le `*-1`. Signe confirmé en roulage par le
  propriétaire (16/12/2026) : avec cette équation, la puissance affichée par
  ABRP est positive en traction et devient négative au lever de pied. Cela
  concorde avec le relevé à l'arrêt (convertisseur 12 V alimenté, courant
  décodé positif). Reste à voir le signe négatif en charge.
- Puissance. Aucune commande du BMS ne la donne. ABRP l'affiche sans que la
  clé `power` soit attribuée : il la calcule à partir de `voltage` et
  `current`. Un signe de courant faux fausserait aussi la consommation
  calibrée.

## Configuration proposée

Initialisation réduite à `ATZ`, `ATE0`, `ATAL`, `ATCP18`, `ATSP7`,
`ATFCSD300000`, `ATFCSM1` : la sélection du calculateur (`ATSH`, `ATCRA`,
`ATFCSH`) passe en tête de boucle, comme dans la liste Zoe Ph2 d'ABRP. La
commande de maintien en direct est vide chez le propriétaire, donc rien ne
part entre l'initialisation et la boucle. Les huit commandes actuelles
restent, avec le minimum de `voltage` à 250.

### `kwh_charged` : écarté

`DADB 229243` est très probablement l'énergie chargée cumulée (OBDb Captur,
CanZE Zoe Ph2 « Cumulated energy in charge » ; 1 043,57 kWh au scan, soit
20,3 kWh aux 100 km, et `DADA 223061` lisait 1 041). La clé est absente de la documentation de l'API Telemetry, et les listes
officielles d'ABRP qui l'emploient se contredisent (relecture du 16/12/2026
des 16 listes accessibles sur les 18 de `obdble_cars.json`) :

- Hyundai et Kia (`hkmc2017`, `hkmc2019`, `Ioniq5`) y placent l'énergie chargée
  cumulée du BMS, en kWh, bornée à 1 000 000. C'est le sens du nom, et celui de
  `229243`.
- Zoe et Zoe Ph2 y placent `2291C8`, l'énergie disponible, bornée à 60 kWh.

`229243` est donc un candidat défendable pour cette clé, mais l'usage qu'ABRP
en fait n'est pas documenté et l'écart avec l'application du constructeur
(ci-dessous) n'est pas expliqué. Elle n'est pas attribuée à ce stade.

Autres constats de cette relecture : aucune liste ne définit `power` ;
`capacity` n'est fournie que par les deux listes Bolt ; `is_charging` est
présente dans 12 listes, `is_dcfc` dans 10, `is_parked` dans 5 ;
`vehicle_reported_speed` dans 7 contre 2 pour `speed` ; `soe` dans 2 seulement,
l'une en Wh (`eny1`, maximum 62000), l'autre en kWh (`u5`, maximum 65) ;
`soc_bms`, `soc_factor`, `batt_temp_min` et `batt_temp_max` n'apparaissent dans
aucune : ces clés ne sont proposées que par l'éditeur de l'application.

Référence extérieure (propriétaire, 16/12/2026) : l'application du constructeur
totalise environ 900 kWh chargés depuis la livraison, à quelques kWh près.
L'échelle de `229243` est donc la bonne. L'écart d'environ 144 kWh (14 %)
n'est pas expliqué : charges antérieures à la livraison, énergie comptée par
le BMS mais consommée voiture branchée (chauffage, préconditionnement, 12 V),
ou sessions manquantes côté application. Les compteurs du BMS sont cohérents
entre eux : 1 266,7 kWh déchargés (`229245`) moins 331,8 kWh régénérés
(`229247`) font 935 kWh nets, soit 18,6 kWh aux 100 km sur les 5 033 km du
pack. 
L'application recense 88 sessions de charge. Le BMS en compte 218 : 5
complètes (`229210`) et 213 partielles (`229215`), soit environ 2,5 par
session. L'historique du superviseur (`DADA 223063` à `223070`) montre des
charges par paires au même kilométrage, dont une de 11 minutes passant de 59 à
60 % sans que la voiture ait roulé. Hypothèse la plus probable pour l'écart
d'énergie : les recharges d'appoint voiture branchée (éveil, préconditionnement,
12 V), que le BMS compte une à une et que l'application regroupe ou ignore.
À départager sur une charge, en relevant `229243`, `229210` et `229215` avant
et après, et en regardant combien de sessions l'application crée.

### Ajouts sur le superviseur (`DA`)

Boucle complète :

```
ATSHDADBF1, ATCRA18DAF1DB, ATFCSH18DADBF1,
2291C8, 229003, 229012, 229013, 229014, 229006, 229284, 229002,
ATSHDADAF1, ATCRA18DAF1DA, ATFCSH18DADAF1,
22F4A6, 22F40D, 22F446
```

| Commande | Clé | Équation | Min | Max | Relevé 2026 | Source du décodage | Fiabilité |
|---|---|---|---|---|---|---|---|
| `22F4A6` | `odometer` | `0.1*INT32(A:B:C:D)` | 0 | 1000000 | `0000C8A3` = 5 136,3 km | Norme SAE J1979, PID `A6`, repris en DID `F4A6` ; recoupé avec `DADB 22925F` (5 136,31 km), `DC` et l'ABS | Solide |
| `22F40D` | `vehicle_reported_speed` | `A` | 0 | 255 | `00` = 0 km/h | Norme SAE J1979, PID `0D`, repris en DID `F40D` | Très probable, jamais lu en roulant |
| `22F446` | `ext_temp` | `A-40` | -40 | 80 | `36` = 14 °C | Norme SAE J1979, PID `46`, repris en DID `F446` | Très probable, un seul relevé |

Les DIDs `F400` à `F4FF` reprennent les PIDs OBD normalisés. La voiture suit
cette convention là où on peut le vérifier : `F4A6` donne le bon kilométrage
et `F45B` donne 60,0 % pour 60 % affichés. Le relevé de 14 °C a été fait à
14 h 26 ; une station météo de la région donnait environ 16 °C à la même
heure. C'est cohérent, sans distinguer la température extérieure d'une autre
température voisine.

Odomètre : le propriétaire préfère le lire sur le superviseur `DA` plutôt que
sur le BMS. `DADB 22925F` (brut / 100) donne la même valeur et reste la
solution de repli si la bascule vers `DA` ne fonctionne pas. Ne pas utiliser
`DADB 2291CF` : c'est le kilométrage du pack, en retard d'environ 103 km sur
l'odomètre. L'écart est constant (103 à 104 km) sur quatre points entre 4 842
et 5 136 km, obtenus en rapprochant l'historique des charges `DADA 22306E` des
distances de mission `DADB 229277` et `229278` ; sa cause est inconnue. Le
point à 4 950 km correspond à l'odomètre qu'ABRP recevait par sa source
connectée.

`vehicle_reported_speed` plutôt que `speed` : c'est la clé que les listes
Renault d'ABRP utilisent pour la vitesse lue sur la prise. `speed` est
alimentée par le GPS du téléphone ; une vitesse OBD fausse ne doit pas
l'écraser.

Règle retenue par le propriétaire : l'équation doit refléter la nature de la
valeur renvoyée. `SIGNED` est réservé aux grandeurs signées, donc au courant.
L'odomètre est non signé et s'écrit `INT32(A:B:C:D)`. Cette forme sans `SIGNED` est déduite des équations en
place ; si l'application la refuse, l'écriture arithmétique du README,
`A*16777216+B*65536+C*256+D`, a le même sens.

La tension `229006` est elle aussi non signée. Son équation actuelle porte un
`SIGNED` sans effet (octet `A` à `00`) ; elle passera à
`0.0009765625*INT32(A:B:C:D)` une fois la forme non signée validée sur
l'odomètre.

### Configuration saisie dans l'application (16/12/2026)

Le propriétaire a saisi la configuration proposée ; les écrans de détail et la
liste des commandes de récupération ont été relus ligne à ligne. Pas encore
essayée sur la voiture. Les commandes `AT` sont acceptées dans la boucle sans
clé ni équation.

| Commande | Clé | Équation | Min | Max |
|---|---|---|---|---|
| `ATSHDADBF1`, `ATCRA18DAF1DB`, `ATFCSH18DADBF1` | | | | |
| `2291C8` | `soe` | `INT24(A:B:C)` (Wh) | 0 | 60000 |
| `229003` | `soh` | `0.01*INT16(A:B)` | 50 | 105 |
| `229012` | `batt_temp` | `INT16(A:B)/16-40` | -40 | 80 |
| `229013` | `batt_temp_min` | `INT16(A:B)/16-40` | -40 | 80 |
| `229014` | `batt_temp_max` | `INT16(A:B)/16-40` | -40 | 80 |
| `229006` | `voltage` | `0.0009765625*INT32(A:B:C:D)` | 230 | 400 |
| `229284` | `current` | `0.001*INT32(SIGNED(A):B:C:D)*-1` | -400 | 600 |
| `229002` | `soc` | `0.01*INT16(A:B)` | -5 | 105 |
| `ATSHDADAF1`, `ATCRA18DAF1DA`, `ATFCSH18DADAF1` | | | | |
| `22F4A6` | `odometer` | `0.1*INT32(A:B:C:D)` | 0 | 1000000 |
| `22F40D` | `vehicle_reported_speed` | `A` | 0 | 255 |
| `22F446` | `ext_temp` | `A-40` | -40 | 80 |

Le tableau donne l'état final, après l'essai à l'arrêt. Bornes resserrées sur
la réalité du pack (92 cellules NMC, moteur 110 kW, charge DC 100 kW) : tension
230 V (2,50 V par cellule) à 400 V (4,35 V par cellule), courant -400 A (charge
DC, environ -290 A) à 600 A (pleine puissance batterie basse, environ 430 A).
Ces marges viennent de la chimie et des caractéristiques publiées, pas de
seuils du constructeur.

Deux écarts de la première saisie par rapport à la configuration précédente :

- `soe` passe en kWh (`0.001*INT24(A:B:C)`, maximum 60), l'unité que la
  documentation de l'API donne pour cette clé. Essai fait : l'application
  affiche alors 0 kWh, il faut rester en Wh (voir l'essai à l'arrêt).
- `voltage` passe en non signé sans attendre la validation sur l'odomètre :
  si l'application refuse `INT32(A:B:C:D)`, la tension et l'odomètre
  tomberont ensemble.

### Essai à l'arrêt (16/12/2026, 22 h 26)

Écran « Tester les PID » de l'application, voiture à l'arrêt : initialisation
et récupération « Réussi », maintien « Inutile ». Les treize valeurs sortent en
un passage, donc la bascule entre `DB` et `DA` dans la boucle fonctionne et la
forme non signée `INT32(A:B:C:D)` est acceptée.

| Clé | Valeur | Contrôle |
|---|---|---|
| `soc` | 59,48 | Limite de charge à 60 % |
| `soe` | 31,275 | 52,6 kWh ramenés à 100 % |
| `soh` | 99,87 | Identique au scan |
| `voltage` | 357,03 | 3,88 V par cellule |
| `current` | 1,31 | Positif, voiture éveillée à l'arrêt |
| `power` | 0,468 | Non attribuée : calculée par l'application, égale à `voltage` x `current` / 1000 |
| `batt_temp` / `_min` / `_max` | 17,6 / 17 / 18 | Moyenne entre min et max |
| `odometer` | 5 136,3 | Identique au scan, la voiture n'a pas roulé |
| `ext_temp` | 13 | Le tableau de bord affichait 12 °C trois minutes plus tard : écart de 1 °C, à suivre sur d'autres relevés (arrondi, filtrage de l'affichage ou autre sonde) |
| `vehicle_reported_speed` | 0 | À l'arrêt |
| `speed` | 0 | Non attribuée : fournie par l'application |

Le journal affiche « NaNTC » comme nom de commande pour les lignes `AT` et
« got response null » ; l'adaptateur répond bien `OK` et cela n'empêche rien.

Écran « Données temps réel », trois minutes plus tard : SOC, tension,
puissance, températures, dégradation et odomètre s'affichent avec la source
« OBD ». L'énergie restante affiche en revanche **0 kWh**. L'éditeur attend
donc `soe` en Wh, contrairement à la documentation de l'API Telemetry qui
donne des kWh : 31,275 est pris pour 31 Wh. C'est une contrainte constatée de
l'application, et la liste officielle Honda e:Ny1 envoie elle aussi des Wh.
Correction : `soe` revient à `INT24(A:B:C)`, bornes 0 / 60000.

Correction saisie et vérifiée à 22 h 34 : l'énergie restante affiche 31 kWh.

Restent à voir : la vitesse et la température extérieure en roulant, le signe
du courant en charge.

### Essai en charge AC (16/12/2026, 22 h 45)

Voiture remise en charge (SOC de 59 vers 60 %). L'écran « Données temps réel »
bascule de lui-même sur un graphique « Recharge » : puissance d'environ 3 kW
et SOC en hausse, tension 357 V. L'application reconnaît donc la charge sans
que `is_charging` soit attribuée, vraisemblablement à partir du signe de la
puissance calculée. La puissance y est affichée en valeur absolue.

Recoupement : à 22 h 29 et 22 h 34, voiture à l'arrêt non en charge, la
puissance était de 0,4 kW et le graphique n'apparaissait pas ; la source
connectée de l'application n'avait pas été rafraîchie depuis 22 h 33, avant le
début de la courbe (22 h 42). À vitesse nulle, c'est donc le signe de la
puissance lue sur la prise qui déclenche l'affichage, ce qui confirme le signe
négatif du courant en charge. Reste à vérifier qu'une récupération en roulant
ne le déclenche pas (hypothèse du propriétaire : l'application croise le sens
du courant et la vitesse).

### Non couvert

`is_charging`, `is_dcfc`, `is_parked` et `capacity` : aucun DID identifié à ce
jour. L'état de charge en cours (AC ou DC) est à chercher sur `DA` et `DD`
avec les relevés en charge du protocole d'essais.

## Hypothèses et déductions propres à ABRP (bilan du 16/12/2026)

Les hypothèses et déductions sur les DIDs eux-mêmes (signification, échelle,
signe, indice de certitude, questions ouvertes) ne dépendent pas d'ABRP :
elles sont consignées dans [hypotheses-pids.md](hypotheses-pids.md). Cette
section ne garde que ce qui concerne le comportement de l'application.

### Comportement d'ABRP

Constaté :

- les commandes AT sont acceptées dans la boucle, et la bascule `DB` puis
  `DA` fonctionne ;
- l'éditeur attend `soe` en Wh (en kWh, l'écran affiche 0 kWh), alors que
  la documentation de l'API indique des kWh ;
- `power` est affichée sans être attribuée et vaut tension x courant ;
- un graphique « Recharge » apparaît en charge AC (environ 3 kW) sans clé
  `is_charging`, et n'apparaît pas à l'arrêt avec 0,4 kW consommés.

Déduit ou supposé :

- ABRP détecte la charge à partir du signe de la puissance, sans doute
  croisé avec la vitesse et peut-être avec la hausse du SOC. Non vérifié :
  il faudrait s'assurer qu'une régénération en roulant ne déclenche pas
  « Recharge » ;
- ABRP distingue charge AC et charge rapide par la puissance, comparée aux
  limites du modèle de véhicule (11 kW AC, 100 kW DC). Supposé, aucune
  charge rapide observée ;
- `capacity` vient du modèle de véhicule et `speed` du GPS du téléphone.

### Clés non attribuées

| Clé | Décision | Motif |
| --- | --- | --- |
| `power`, `speed`, `capacity` | Ne pas attribuer | Calculée ou fournie par ABRP. |
| `is_charging` | Ne pas attribuer | Détection automatique constatée ; aucun DID identifié. |
| `is_dcfc` | Ne pas attribuer | Jugée inutile (voir ci-dessus). |
| `is_parked` | Ne pas attribuer | Peu utile ; aucun DID identifié. |
| `kwh_charged` | En attente | `DADB 229243` candidat (voir [hypotheses-pids.md](hypotheses-pids.md)). |
| `soc_bms`, `soc_factor` | Ne pas attribuer | Présentes dans l'éditeur, dans aucune liste officielle ; rôle inconnu. |

## Recoupement avec les relevés du 19/12/2026

Les relevés Car Scanner du 19/12/2026 (superviseur `DA`, chargeur `DD`, PIDs
normalisés du Mode 01 lus en parallèle ; voir
[bilan-2026-12-19.md](bilan-2026-12-19.md)) permettent de revoir chaque clé de
la configuration. ABRP lui-même n'a pas été observé ce jour-là : ce qui suit
porte sur les DIDs, pas sur le comportement de l'application.

### Clés attribuées

| Clé | DID | Constat du 19/12 | Verdict |
| --- | --- | --- | --- |
| `odometer` | `DADA 22F4A6` | +8,1, +18,6 et +8,1 km sur trois trajets, comme la distance intégrée sur la vitesse et comme le compteur. | Confirmé en roulage |
| `vehicle_reported_speed` | `DADA 22F40D` | Pente de 0,996 face à la vitesse du calculateur de frein (r 0,998 à 0,9999), jusqu'à 107 km/h ; résolution de 1 km/h. | Confirmé en roulage (la comparaison au compteur du tableau de bord reste à faire) |
| `ext_temp` | `DADA 22F446` | 10 à 11 °C lus ; pas de relevé du tableau de bord au même moment. | Inchangé, toujours à comparer |
| `voltage` | `DADB 229006` | Non relu directement. La tension du BMS affichée par Car Scanner, le PID normalisé et `DADA 2202C1` concordent à 0,2 V près (356,4 à 356,6 V). | Cohérent |
| `current` | `DADB 229284` | Non relu directement. Le courant normalisé du Mode 01 est positif en traction, négatif en régénération, négatif en charge alternative (-9,1 A) et en charge rapide (-46 à -80 A) : même convention que la clé. | Signe confirmé indirectement, y compris en charge rapide |
| `soc` | `DADB 229002` | Non relu directement. L'état de charge affiché (`DADA 2201B9`, entier) et celui du PID normalisé (`DADA 22F45B`) concordent à 0,6 point près. | Cohérent |
| `soe`, `soh`, `batt_temp`, `batt_temp_min`, `batt_temp_max` | `DADB 2291C8`, `229003`, `229012` à `229014` | Non relus. Car Scanner affiche pour le BMS 29,6 kWh d'énergie, 99,87 % d'état de santé et 9,4 à 11,4 °C. | Rien de contraire |

Aucune clé attribuée n'est contredite.

Point d'attention sur `soc` : Car Scanner affiche pour le BMS un état de
charge de 62,7 % quand le tableau de bord indique 58 %. Il s'agit de l'état
de charge réel (`DADB 229001`, que `DADA 223011` / 2 reproduit : 63), alors
qu'ABRP lit `229002`, l'état de charge utilisateur, proche de l'affichage.
Le choix de `229002` reste le bon ; l'écart de 4 à 5 points entre les deux
grandeurs est normal.

### Clés non attribuées : candidats apparus

| Clé | Candidat | Constat | Avis |
| --- | --- | --- | --- |
| `is_charging` | `DADA 22304B` (ou `223050`, `223058`, `223076`, `223083`, `223089`, `22E177`), équation `A` | 1 pendant la charge rapide et pendant la charge alternative, 0 sur tous les autres relevés. Deux charges observées, début de charge vu une fois. | Candidat probable. ABRP détecte déjà la charge seul : attribution utile mais non nécessaire. |
| `is_dcfc` | `DADA 22305A`, bit 1 (`{A:1}`) | 2 en charge rapide, 1 en charge alternative, 0 hors charge. Une seule charge rapide observée. | Hypothèse à confirmer sur une seconde charge rapide. |
| `is_parked` | `DADA 220296`, équation `A` | Frein de parking serré, confirmé sur quatre relevés. | La voiture n'a pas de position P : le frein de parking n'est qu'une approximation de « garé ». À ne retenir que comme contournement explicite. |
| `kwh_charged` | `DADB 229243` (candidat du 16/12) | Le superviseur tient un compteur voisin, `DADA 223061` (brut - 0x80000000, kWh entiers) : 1 041 le 16/12 contre 1 043,6 au BMS ; +2 pendant la charge rapide de 2,5 kWh, +1 ensuite en charge alternative. | Les deux compteurs se recoupent, ce qui conforte `229243` comme énergie chargée cumulée. La réserve du propriétaire (énergie consommée à la prise hors charge) n'est pas levée. |
| `power`, `speed`, `capacity`, `soc_bms`, `soc_factor` | Aucun | `DADA 223048` donne la puissance de charge en kW entiers, trop grossière et limitée à la charge. | Ne pas attribuer. |

### Vérifications : état au 19/12/2026

1. `vehicle_reported_speed` : fait face au calculateur de frein ; reste la
   comparaison au compteur.
2. `ext_temp` : reste à faire.
3. Régénération non comptée comme recharge : fait le 17/12.
4. Charge complète (tension à 100 %, `229243`, `229210`, `229215`) : reste à
   faire ; relever aussi `DADA 223061` avant et après.
5. Charge rapide : signe du courant confirmé par le PID normalisé ; le
   comportement d'ABRP pendant une charge rapide reste à observer.

Le texte de la contribution (`renault/README.md` du dépôt `ev-obd-pids`)
pourrait être mis à jour sur deux lignes : la vérification de
`vehicle_reported_speed` (« 0 km/h à l'arrêt ») et la mention « aucun DID
identifié » pour `is_charging` et `is_dcfc`.

## Vérifications à faire sur la voiture

Fait le 16/12/2026 : bascule vers `DA`, odomètre, signe du courant en
roulage, affichage de `soe`, charge AC.

Reste à faire :

1. `vehicle_reported_speed` : comparer au compteur à allure stabilisée.
2. `ext_temp` : comparer à l'affichage du tableau de bord, à deux moments de
   la journée.
3. Régénération en descente : vérifier qu'ABRP n'affiche pas « Recharge ».
4. Charge complète : tension à 100 %, `229243`, `229210` et `229215` avant
   et après.
5. Charge rapide : signe et valeur du courant, comportement d'ABRP.

La configuration a été proposée à ABRP le 16/12/2026 par le propriétaire
(liste `renault/r5_etech.json` sur le dépôt `ev-obd-pids`). Rappel : l'équipe
OBDb demande à être prévenue avant toute publication fondée sur ses données
(voir `AGENTS.md`).
