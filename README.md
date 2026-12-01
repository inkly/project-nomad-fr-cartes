# Cartes pour Project NOMAD — édition française

Cartes hors ligne prédécoupées pour [project-nomad-fr](https://github.com/inkly/project-nomad-fr) :
les 13 régions de France métropolitaine, onze territoires d'outre-mer (Guadeloupe, Martinique, Guyane,
La Réunion, Mayotte, Saint-Pierre-et-Miquelon, Saint-Barthélemy, Saint-Martin, Wallis-et-Futuna,
Polynésie française, Nouvelle-Calédonie) et neuf pays voisins (Belgique, Luxembourg, Suisse,
Autriche, Pays-Bas, Portugal, Irlande, Andorre, Monaco), au détail maximal (zoom 15).

Les fichiers `.pmtiles` sont attachés aux [releases](../../releases) de ce dépôt, une par mois
de carte (`cartes-AAAA-MM`). Ils sont dans un dépôt à part pour que ces releases ne soient pas
prises pour des versions de l'application par sa mise à jour intégrée.

Pour rafraîchir les cartes : onglet Actions → « Publier les cartes » → Run workflow, puis mettre
à jour `overlay/collections/maps.json` dans project-nomad-fr avec la nouvelle date et les tailles
de `tailles.json`.

L'Allemagne, l'Italie, le Royaume-Uni et l'Espagne dépassent la limite de 2 Go par fichier :
ils se téléchargent depuis le Gestionnaire de cartes de NOMAD (« Télécharger par pays ou région »).

## Sources et licence

- Tuiles : découpes de la [carte Protomaps](https://docs.protomaps.com/basemaps/downloads), produites avec `pmtiles extract`.
  Données © les contributeurs d'OpenStreetMap, sous licence [ODbL](https://opendatacommons.org/licenses/odbl/).
- Contours des régions : [gregoiredavid/france-geojson](https://github.com/gregoiredavid/france-geojson) (IGN Admin Express, Licence Ouverte).
- Contours des pays : Natural Earth (domaine public).
- Outre-mer : découpe par rectangle englobant, sans contour (les îlots et les côtes restent entiers).
