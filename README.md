# Prévision de trafic, heure par heure

Outil en une seule page : saisissez un départ, une arrivée et une date pour obtenir la durée du trajet à chaque heure.

## Utilisation

1. Ouvrir `index.html` dans un navigateur.
2. Créer une clé gratuite sur https://developer.tomtom.com/ et la coller dans « Clé TomTom ».
3. Facultatif : ajouter une clé HERE (https://platform.here.com/) pour une deuxième estimation.

Les clés sont gardées dans le navigateur. Ne pas les écrire dans ce dépôt.

## Sources

| Source | Apport | Clé |
|---|---|---|
| TomTom | Durées prévues, incidents, travaux | oui |
| HERE | Deuxième estimation des durées | facultative |
| Open-Meteo | Météo à l'heure de passage | non |
| Géoplateforme IGN, Photon | Adresses, gares, lieux et fond de carte | non |
| Éducation nationale | Vacances scolaires | non |
| Bison Futé (Noël 2026, année 2027) | Jours chargés, relevé de presse de décembre 2026 | non |

Google Maps et Waze sont proposés en liens.
Leaflet 1.9.4 (licence BSD-2) est inclus dans la page.
