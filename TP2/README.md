# energy-pipeline

Ce projet nettoie la consommation électrique de la région Provence-Alpes-Côte d'Azur et la météo de Marseille, puis les assemble dans une table horaire unique, prête pour l'analyse.

# Participants
 - Allan DINY ( M2 SID )

# Réponses aux questions 
Les réponses aux questions se trouvent dans le fichier : [TP1_Reponses.txt](TP1_Reponses.txt). 

# Données 
Les deux fichiers sources sont dans **data/frozen/**.
- *consumption_paca.csv*, consommation et production d'électricité en PACA, toutes les 15 ou 30 minutes depuis novembre 2024.
- *weather_marseille.csv*, température, vitesse du vent et humidité à Marseille, toutes les heures.

# Installation
Python 3.11 ou plus récent est nécessaire.

Récupérer le projet : 
`git clone https://github.com/Allan-Diny/TP-processus-data-DINY.git`<br>
`cd TP1`.

Avec uv <br>
`uv sync`<br>
Avec conda<br>
`conda activate mlops
pip install -e . --group dev`

# Tests
`uv run pytest # Test automatique`

# Colonne de la sortie
## Colonnes de la table de sortie
 
| Colonne | Signification | Unité |
|---|---|---|
| `timestamp` | Début de l'heure, en temps universel (UTC) | date et heure |
| `consumption_mw` | Consommation électrique moyenne en PACA sur l'heure | MW |
| `solar_mw` | Production solaire moyenne sur l'heure | MW |
| `wind_mw` | Production éolienne moyenne sur l'heure | MW |
| `hydro_mw` | Production hydraulique moyenne sur l'heure | MW |
| `thermal_mw` | Production thermique moyenne sur l'heure | MW |
| `temperature_c` | Température de l'air à 2 m à Marseille | °C |
| `wind_kmh` | Vitesse du vent à 10 m à Marseille | km/h |
| `humidity_pct` | Humidité relative de l'air à 2 m à Marseille | % |

Toutes les heures sont en UTC : chaque jour compte 24 heures, sans trou ni doublon aux changements d'heure.