# Hypothèses et déductions sur les PIDs

Renault 5 E-Tech 2026, finition techno, batterie 52 kWh, moteur 110 kW.

Ce document consigne, pour les PIDs confrontés à la voiture, ce qui a été
**constaté** et ce qui est seulement **déduit ou supposé**. Il ne dépend
d'aucune application : il sert de référence au signalset, au tri par
calculateur ([pids-29bits/](pids-29bits/README.md)) et aux usages en aval
(par exemple [abrp.md](abrp.md)). À mettre à jour après chaque essai.

Statuts, identiques à ceux du tri par calculateur : **Identifié**, ou
**Probable** avec un indice de 1 à 5 (5 ou 4 : source concordante ou
recoupement ; 3 : la valeur égale une mesure connue au même moment ; 2 ou
1 : valeur seulement plausible).

État de la voiture pendant les relevés du 16/12/2026 : à l'arrêt, branchée
en AC, limite de charge de 60 % atteinte ; puis un court roulage et une
reprise de charge AC à environ 3 kW.

## BMS (`DB`)

| DID | Grandeur retenue | Formule | Statut | Constaté | Déduit ou supposé |
| --- | --- | --- | --- | --- | --- |
| `229002` | SOC utilisateur | u16 / 100, % | Identifié | 59,5 à 60,2 % alors que la charge venait de s'arrêter à la limite de 60 % ; le SOC réel du BMS lisait 63 à 64 % au même moment. | Correspondance avec l'affichage non vérifiée aux extrémités (0 et 100 %). |
| `2291C8` | Énergie disponible | u24, Wh | Identifié | 31,3 à 31,4 kWh à 60 %. | Énergie utilisable restante : 60 % de 52 kWh = 31,2 kWh. Même DID que la Zoe Ph2. |
| `229003` | État de santé (SOH) | u16 / 100, % | Probable 4 | 99,87 %. | Plausible à environ 5 000 km ; même DID que la Zoe. Aucune référence indépendante. |
| `229005` | Tension du pack | u16 / 10, V | Identifié | Environ 357 V, égale à la somme des cellules. | Le /100 du dépôt d'origine donnait 35,7 V : corrigé. |
| `229006` | Somme des tensions de cellules | u32 / 1024, V | Identifié | 357 V, soit 3,88 V par cellule sur 92 cellules ; égale à la somme des tensions lues cellule par cellule. | |
| `229284` | Courant du pack | s32 / 1000, A ; positif en charge à l'état brut | Identifié | Après inversion du signe : positif en traction, négatif au lever de pied (confirmé sur un trajet de 35 km, de -45 à +65 kW) ; environ 3 kW en charge AC une fois multiplié par la tension. | Échelle en mA non comparée à une référence à forte puissance. Signe en charge établi indirectement (puissance calculée par une application tierce), pas lu directement. |
| `229012` | Température moyenne du pack | u16 / 16 - 40, °C | Identifié | Égale à la moyenne tronquée des 12 sondes (`229131` à `22913C`). | |
| `229013`, `229014` | Température minimale, maximale | u16 / 16 - 40, °C | Probable 4 | 17 et 18 °C encadrent la moyenne de 17,6 °C. | Minimum et maximum des sondes d'après les noms Zoe ; non démontré, l'écart entre sondes étant trop faible pour trancher. |
| `22925F` | Odomètre vu par le BMS | u32 / 100, km | Identifié | 5 136,31 km, égal à l'odomètre du superviseur. | |
| `2291CF` | Kilométrage du pack | (u32 - 0x80000000) / 32, km | Probable 3 | Retard constant d'environ 103 km sur l'odomètre, sur quatre relevés appariés à l'historique des charges. | Décalage fixe et non facteur d'échelle. Cause inconnue ; hypothèse : kilomètres parcourus avant l'initialisation du compteur du pack. |
| `229243` | Énergie chargée cumulée | u32 / 1000, kWh | Identifié ; périmètre du comptage ouvert | 1 043,6 kWh, contre environ 900 kWh dans l'application du constructeur (écart de 14 %). Le superviseur lit 1 041 sur `DADA 223061` (valeur - 0x80000000). | Hypothèse : le BMS compte aussi l'énergie prise au réseau voiture branchée hors session de charge. À départager par un relevé avant et après une charge. |
| `229210`, `229215` | Nombre de charges complètes, partielles | compteurs | Probable 3 | 5 et 213, soit 218, contre 88 sessions dans l'application du constructeur. | Hypothèse : les recharges d'appoint voiture branchée sont comptées une à une. |
| Tensions de cellules | 96 emplacements | | Identifié | Les emplacements 93 à 96 lisent 0 V. | 92 cellules en série, conforme à l'architecture publiée (92s2p). Tension maximale du pack déduite : 386 V (4,20 V par cellule) à 391 V (4,25 V). Jamais mesurée à 100 %. |

Compteurs d'énergie cohérents entre eux : 1 266,7 kWh déchargés moins
331,8 kWh régénérés font 935 kWh nets, soit 18,6 kWh/100 km sur le
kilométrage parcouru.

## Superviseur (`DA`)

| DID | Grandeur retenue | Formule | Statut | Constaté | Déduit ou supposé |
| --- | --- | --- | --- | --- | --- |
| `22F4A6` | Odomètre | u32 / 10, km | Identifié | 5 136,3 km, égal à `DADB 22925F` et cohérent avec l'historique des charges. | Miroir du PID normalisé A6 (SAE J1979, non signé). |
| `22F40D` | Vitesse du véhicule | u8, km/h | Probable 4 | 0 à l'arrêt. | Miroir du PID normalisé 0D. Jamais lu en roulant. |
| `22F446` | Température extérieure | u8 - 40, °C | Probable 4 | 13 °C lus contre 12 °C au tableau de bord trois minutes plus tard ; 14 °C sur le scan. | Miroir du PID normalisé 46. Écart de 1 °C non expliqué (arrondi, filtrage ou sonde différente). |
| `223063` à `223070` | Historique des dernières charges | | Probable 3 | `22306E` donne les kilométrages 5 136, 5 091, 4 950, 4 842 km. | Structure des autres DIDs de la série à décoder. |

Hypothèse générale : les DIDs `F4xx` du superviseur reprennent les PIDs du
Mode 01 de même numéro, avec le même codage. Vérifiée sur `F4A6`, `F40D`
(valeur nulle seulement) et `F446`.

## Autres calculateurs

| ECU | DID | Hypothèse | Statut | Reste à faire |
| --- | --- | --- | --- | --- |
| `DF` onduleur | `22E136`, `22E137` | Tension HT en float32 IEEE 754 (356,6 V) ; plus largement, les DIDs de 4 octets en `E1xx` seraient des flottants. | Probable 3 | Vérifier en roulage. |
| `DD` chargeur | `225000` | Tension secteur, u16 / 10 V (230,5 V voiture branchée). | Probable 4 | Relever en charge active et débranché. |
| `DA`, `DF` | `22015A`, `22015B` | Temps absolu en minutes et en secondes, avec décalage 0xFF800000 et 0x80000000. | Probable 3 | |

Piège établi : `DA` et `DF` répondent à des numéros de DID connus sur la
Zoe Ph2, mais avec d'autres longueurs et d'autres valeurs. Les noms Zoe ne
se transposent que sur le BMS (`DB`, `DC`).

## Trajet du 17/12/2026

Résumé de trajet exporté par l'application de planification utilisée par le
propriétaire, alimentée par les DIDs ci-dessus (67 min, 35 km mesurés par
GPS). L'export ne contient pas de série temporelle.

- Odomètre `DADA 22F4A6` : 5 136 km au départ, 5 172 km à l'arrivée, soit
  36 km pour 35 km au GPS. La valeur de départ est celle lue la veille à
  l'arrêt (5 136,3 km). L'odomètre suit donc bien en roulant.
- SOC `DADB 229002` : 59,0 % au départ, 49,84 % à l'arrivée, soit 9,2 points,
  environ 4,8 kWh sur 52 kWh et 13,6 kWh/100 km. Ordre de grandeur plausible
  pour un trajet à 31 km/h de moyenne.
- La lecture alternée des deux calculateurs (`DB` puis `DA`) a tenu pendant
  tout le trajet.

Graphiques du même trajet dans l'application (lecture visuelle, sans
valeurs numériques exportées) :

- Puissance (tension `229006` x courant `229284`) : positive en traction,
  avec des pointes d'environ 65 kW, négative en décélération jusqu'à environ
  -45 kW, nulle à l'arrêt. Le signe du courant est donc confirmé en roulage
  sur toute la plage, et l'ordre de grandeur est cohérent avec un moteur de
  110 kW. L'échelle reste non comparée à une référence.
- Les phases de régénération n'ont pas été comptées comme une recharge
  (résumé : « sans recharge », 0 kWh ajouté).
- Température extérieure `22F446` : courbe en paliers de 1 °C, de 13 °C au
  départ à 9 ou 10 °C, avec des remontées à 11 et 12 °C. La valeur vit donc
  en roulant et ses paliers entiers correspondent au codage sur un octet.
  Pas de comparaison avec le tableau de bord sur ce trajet.
- SOC `229002` : descente régulière de 59,5 à 50 %, plus rapide sur les
  portions à plus de 100 km/h, avec de légères remontées en descente.
- Vitesse : courbe plausible (paliers vers 105 km/h), mais l'application ne
  dit pas si elle trace la vitesse du GPS ou `22F40D`. Ce DID reste donc
  non vérifié en roulant.

## Règles retenues

- Une formule reflète la signification de la valeur : signé seulement pour
  les grandeurs signées (courant), non signé pour un odomètre, une tension
  ou un cumul, même quand le résultat serait identique.
- Source d'une grandeur : la batterie se lit sur le BMS (`DB`), les
  grandeurs générales du véhicule (kilométrage, vitesse, température
  extérieure) sur le superviseur (`DA`).
- Une contrainte d'outil ne justifie un écart à la définition normalisée que
  si elle a été constatée, et se présente alors comme un contournement.

## Questions ouvertes

1. `22F40D` et `22F446` en roulant (compteur, tableau de bord).
2. Tension du pack à 100 %, pour fixer la tension maximale par cellule.
3. `229243`, `229210`, `229215` avant et après une charge.
4. Origine du retard de 103 km de `2291CF`.
5. Courant `229284` en charge rapide et à forte puissance.
6. DID d'état (charge en cours, prise branchée, position du sélecteur) :
   aucun identifié ; à chercher par un scan de `DA` et `DD` en charge active.
7. Relevés manquants : voiture débranchée, et en charge active.
