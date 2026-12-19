# Journal d'investigation

Objectif : étendre la base OBDb pour la Renault 5 E-Tech en décodant les données lisibles sur la prise OBD, d'abord celles utiles à la planification de trajet (ABRP et applications voisines). Lecture seule, démarche open source.

Véhicule de référence : Renault 5 E-Tech 2026, techno, 52 kWh.

Dernière mise à jour : 16/12/2026, après recoupement des trois fils et rédaction du protocole d'essais.

## Documents de l'investigation

| Fichier | Contenu |
|---|---|
| [journal.md](journal.md) | Ce fichier : état, pistes, décisions |
| [ecus.md](ecus.md) | Inventaire des calculateurs, adresses, identification, fonction et confiance |
| [adresses-11-bits.md](adresses-11-bits.md) | Adresses 11 bits supplémentaires à scanner, par lots |
| [pids-29bits/](pids-29bits/README.md) | Tri des 2761 DIDs 29 bits par calculateur, avec indice de certitude |
| [hypotheses-pids.md](hypotheses-pids.md) | Hypothèses et déductions sur les PIDs confrontés à la voiture : constaté, supposé, indice de certitude, questions ouvertes |
| [signaux-provisoires.csv](signaux-provisoires.csv) | Liste des 1 037 DIDs suivis en roulant comme signaux provisoires, avec leur valeur à l'arrêt |
| [protocole-essais.md](protocole-essais.md) | Protocole des essais statiques, en charge et sur route : états, manœuvres, plages à relever, valeurs à noter |

Les données brutes (scans Pelican, logs CarScanner) restent hors du dépôt : elles contiennent le VIN et des numéros de série.

## Méthode

Celle du PID Detector de Pelican, en quatre étapes :

1. Recenser les calculateurs qui répondent, sur les deux bus.
2. Recenser sur chacun les identifiants lisibles (service UDS `22`).
3. Formuler une hypothèse de signification par identifiant à partir des sources ouvertes : OBDb (Zoe, Mégane E-Tech), CanZE, ddt4all, pratiques Renault, puis lui donner un indice de confiance.
4. Confirmer ou infirmer par des relevés en roulage, en charge et à l'arrêt, comparés à ce que la voiture affiche.

Un signal n'entre dans `signalsets/v3/default.json` qu'à l'étape 4 passée.

## État d'avancement

| Étape | Bus 29 bits | Bus 11 bits |
|---|---|---|
| 1. Calculateurs | Fait, 8 trouvés, liste complète | 13 trouvés, liste à compléter |
| 2. Identifiants lisibles | Fait : 2761 DIDs sur 8 calculateurs | Scan en cours sur les 13 |
| 3. Hypothèses | Premier tri fait : 634 identifiés, 395 probables, 1732 inconnus | À faire |
| 4. Essais | Protocole rédigé, essais à faire | À faire |

## Acquis

- A1. Le bus 29 bits porte exactement 8 calculateurs : `2D`, `98`, `D4`, `DA`, `DB`, `DC`, `DD`, `DF`. Pelican a balayé les 256 adresses, CarScanner trouve les mêmes.
- A2. Le service `21` n'existe sur aucun calculateur. Seul l'UDS `22` sert. Les 13 calculateurs 11 bits refusent aussi la session KWP `10 C0`, qui n'a pas été essayée en 29 bits.
- A3. Trois calculateurs répondent à l'OBD-II légal : `DA` (PCM), `DB` (BECM), `DD` (BCCM).
- A4. Volume de DIDs lisibles en 29 bits : `DA` 1040, `DF` 663, `DB` 428, `2D` 204, `DD` 133, `D4` 118, `DC` 93, `98` 82. Le fichier `results.ecumap` de Pelican en omet 90 (réponses longues tronquées) : il faut compter sur le journal brut `db.sqlite`.
- A5. `F011` donne le nom réseau Renault du calculateur (`R` + fournisseur + fonction), `F1A0` la version de diagnostic.
- A6. Les noms CarScanner sont peu fiables. Cinq sur treize sont faux ou trompeurs en 11 bits. Détail dans [ecus.md](ecus.md).
- A7. `DB` et `DC` partagent le même numéro de série : un seul BMS physique sous deux adresses. `DC` correspond au LBC2 de la Zoe Ph2 (mesure d'isolement).
- A8. État de la voiture pendant les scans du 16/12/2026, confirmé par le propriétaire : branchée en AC, limite de charge à 60 % atteinte, à l'arrêt. Kilométrage 5136 km.
- A9. Le pack 52 kWh compte 92 cellules en série. Le BMS expose 96 emplacements, d'où les 96 signaux du dépôt : les cellules 93 à 96 lisent 0 V sur cette voiture.
- A10. Les BMS `DB` et `DC` et le freinage `2D` reprennent les DIDs de la Zoe Ph2 (CanZE). Le superviseur `DA` et l'onduleur `DF` non : mêmes numéros, autres longueurs.
- A11. Sur les commandes actuelles du dépôt, rejouées pendant le scan : 145 des 150 `DADB` répondent en 2026, les 3 `DADA` ne répondent pas, les 6 `743` en service `21` sont refusées, ainsi que `743` `22 020B` et `22 2008`.

## Pistes

Statuts : à explorer, en cours, confirmée, abandonnée.

| N° | Piste | Statut | Prochaine action |
|---|---|---|---|
| P1 | Scan complet `22 0000-FFFF` des 13 calculateurs 11 bits | En cours | Attendre la fin du scan Pelican |
| P2 | Calculateurs 11 bits manquants (multimédia, modem de charge, etc.) | En cours | Scanner les lots de `adresses-11-bits.md` |
| P3 | Lire `F010` à `F012` et `F197` sur les 13 calculateurs 11 bits pour obtenir leur nom réseau | À explorer | Couvert par P1, sinon scan ciblé de quelques secondes |
| P4 | Tri des DIDs de `DA` (superviseur) : vitesse, puissance, autonomie | En cours | La comparaison à la Zoe est négative (A10) : 928 inconnus à trier par relevés en roulage |
| P5 | Tri des DIDs de `DB` (BMS) non encore dans le dépôt | En cours | 306 identifiés sur 428 dans `pids-29bits/`, à valider puis ajouter au dépôt |
| P6 | `DC` : doublon de `DB` ou mesures distinctes | En cours | Rôle LBC2 établi, reste à repérer les DIDs qui doublonnent `DB` |
| P7 | `DD` chargeur et DC/DC : puissance de charge AC, réseau 12 V | En cours | Tension secteur et sortie DC/DC repérées. Relevé à faire charge AC en cours, puis DC |
| P8 | `DF` onduleur : régime, couple, températures moteur | À explorer | Relevé en roulage sur les plages `70xx` et `E1xx` |
| P9 | `98` : rôle exact du second calculateur thermique | À explorer | Relevé avec chauffage, puis préconditionnement batterie |
| P10 | `2D` freinage : vitesses de roue, part de freinage régénératif | À explorer | Relevé en roulage sur `4Bxx` à `4Dxx` |
| P11 | Commandes du dépôt valables seulement jusqu'en 2025 (filtre `dbgfilter`) | Confirmée | 145 sur 150 répondent (A11) : ouvrir le filtre à 2026, sauf `912E`, `91C9`, `91EF`, `91F0`, `925A` |
| P12 | Commandes `743` en service `21` du dépôt : toutes refusées sur la voiture 2026 | Confirmée | Restreindre ces commandes aux années où elles répondent |
| P13 | Calculateurs muets selon l'état du véhicule | À explorer | Les scans ont été faits branchée en AC (A8). Refaire la découverte prête à rouler, puis en charge DC |
| P16 | Deux formules du dépôt fausses pour cette batterie : `9005` (/10 et non /100) et `9006` (somme des cellules, /1024) | À explorer | Vérifier sur un second relevé puis corriger |
| P17 | Réponses longues tronquées (66 sur `D4`, 20 sur `DA`) | À explorer | Relire ces DIDs avec le contrôle de flux activé |
| P18 | `R5_CELL_NUMBER_79` absent de la commande `9256` du dépôt | À explorer | Ajouter le signal manquant |
| P19 | `DF` : les DIDs de 4 octets en `E1xx` seraient des flottants IEEE 754 (`E136` et `E137` donnent 356,6 V, la tension HT du moment) | À explorer | Vérifier en roulage et en charge, puis relire toute la plage avec ce décodage |
| P20 | Lecture de plusieurs DIDs dans une seule requête `22` | À explorer | Essai T0.3 du protocole : si elle est acceptée, le débit de suivi en roulage augmente nettement |
| P21 | Format d'export des sessions de scan Pelican, non documenté | À explorer | Essai T0.4 du protocole : exporter une session courte et l'examiner |
| P14 | Service `21` | Abandonnée | Refusé partout (A2), inutile de le scanner |
| P15 | Alias 11 bits de la chaîne de traction (`7E4`, `79B`, `792`) | Abandonnée | Muets, la traction est en 29 bits |

## Propositions

1. Changer d'état véhicule entre deux scans. Un DID qui change entre « contact mis », « prêt à rouler », « en charge AC » et « en charge DC » livre déjà la moitié de sa signification. Deux instantanés complets de `DA`, `DB` et `DD` dans deux états différents permettraient d'écarter tout ce qui est constant.
2. Écarter d'emblée les plages d'identification et de configuration (`F0xx`, `F1xx`, `F4xx`, `F8xx`, `FDxx`, `FExx`) du tri : elles ne portent pas de mesures.
3. Pour les essais routiers, noter à la main quelques repères horodatés : état de charge affiché, autonomie affichée, température extérieure, kilométrage, puissance de charge affichée par la borne. Ce sont les points d'ancrage des corrélations.
4. Commencer par les signaux qu'ABRP sait consommer : état de charge, tension et courant batterie, puissance, vitesse, température batterie, état de santé, capacité, température extérieure, kilométrage.
5. Prévenir OBDb avant toute publication d'outil fondé sur ces données (courriel obdb@clutch.engineering et Discord Pelican), comme le demande le dépôt. Une contribution au dépôt lui-même passe par une PR classique.

## Protocole d'essais (16/12/2026)

Le protocole est dans [protocole-essais.md](protocole-essais.md). Points qui engagent la suite :

- Débit mesuré dans le journal brut du scan : environ 20 requêtes par seconde en balayage PID Detector, environ 10 lectures par seconde en suivi normal, 0,25 à 0,4 s perdues à chaque changement de calculateur. Suivre tous les inconnus de `DA` et `DF` en roulage prendrait plus de deux minutes par tour.
- D'où deux méthodes. M1 : instantanés par plage restreinte au PID Detector, pour les états stables (arrêt, charge). M2 : suivi continu d'une liste courte en roulage. Les essais routiers sont construits en paliers tenus assez longtemps pour deux tours de liste.
- Les essais statiques passent avant la route : ils retirent de la liste tout ce qui ne change dans aucun état.
- M2 demande des signaux provisoires dans le `default.json` de la branche par défaut du fork, seule branche que Pelican charge. À décider avec le propriétaire, la branche de travail n'étant pas fusionnée dans `main`.
- Les fichiers bruts des essais restent hors du dépôt (VIN dans la table `ZSESSION`).

## Signaux provisoires pour le suivi en roulant (19/12/2026)

Le propriétaire a retenu la méthode M2 du protocole : des signaux provisoires dans `signalsets/v3/default.json`, que Pelican lit en boucle pendant les trajets. La liste est dans [signaux-provisoires.csv](signaux-provisoires.csv).

- Décision du propriétaire le 19/12/2026 : le travail est découpé par calculateur, en commençant par le superviseur `DA`. La première liste (239 DIDs, dont 155 de l'onduleur `DF`) est remplacée le jour même par une liste centrée sur `DA`. Les DIDs de l'onduleur reviendront à son tour.
- Seconde décision le même jour : couvrir tous les DIDs scannés du superviseur, y compris ceux dont le rôle est connu. La liste passe à 1 037 commandes, une par DID, limitées à l'année 2026 (`filter` `years`), identifiant `R5_UNK_<calculateur>_<DID>`, valeur brute non signée. Aucune formule n'est supposée : le dépouillement se fait sur les réponses brutes du journal Pelican.
- Superviseur `DA` : 1 034 des 1 040 DIDs. Les trois signaux déjà nommés (`F40D`, `F446`, `F4A6`) gardent leur commande. Trois DIDs sont exclus : `F190` et `F802` (VIN, que le schéma OBDb interdit de lire) et `F18C` (numéro de série).
- Repères hors superviseur : `2D` `4B04` (vitesse), `4B07` (accélération longitudinale), `4B0E` (pression de freinage). Sur `DA`, `F449` (pédale), `F461` (couple demandé) et `F4A4` (rapport) sont lus en priorité. Hypothèses du tri, non vérifiées.
- Pour les 178 réponses de plus de 4 octets (tables, historiques, chaînes), le signal ne porte que les 4 premiers octets : il sert à faire lire le DID, la réponse entière est dans le journal brut.
- Cadence demandée, par lot : repères 0,25 à 1 s ; 2 et 4 octets qui variaient à l'arrêt 1 s (20) ; autres 2 et 4 octets 2 s (326) ; 1 et 3 octets 5 s (451) ; tables 5 min (178) ; identification et masques 1 h (56). Elle ne sera pas tenue : à environ 10 lectures par seconde, un tour des quelque 800 DIDs courts prend de l'ordre de 1 min 30. Un palier doit donc durer 3 min, ou être répété.
- 19/12/2026, 12 h 20 : première session sur le fork. Pelican n'a chargé aucun signalset (pas d'évènement de chargement dans le journal, aucune requête `22`, seulement les PIDs standard). Le fichier est pourtant en ligne et valide. Pour isoler la cause, `main` est ramené à 23 signaux provisoires du superviseur (repères et DIDs qui variaient à l'arrêt), sans champ `filter`. La liste complète reste dans [signaux-provisoires.csv](signaux-provisoires.csv) et sera rétablie par étapes.
- Sur le fork, les 96 tensions de cellules (`229021` à `229083`) passent d'une lecture par seconde à une par minute, à la demande du propriétaire, pour laisser du débit aux signaux provisoires. À rétablir ou à discuter avant toute proposition au dépôt OBDb.
- Les 821 commandes à réponse courte ont un cas de test 2026 tiré du scan du 16/12 (valeur brute). Pas de cas de test pour les réponses longues, pour ne pas publier leur contenu. 1 133 tests passent, schéma valide.
- Ces signaux sont un outil d'investigation. Ils sont à retirer ou à remplacer par des signaux nommés avant toute proposition au dépôt OBDb.

## Suivi en roulant par Car Scanner (19/12/2026)

- Pelican n'a jamais chargé le signalset du fork. Trois sessions exportées le montrent : aucun évènement de chargement, aucune requête `22` propre à Renault, seulement les PIDs standard. Essais successifs sur `main` du fork : 1 037 signaux, 23 signaux, un seul signal ajouté au fichier d'origine (avec puis sans cas de test, puis en candidat `dbg` comme le fait le dépôt d'origine). Cause non trouvée ; la question est à poser au développeur de Pelican par le propriétaire. `main` du fork est revenu à l'identique du dépôt OBDb ; l'état intermédiaire est gardé dans la branche `backup/main-2026-12-19`.
- Méthode de remplacement (M3 du [protocole](protocole-essais.md)) : capteurs personnalisés de Car Scanner, importés depuis un fichier généré à partir de [signaux-provisoires.csv](signaux-provisoires.csv). Les en-têtes 29 bits passent, le débit est de 14 à 22 lectures par seconde, et l'enregistrement s'exporte en CSV, une ligne par lecture.
- Premier relevé complet du superviseur le 19/12/2026 : arrêt, 14 min de route, charge rapide. 746 DIDs constants, 291 variables. Les correspondances trouvées (régime moteur, régime de roue, pédale, SOC, odomètre, courant et puissance de charge) sont dans [hypotheses-pids.md](hypotheses-pids.md), le tri complet dans [essais/2026-12-19-tri-da.csv](essais/2026-12-19-tri-da.csv).
- Oubli corrigé : `F40D`, `F446` et `F4A6`, déjà nommés dans le signalset, manquaient à la liste provisoire. Ils sont dans la liste réduite du relevé suivant (296 capteurs).
- Suite : essai à l'arrêt, une action à la fois, pour nommer les états ; second trajet avec la liste réduite ; même relevé en charge AC ; puis le calculateur suivant.
- Second relevé le 19/12/2026 (liste réduite, 18,7 km, actions annoncées à la voix par le propriétaire) : `F40D` et `F4A6` confirmés en roulant ; états proposés pour le sélecteur (`020D`), la pédale de frein (`01F3` et cinq autres), le frein de parking (`0296`), la pédale d'accélérateur relâchée (`0295`) et la climatisation (`E157`). Niveau de régénération, auto hold, ceinture, portes et feux de détresse non trouvés sur le superviseur. Les annonces sont en avance de 37 s sur l'horloge de l'enregistrement. Les états n'étant lus que toutes les 30 s, ils sont à relire à chaque cycle au prochain essai.
- Les enregistrements bruts et les exports de l'application de suivi (qui contiennent des positions) restent hors du dépôt.

## Recoupement des trois fils (16/12/2026)

Relecture croisée de `ecus.md`, `adresses-11-bits.md` et `pids-29bits/`, vérifiée sur les données brutes.

Corrigé dans `ecus.md` et dans ce journal :

- Décomptes de DIDs sous-estimés de 90 (source `results.ecumap` incomplète). Chiffres alignés sur `pids-29bits/`.
- « Aucun calculateur n'accepte `10 C0` » était trop large : seuls les 11 bits ont été testés.
- Rôle de `DC` précisé (LBC2, isolement), confiance relevée de 3 à 4.
- Commandes `DADA` du dépôt : elles ne répondent pas, il était faux de les dire décodées.
- État du véhicule renseigné.

Signalé dans `pids-29bits/`, corrigé le jour même par le fil concerné (`4B0C` et `012F` ramenés à 2/5, fichier renommé `ecu-98-hvac2.md`) :

- `2D` `4B0C` (vitesse de lacet) : la formule Zoe donne -6366 °/s à l'arrêt, valeur impossible. L'indice 4/5 est trop haut, la formule ne se transpose pas.
- `2D` `012F` (tension d'alimentation) : 15,3 V, alors que le 12 V est lu entre 12,9 et 14,8 V ailleurs au même moment. Échelle à revoir.
- Point 6 du README (« la voiture semblait branchée, à confirmer ») : confirmé, à reformuler.
- `98` est titré « Climatisation » alors que `744` est le calculateur de climatisation habitacle. Reprendre l'intitulé « HVAC2, second calculateur thermique ».

Signalé dans `adresses-11-bits.md`, corrigé le jour même :

- Le lot 3 (« déjà muettes, à retester voiture branchée ») tombe : la voiture était branchée pendant les scans. Il faut l'inverser en « à retester prête à rouler et en charge DC ».
- Le lot 3 range `7D8`, `719` et `756` parmi les adresses déjà muettes alors que le lot 1 les donne comme jamais testées. Elles n'ont pas été testées.
- Lot 4 : `703`/`723` et `71F`/`73F` écoutent sur l'adresse de requête d'un calculateur connu (radar, bruiteur), et `715`/`735`, `741`/`761` sur l'adresse de réponse d'un calculateur connu. `75E`/`77E` écoute la même réponse que `75A`/`77E` du lot 1. Ces cinq paires sont à retirer ou à justifier.
- Sigles : `7CA` est noté DCM, `745` UCH. Sans conséquence, mais `ecus.md` fait référence pour les noms.

Vérifié et concordant entre les trois fils : les 8 adresses 29 bits, les 13 paires 11 bits et leurs 55 paires muettes, les fournisseurs et références, le refus du service `21`, la réponse en attente `7F 22 78` de `7CA`, le masquage du VIN et des numéros de série.

Le « 92 ou 96 cellules » n'est pas une incohérence : voir A9.

## Validation des signaux batterie pour 2026 (16/12/2026)

Premier changement du signalset tiré du scan 29 bits. Source : les réponses du
BMS (`DADB`) enregistrées pendant le scan, à la fois par le balayage et par
l'interrogation périodique du signalset existant, voiture branchée, charge
terminée à 60 %.

Ce qui a changé dans `signalsets/v3/default.json` :

- 141 commandes `DADB` du fork répondent en 2026 et décodent des valeurs
  cohérentes. Leur `dbgfilter` passe de `from: 2026` à `from: 2027` : elles
  sont confirmées pour 2025 et 2026.
- `229005` (tension du pack) : échelle /10 au lieu de /100. 357,2 à 358,7 V
  pendant le scan, au lieu de 35,7 V.
- `229006` : c'est la somme des tensions cellules en /1024 et non une moyenne.
  Le signal `R5_AVG_V_CELLS` devient `R5_CELL_V_SUM`. Il suit `229005` à
  0,2 V près. Les relevés 2025 déjà présents dans les tests donnent eux aussi
  des valeurs cohérentes avec les nouvelles formules (352,8 V et 352,7 V).
- `22925F` ajouté : odomètre en /100 km (`R5_ODO`, 5 136,31 km), recoupé avec
  `DADA 22F4A6` et l'ABS. Un seul relevé, confirmé pour 2026 seulement.
- Métriques suggérées : `stateOfCharge` sur `229002` (SOC utilisateur, 59,9 %
  pour 60 % affichés), `stateOfHealth` sur `229003`, `tractionBatteryVoltage`
  sur `229005`, `odometer` sur `22925F`.
- Huit commandes refusées en 2026 (NRC `31`) reçoivent `filter: {to: 2025}` et
  ne sont plus interrogées à partir de 2026 : `DADA 222003`, `2220FE`,
  `2221CC`, `DADB 22912E`, `2291C9`, `2291EF`, `2291F0`, `22925A`.

Tests : 142 fichiers dans `tests/test_cases/2026/commands/`, jusqu'à cinq
réponses distinctes par commande, et `command_support.yaml` 2026 complété. Les
deux tests 2025 de `229005` et `229006` suivent les nouvelles formules. La
suite passe en entier avec le harnais `OBDb/.schemas` (309 fichiers), le
schéma JSON et le contrôle de chevauchement des signaux aussi.

Laissé de côté, à reprendre :

- `229129`, `2291CC`, `229256`, `22927A` restent en débogage pour 2026. La
  réponse est plus courte que ce que le signalset décrit (2 octets pour 4,
  12 pour 32) : les positions de bits sont à refaire.
- `229284` (courant batterie) n'a pas de métrique `tractionBatteryCurrent` :
  le signe reste à confirmer en roulage et en charge.
- `2291C8` est l'énergie disponible (31,0 à 31,4 kWh à 60 %) et non la
  capacité du pack : pas de métrique `tractionBatteryCapacity`.
- Les commandes `743` (combiné) répondent en service `22` mais portent des
  noms de voiture thermique et des valeurs figées : non confirmées. Celles en
  service `21` sont refusées (NRC `11`).
- Candidats suivants pour ABRP, probables mais pas encore dans le signalset :
  `229243` (énergie chargée cumulée), `229247` (énergie régénérée), `229018`
  (puissance de charge maximale). Il manque aussi vitesse, puissance, état de
  charge en cours et prise branchée, à chercher côté `DA` et `DD`.

## Configuration ABRP (16/12/2026)

Détail dans [abrp.md](abrp.md).

- ABRP peut interroger plusieurs calculateurs : la liste officielle de la Zoe
  Ph2 place `ATSH`, `ATCRA` et `ATFCSH` dans la boucle de commandes. À vérifier
  dans l'éditeur de l'application.
- La configuration actuelle du propriétaire (BMS `DB`, sept commandes) est
  cohérente : initialisation, commandes et clés sont justes. Ses équations
  restent à relever.
- Proposition : ajouter `22925F` (odomètre) et `229243` (énergie chargée), puis
  dans un second temps `DADA 22F40D` (vitesse) et `22F446` (température
  extérieure).
- Le courant s'écrit `-0.001*(Signed(B)*65536+C*256+D)` faute de 32 bits signés
  dans ABRP ; l'application offre en fait `INT32(SIGNED(A):B:C:D)`.
- Signe du courant `229284` confirmé en roulage par le propriétaire : avec
  `-brut/1000`, la puissance calculée par ABRP est positive en traction et
  négative au lever de pied. Reste à le voir négatif en charge.

## Questions ouvertes

- Qui est le fournisseur `e2cad` du BMS, et à quoi correspondent les codes `A427`, `A701`, `D807`, `U2F`, `255414`, `B408` ?
- La voiture a-t-elle la pompe à chaleur et le régulateur adaptatif ? Cela trancherait `98` et `723`.
- Le scan CarScanner de 18 h a-t-il été fait dans le même état que le scan Pelican (branchée) ?

## Historique

| Date | Événement |
|---|---|
| 16/12/2026 | Scan Pelican 29 bits complet (découverte, services `21` et `22`), environ 7 h |
| 16/12/2026 | Scan ECU CarScanner 11 et 29 bits, lecture des DTC |
| 16/12/2026 | Scan de test Pelican 11 bits (`22 F180-F1A0`) sur 13 calculateurs |
| 16/12/2026 | Création de l'inventaire des calculateurs et de ce journal |
| 16/12/2026 | Tri des DIDs 29 bits et liste d'adresses 11 bits livrés par les autres fils, recoupement des trois |
| 16/12/2026 | Protocole d'essais statiques, en charge et sur route rédigé |
| 16/12/2026 | Signaux batterie `DADB` validés pour 2026, formules `229005` et `229006` corrigées, odomètre ajouté, 142 tests 2026 |
| 16/12/2026 | Configuration ABRP analysée et proposée (`abrp.md`) |
| 19/12/2026 | Signaux provisoires `R5_UNK_` ajoutés au signalset pour le suivi en roulant, puis recentrés sur le superviseur et étendus à tous ses DIDs scannés : 1 034 DIDs de `DA` et 3 repères `2D` |
| 19/12/2026 | Pelican ne charge pas le fork : bascule sur les capteurs personnalisés de Car Scanner. Premier relevé complet du superviseur (arrêt, route, charge rapide) : 746 constants, 291 variables, premières correspondances |
| 19/12/2026 | Second relevé du superviseur avec actions annoncées : vitesse et odomètre `F4xx` confirmés, premiers états nommés (sélecteur, frein, frein de parking, climatisation) |
| 19/12/2026 | Essai à l'arrêt sur 85 états du superviseur : pédale de frein, sélecteur, marche arrière, rapport engagé et frein de parking identifiés ; régénération et auto hold à rechercher dans la liste complète |
| 19/12/2026 | Rebalayage complet du superviseur (1 040 DIDs) avec changements de régénération, d'auto hold et de climatisation en roulant : ni la régénération ni l'auto hold ne sont trouvés sur `DA` ; contact (`22E16A`) et climatisation (`220186`, `22018F`) ajoutés aux candidats |
| 19/12/2026 | Relevé de validation des 91 capteurs nommés du superviseur (trajet de 8 km et début de charge alternative) : vitesse, kilométrage, régime, tensions, état de charge, pédales, contact, prêt à rouler, sélecteur et frein de parking confirmés face aux PIDs normalisés |
| 19/12/2026 | Relevé complet du superviseur pendant une charge alternative, comparé à la charge rapide : indicateurs « charge en cours », type de charge (`22305A`) et candidats du côté alternatif (`22304E` vers 219) |
| 19/12/2026 | Premier suivi en direct du chargeur `DD` (arrêt, débranchement, reprise d'une charge alternative) : tension et fréquence du secteur, haute tension et réseau 14 V confirmés ; courant autorisé, courant de sortie, puissance et état du chargeur proposés |
| 19/12/2026 | Bilan de la session recoupé avec l'inventaire du 16/12 (`bilan-2026-12-19.md`) : attributions confirmées, contredites et nouvelles pour `DA` et `DD` |
| 19/12/2026 | Inventaire `pids-29bits/` mis à jour pour `DA` et `DD` : 95 et 30 DIDs identifiés (contre 40 et 22), attributions contredites retirées |
