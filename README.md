# Cartes pour Project NOMAD — édition française

Cartes hors ligne prédécoupées pour [project-nomad-fr](https://github.com/inkly/project-nomad-fr) :
les 13 régions de France métropolitaine, onze territoires d'outre-mer (Guadeloupe, Martinique, Guyane,
La Réunion, Mayotte, Saint-Pierre-et-Miquelon, Saint-Barthélemy, Saint-Martin, Wallis-et-Futuna,
Polynésie française, Nouvelle-Calédonie) et neuf pays voisins (Belgique, Luxembourg, Suisse,
Autriche, Pays-Bas, Portugal, Irlande, Andorre, Monaco), au détail maximal (zoom 15).

Les fichiers `.pmtiles` sont attachés aux [releases](../../releases) de ce dépôt, une par mois
de carte (`cartes-AAAA-MM`). Ils sont dans un dépôt à part pour que ces releases ne soient pas
prises pour des versions de l'application par sa mise à jour intégrée.

Les cartes sont redécoupées le 3 de chaque mois (tâche « Publier les cartes », qu'on peut aussi lancer à la main).
project-nomad-fr regarde chaque nuit la dernière release : dès qu'elle est complète (`tailles.json` présent, toutes les
cartes attendues dedans), son catalogue est régénéré et la version française republiée, sans intervention.

L'Allemagne, l'Italie, le Royaume-Uni et l'Espagne dépassent la limite de 2 Go par fichier : ils sont découpés en
19 groupes de régions (`grands-pays.txt`), que le catalogue de NOMAD propose ensemble, pays par pays.

Pour ne redécouper qu'une partie, la tâche accepte une liste de zones et la date de la carte source.

Les anciennes releases sont supprimées automatiquement (tâche « Supprimer les anciennes cartes ») : ne restent que la plus récente
et celle que cite encore le catalogue publié de project-nomad-fr.

## Sources et licence

- Tuiles : découpes de la [carte Protomaps](https://docs.protomaps.com/basemaps/downloads), produites avec `pmtiles extract`.
  Données © les contributeurs d'OpenStreetMap, sous licence [ODbL](https://opendatacommons.org/licenses/odbl/).
- Contours des régions : [gregoiredavid/france-geojson](https://github.com/gregoiredavid/france-geojson) (IGN Admin Express, Licence Ouverte).
- Contours des pays et des régions des grands pays : Natural Earth (domaine public).
- Outre-mer : découpe par rectangle englobant, sans contour (les îlots et les côtes restent entiers).
