# Bus OBD 11 bits : adresses supplémentaires à scanner

État au 16/12/2026. Véhicule : Renault 5 E-Tech 2026, techno, 52 kWh (projet X1316, architecture SWEET400).

Objectif : trouver les calculateurs 11 bits que la liste interne de CarScanner aurait manqués, pour les ajouter au scan de PIDs Pelican. Tout ce qui est proposé ici est de la lecture seule (service `22`).

## Ce qui est déjà couvert

CarScanner a interrogé 68 paires 11 bits (500 kbit/s) avec `10C0` puis `1081`. Treize ont répondu, les mêmes que dans le scan de test Pelican :

| Requête | Réponse | Nom CarScanner | Sigle Renault (table DDT) | Fournisseur lu (`F18A`) |
|---|---|---|---|---|
| `70C` | `700` | Chassis | IDM-CDM, module de dynamique intégré | A701 |
| `723` | `735` | Intelligent brake assist | FRRAD, radar avant | Bosch |
| `73F` | `761` | Vehicle stability control | VSP, bruiteur piétons (même paire que IPA) | U2F |
| `742` | `762` | Active steering (DAST3) | EPS, direction assistée | NSK |
| `743` | `763` | Dashboard | TDB, combiné | Visteon |
| `744` | `764` | Heater & air conditioning | HVAC | BHTC |
| `745` | `765` | BCM | UCH, habitacle | Continental |
| `74D` | `76D` | IPDM | USM / UPC-EMM | D807 |
| `74E` | `76E` | Sonar | Parking Sonar | Valeo |
| `752` | `772` | SRS/Airbags | Airbag-SRS | 255414 |
| `799` | `7B9` | Hands free | HFM, accès mains libres | Continental |
| `7CA` | `7DA` | Inter-vehicle communication | DCM, boîtier télématique | Valeo |
| `7DC` | `7DD` | Side magic bumper | FCAM, caméra frontale | ZF |

Les sigles Renault viennent de la table d'adressage de ddt4all et de CanZE (Zoe Ph2), qui donnent les mêmes paires. Ils sont plus fiables que les noms CarScanner, mais restent à confirmer par les PIDs.

Les 55 autres paires testées par CarScanner sont restées muettes. La liste complète est en annexe.

## Méthode

1. Référence : la table d'adressage Renault de ddt4all (`projects.json`, 145 entrées 11 bits, identique pour tous les projets dont X1316 « Renault R5 (EV) »), recoupée avec les fichiers `_Ecus.csv` de CanZE (Zoe, Zoe Ph2, Twingo 3 Ph2) et les en-têtes utilisés dans les dépôts OBDb voisins (Zoe, Mégane E-Tech, Dacia Spring, Clio, Twingo, Leaf).
2. Soustraction des 68 paires déjà testées par CarScanner.
3. Retrait des paires dont une adresse est sous `0x700` (entrées Daimler/Smart de la table, hors plage de diagnostic Renault) et de `742`/`771` (`742` est la direction assistée, qui répond sur `762`). Je déconseille d'émettre sous `0x700` : ces identifiants peuvent être ceux de trames fonctionnelles.
4. Classement par vraisemblance au vu de l'équipement de la voiture.

Convention observée : réponse = requête + `0x20` pour la plupart des adresses `700`-`75F` et `780`-`79F`, requête + `8` pour `7E0`-`7E7`, et des paires irrégulières ailleurs (`70C`/`700`, `723`/`735`, `73F`/`761`, `7CA`/`7DA`, `7DC`/`7DD`).

## Lot 1 : jamais testées, plausibles sur la R5 (15 paires)

| Requête | Réponse | Requête (déc.) | Réponse (déc.) | Sigle Renault | Fonction attendue |
|---|---|---|---|---|---|
| `7C5` | `7C4` | 1989 | 1988 | e-shifter | Commande de marche au volant (sélecteur R/N/D électronique) |
| `786` | `7A6` | 1926 | 1958 | DMS | Sélecteur de modes de conduite (bouton Multi-Sense) |
| `7D8` | `7C8` | 2008 | 1992 | PLC-PLGW | Modem CPL de charge (CCS, charge bidirectionnelle V2L/V2G). À tester en charge active |
| `746` | `726` | 1862 | 1830 | SCCM | Module de colonne de direction (commodos). CarScanner a testé 746 mais en écoutant 783 |
| `7AA` | `7AD` | 1962 | 1965 | WCGS | Chargeur de smartphone à induction, si la voiture en est équipée |
| `714` | `734` | 1812 | 1844 | MIU | Interface multimédia (OpenR Link) |
| `708` | `728` | 1800 | 1832 | DIU-MID | Afficheur numérique / écran conducteur |
| `756` | `776` | 1878 | 1910 | Superviseur-DCDC | Alias 11 bits du chargeur/DCDC vu en 29 bits (DD) |
| `719` | `739` | 1817 | 1849 | VCCU | Contrôleur de charge véhicule. À tester en charge active |
| `75A` | `77E` | 1882 | 1918 | PEB | Électronique de puissance (alias possible de l'onduleur DF) |
| `785` | `7A5` | 1925 | 1957 | INSULATOR | Passerelle CAN1-CAN2 |
| `78A` | `7D7` | 1930 | 2007 | CSHV | Sécurité haute tension véhicule à l'arrêt (airbag) |
| `788` | `7A8` | 1928 | 1960 | SR | Enregistreur d'événements (obligatoire GSR2, peut être intégré à l'airbag) |
| `7C7` | `7D3` | 1991 | 2003 | SIB | Boîtier d'interface sécurisé |
| `70B` | `72B` | 1803 | 1835 | DDR | Enregistreur de données de diagnostic |

## Lot 2 : jamais testées, peu probables (15 paires)

| Requête | Réponse | Requête (déc.) | Réponse (déc.) | Sigle Renault | Fonction attendue |
|---|---|---|---|---|---|
| `705` | `725` | 1797 | 1829 | DDCM | Module porte conducteur |
| `706` | `726` | 1798 | 1830 | PDCM | Module porte passager |
| `711` | `731` | 1809 | 1841 | Additional Heater | Chauffage additionnel |
| `712` | `732` | 1810 | 1842 | Audio | Unité audio |
| `716` | `736` | 1814 | 1846 | LDCM | Module porte gauche / siège à mémoire |
| `717` | `737` | 1815 | 1847 | RDCM | Module porte droite |
| `750` | `770` | 1872 | 1904 | HFCK | Kit mains libres |
| `751` | `771` | 1873 | 1905 | HLS | Gestion des feux de route |
| `780` | `7A0` | 1920 | 1952 | C-Box | Boîtier de connectivité |
| `78B` | `7AB` | 1931 | 1963 | AFBCU | Boîtier carrosserie additionnel |
| `79F` | `7A7` | 1951 | 1959 | Steering Wheel Switch | Commandes au volant |
| `7C6` | `7D1` | 1990 | 2001 | WSU | Unité de pare-brise |
| `7CD` | `7CF` | 1997 | 1999 | Engineering | Module d'ingénierie |
| `7D6` | `7D2` | 2006 | 2002 | AAM / BAC | Module d'adaptation / adaptateur CAN |
| `7E2` | `7EA` | 2018 | 2026 | LNG | Gaz naturel (thermique, très improbable) |

Cinq paires de plus réutilisent une adresse de requête déjà présente ailleurs avec une autre adresse de réponse. Pelican n'accepte qu'une adresse de réponse par adresse de requête, il faut donc un passage séparé :

| Requête | Réponse | Requête (déc.) | Réponse (déc.) | Sigle Renault |
|---|---|---|---|---|
| `711` | `701` | 1809 | 1793 | Nav2 / SOUND (AMP) / ASBM |
| `714` | `704` | 1812 | 1796 | Tuner Box |
| `7C6` | `7C7` | 1990 | 1991 | TransAxle Control Unit |
| `79C` | `79D` | 1948 | 1949 | Tachygraphe |
| `74F` | `757` | 1871 | 1879 | Capteur de batterie 12 V intelligent |

## Lot 3 : déjà muettes, à retester dans un autre état du véhicule

Le scan CarScanner a été fait voiture branchée en AC, limite de charge à 60 % (confirmé par le propriétaire). D'après le fil d'inventaire des ECUs, la charge était terminée. Ces trois paires étaient donc muettes voiture branchée. À retester prête à rouler, puis en charge active (DC si possible) :

| Requête | Réponse | Requête (déc.) | Réponse (déc.) | Sigle Renault |
|---|---|---|---|---|
| `792` | `793` | 1938 | 1939 | BCB (chargeur) |
| `79B` | `7BB` | 1947 | 1979 | LBC (EV) |
| `7E4` | `7EC` | 2020 | 2028 | EVC |

Les équivalents 29 bits de la chaîne de traction répondent déjà (`DA`, `DB`, `DC`, `DD`, `DF`), donc ces alias 11 bits sont peu probables. Les paires de charge du lot 1 (`7D8`/`7C8`, `719`/`739`, `756`/`776`) n'ont jamais été testées : si elles restent muettes voiture branchée, les refaire aussi dans ces deux états.

## Lot 4 : balayage des trous par convention (10 paires)

Adresses de requête absentes de toutes les tables, testées avec réponse = requête + `0x20`. Rendement attendu faible. Sont exclues les paires qui écouteraient sur l'adresse de requête ou de réponse d'un calculateur connu (`703`/`723`, `71F`/`73F`, `715`/`735`, `741`/`761`) et celles qui attendent la même réponse qu'une paire des lots 1 et 2 (`75E`/`77E`, `787`/`7A7`, `78D`/`7AD`).

| Requête | Réponse | Requête (déc.) | Réponse (déc.) |
|---|---|---|---|
| `702` | `722` | 1794 | 1826 |
| `70D` | `72D` | 1805 | 1837 |
| `71B` | `73B` | 1819 | 1851 |
| `71C` | `73C` | 1820 | 1852 |
| `71D` | `73D` | 1821 | 1853 |
| `71E` | `73E` | 1822 | 1854 |
| `757` | `777` | 1879 | 1911 |
| `75F` | `77F` | 1887 | 1919 |
| `789` | `7A9` | 1929 | 1961 |
| `79E` | `7BE` | 1950 | 1982 |

## Réglages Pelican

- Débit 500 kbit/s, service `22` seul.
- Pour la découverte, garder la plage courte du scan de test : `F180` à `F1A0` (61824 à 61856). Les treize calculateurs connus y répondent tous. Lancer le balayage complet seulement sur les adresses qui répondent.
- Délai par défaut. `7CA` avait eu besoin de 125 ms car il répond d'abord `7F 22 78` (réponse en attente). Si un nouveau calculateur ne renvoie que des réponses partielles, monter le délai.

Le `configuration.json` du scan de test stocke les adresses en décimal. Blocs équivalents pour la section `generic11bit`, non testés à l'import :

Lot 1 :

```json
{"selectedECUs":[1800,1803,1812,1817,1862,1878,1882,1925,1926,1928,1930,1962,1989,1991,2008],"addressing":[1989,{"receiveAddress":1988,"flowControl":{}},1926,{"receiveAddress":1958,"flowControl":{}},2008,{"receiveAddress":1992,"flowControl":{}},1862,{"receiveAddress":1830,"flowControl":{}},1962,{"receiveAddress":1965,"flowControl":{}},1812,{"receiveAddress":1844,"flowControl":{}},1800,{"receiveAddress":1832,"flowControl":{}},1878,{"receiveAddress":1910,"flowControl":{}},1817,{"receiveAddress":1849,"flowControl":{}},1882,{"receiveAddress":1918,"flowControl":{}},1925,{"receiveAddress":1957,"flowControl":{}},1930,{"receiveAddress":2007,"flowControl":{}},1928,{"receiveAddress":1960,"flowControl":{}},1991,{"receiveAddress":2003,"flowControl":{}},1803,{"receiveAddress":1835,"flowControl":{}}]}
```

Lot 2 :

```json
{"selectedECUs":[1797,1798,1809,1810,1814,1815,1872,1873,1920,1931,1951,1990,1997,2006,2018],"addressing":[1797,{"receiveAddress":1829,"flowControl":{}},1798,{"receiveAddress":1830,"flowControl":{}},1809,{"receiveAddress":1841,"flowControl":{}},1810,{"receiveAddress":1842,"flowControl":{}},1814,{"receiveAddress":1846,"flowControl":{}},1815,{"receiveAddress":1847,"flowControl":{}},1872,{"receiveAddress":1904,"flowControl":{}},1873,{"receiveAddress":1905,"flowControl":{}},1920,{"receiveAddress":1952,"flowControl":{}},1931,{"receiveAddress":1963,"flowControl":{}},1951,{"receiveAddress":1959,"flowControl":{}},1990,{"receiveAddress":2001,"flowControl":{}},1997,{"receiveAddress":1999,"flowControl":{}},2006,{"receiveAddress":2002,"flowControl":{}},2018,{"receiveAddress":2026,"flowControl":{}}]}
```

Lot 4 :

```json
{"selectedECUs":[1794,1805,1819,1820,1821,1822,1879,1887,1929,1950],"addressing":[1794,{"receiveAddress":1826,"flowControl":{}},1805,{"receiveAddress":1837,"flowControl":{}},1819,{"receiveAddress":1851,"flowControl":{}},1820,{"receiveAddress":1852,"flowControl":{}},1821,{"receiveAddress":1853,"flowControl":{}},1822,{"receiveAddress":1854,"flowControl":{}},1879,{"receiveAddress":1911,"flowControl":{}},1887,{"receiveAddress":1919,"flowControl":{}},1929,{"receiveAddress":1961,"flowControl":{}},1950,{"receiveAddress":1982,"flowControl":{}}]}
```

## Alternative exhaustive : écouter toutes les réponses

Deviner l'adresse de réponse est la vraie limite. Un terminal ELM327 permet de s'en passer en acceptant n'importe quelle réponse `7xx` :

```
ATSP6
ATH1
ATCRA 7XX        (ou ATCF 700 puis ATCM 700 si le X n'est pas accepté)
ATSH 700
22F1A0
ATSH 701
22F1A0
...
```

`22F1A0` est une lecture à réponse courte (une seule trame), supportée par les treize calculateurs connus. L'identifiant de la trame reçue donne directement l'adresse de réponse. 256 requêtes couvrent `700`-`7FF`, soit quelques minutes avec un script. Sauter les adresses de réponse déjà connues.

## Observations annexes

- Dans `results.ecumap` du scan de test, les réponses multi-trames contiennent encore les en-têtes des trames suivantes (`76E21…`, `76E22…`) mêlés aux données. À vérifier avant de décoder des PIDs longs sur le bus 11 bits.
- Le journal CarScanner contient des effacements de défauts (`04`, `14FFFFFF`) vers 18:3x, ce qui explique la différence entre les deux rapports d'erreurs.

## Annexe : paires testées par CarScanner sans réponse

`6FA`/`49F`, `701`/`721`, `704`/`724`, `707`/`727`, `709`/`729`, `70A`/`72A`, `70E`/`70F`, `710`/`730`, `713`/`733`, `718`/`738`, `71A`/`73A`, `73D`/`73E`, `740`/`760`, `746`/`783`, `747`/`767`, `748`/`768`, `749`/`74A`, `74B`/`76B`, `74C`/`76C`, `74F`/`76F`, `753`/`773`, `754`/`774`, `755`/`775`, `758`/`778`, `759`/`779`, `75B`/`77B`, `75C`/`77C`, `75D`/`77D`, `781`/`7C2`, `782`/`7A2`, `784`/`78C`, `78E`/`78F`, `790`/`791`, `792`/`793`, `795`/`7B5`, `796`/`7B6`, `797`/`79A`, `798`/`794`, `79B`/`7BB`, `79C`/`7BC`, `79D`/`7BD`, `7A1`/`7A9`, `7A4`/`7AC`, `7B0`/`7B8`, `7B7`/`7BA`, `7C3`/`7C9`, `7D4`/`7D5`, `7D9`/`7DB`, `7E0`/`7E8`, `7E1`/`7E9`, `7E3`/`7EB`, `7E4`/`7EC`, `7E5`/`7ED`, `7E6`/`7EE`, `7E7`/`7EF`.

## Sources

- ddt4all, `src/ddt4all/resources/projects.json` : https://github.com/cedricp/ddt4all
- CanZE, `app/src/main/assets/*/_Ecus.csv` : https://github.com/fesch/CanZE
- Dépôts OBDb Renault, Dacia, Nissan : https://github.com/OBDb
- Fichiers du projet : `log ELM CarScanner.txt`, `ECUs scan - CarScanner.txt`, scan de test Pelican 11 bits.
