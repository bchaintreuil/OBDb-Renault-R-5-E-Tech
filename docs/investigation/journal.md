# Journal d'investigation

Objectif : étendre la base OBDb pour la Renault 5 E-Tech en décodant les données lisibles sur la prise OBD, d'abord celles utiles à la planification de trajet (ABRP et applications voisines). Lecture seule, démarche open source.

Véhicule de référence : Renault 5 E-Tech 2026, techno, 52 kWh.

Dernière mise à jour : 16/12/2026.

## Documents de l'investigation

| Fichier | Contenu |
|---|---|
| [journal.md](journal.md) | Ce fichier : état, pistes, décisions |
| [ecus.md](ecus.md) | Inventaire des calculateurs, adresses, identification, fonction et confiance |
| `adresses-11-bits.md` | Adresses 11 bits supplémentaires à scanner (autre fil de travail) |
| Tri des PIDs 29 bits | À venir (autre fil de travail) |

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
| 2. Identifiants lisibles | Fait : 2671 DIDs sur 8 calculateurs | Scan en cours sur les 13 |
| 3. Hypothèses | À faire | À faire |
| 4. Essais | À faire | À faire |

## Acquis

- A1. Le bus 29 bits porte exactement 8 calculateurs : `2D`, `98`, `D4`, `DA`, `DB`, `DC`, `DD`, `DF`. Pelican a balayé les 256 adresses, CarScanner trouve les mêmes.
- A2. Le service `21` n'existe sur aucun calculateur, ni les sessions KWP `10 C0`. Seul l'UDS `22` sert.
- A3. Trois calculateurs répondent à l'OBD-II légal : `DA` (PCM), `DB` (BECM), `DD` (BCCM).
- A4. Volume de DIDs lisibles en 29 bits : `DA` 1020, `DF` 661, `DB` 428, `2D` 204, `DD` 133, `DC` 93, `98` 80, `D4` 52.
- A5. `F011` donne le nom réseau Renault du calculateur (`R` + fournisseur + fonction), `F1A0` la version de diagnostic.
- A6. Les noms CarScanner sont peu fiables. Cinq sur treize sont faux ou trompeurs en 11 bits. Détail dans [ecus.md](ecus.md).
- A7. `DB` et `DC` partagent le même numéro de série : un seul BMS physique sous deux adresses.

## Pistes

Statuts : à explorer, en cours, confirmée, abandonnée.

| N° | Piste | Statut | Prochaine action |
|---|---|---|---|
| P1 | Scan complet `22 0000-FFFF` des 13 calculateurs 11 bits | En cours | Attendre la fin du scan Pelican |
| P2 | Calculateurs 11 bits manquants (multimédia, modem de charge, etc.) | En cours | Scanner les lots de `adresses-11-bits.md` |
| P3 | Lire `F010` à `F012` et `F197` sur les 13 calculateurs 11 bits pour obtenir leur nom réseau | À explorer | Couvert par P1, sinon scan ciblé de quelques secondes |
| P4 | Tri des DIDs de `DA` (superviseur) : vitesse, puissance, autonomie, état de charge affiché | À explorer | Comparer aux DIDs Zoe `DADA` d'OBDb et à CanZE |
| P5 | Tri des DIDs de `DB` (BMS) non encore dans le dépôt : 428 lisibles pour 150 commandes décodées | À explorer | Lister les DIDs lisibles absents du dépôt |
| P6 | `DC` : doublon de `DB` ou mesures distinctes | À explorer | Comparer les réponses DID par DID |
| P7 | `DD` chargeur et DC/DC : puissance de charge AC, réseau 12 V | À explorer | Nouveau scan voiture branchée en AC |
| P8 | `DF` onduleur : régime, couple, températures moteur | À explorer | Relevé en roulage sur les plages `70xx` et `E1xx` |
| P9 | `98` : rôle exact du second calculateur thermique | À explorer | Relevé avec chauffage, puis préconditionnement batterie |
| P10 | `2D` freinage : vitesses de roue, part de freinage régénératif | À explorer | Relevé en roulage sur `4Bxx` à `4Dxx` |
| P11 | Commandes du dépôt valables seulement jusqu'en 2025 (filtre `dbgfilter`) | À explorer | Rejouer les 150 commandes `DB` sur la voiture 2026 |
| P12 | Commandes `743` en service `21` du dépôt : toutes refusées sur la voiture 2026 | À explorer | Vérifier puis restreindre ces commandes aux années concernées |
| P13 | Calculateurs muets hors charge (modem CPL, chargeur) | À explorer | Refaire la découverte voiture branchée, AC puis DC |
| P14 | Service `21` | Abandonnée | Refusé partout (A2), inutile de le scanner |
| P15 | Alias 11 bits de la chaîne de traction (`7E4`, `79B`, `792`) | Abandonnée | Muets, la traction est en 29 bits |

## Propositions

1. Changer d'état véhicule entre deux scans. Un DID qui change entre « contact mis », « prêt à rouler », « en charge AC » et « en charge DC » livre déjà la moitié de sa signification. Deux instantanés complets de `DA`, `DB` et `DD` dans deux états différents permettraient d'écarter tout ce qui est constant.
2. Écarter d'emblée les plages d'identification et de configuration (`F0xx`, `F1xx`, `F4xx`, `F8xx`, `FDxx`, `FExx`) du tri : elles ne portent pas de mesures.
3. Pour les essais routiers, noter à la main quelques repères horodatés : état de charge affiché, autonomie affichée, température extérieure, kilométrage, puissance de charge affichée par la borne. Ce sont les points d'ancrage des corrélations.
4. Commencer par les signaux qu'ABRP sait consommer : état de charge, tension et courant batterie, puissance, vitesse, température batterie, état de santé, capacité, température extérieure, kilométrage.
5. Prévenir OBDb avant toute publication d'outil fondé sur ces données (courriel obdb@clutch.engineering et Discord Pelican), comme le demande le dépôt. Une contribution au dépôt lui-même passe par une PR classique.

## Questions ouvertes

- Qui est le fournisseur `e2cad` du BMS, et à quoi correspondent les codes `A427`, `A701`, `D807`, `U2F`, `255414`, `B408` ?
- La voiture a-t-elle la pompe à chaleur et le régulateur adaptatif ? Cela trancherait `98` et `723`.
- Dans quel état était la voiture pendant les scans (contact, prêt à rouler, branchée) ?

## Historique

| Date | Événement |
|---|---|
| 16/12/2026 | Scan Pelican 29 bits complet (découverte, services `21` et `22`), environ 7 h |
| 16/12/2026 | Scan ECU CarScanner 11 et 29 bits, lecture des DTC |
| 16/12/2026 | Scan de test Pelican 11 bits (`22 F180-F1A0`) sur 13 calculateurs |
| 16/12/2026 | Création de l'inventaire des calculateurs et de ce journal |
