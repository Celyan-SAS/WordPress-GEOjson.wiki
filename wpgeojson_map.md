Ce shortcode permet d'afficher une carte géographique dans une contenu WordPress.

## Attributs

- `map_type="leaflet*|openlayers|google-maps"` - définit l'API cartographique à utiliser pour afficher la carte; voir: [leaflet](http://leafletjs.com/), [openlayers](https://openlayers.org/), [google-maps](https://developers.google.com/maps/?hl=fr)
- `post_type="post*|<custom post_type name>"` - si un CPT est spécifié et que le paramètre `load_points` est "yes", une requête sera automatiquement générée pour afficher des points géographiques issus de données associées à ce CPT
- `selection="all*|<possibilités complexes à documenter plus tard>"` - permet de restreindre les points affichés à une certaine sélection (filtrage)
- `file="<url>"` - pour charger un fichier de données GeoJSON à superposer à la carte
- `height="250*|<nb pixels>"` - hauteur de la carte en pixels
- `marker_icon="none*|<url>"`
- `popup_fields="field1,field2,field3,..."` - liste de champs de données à récupérer et afficher dans la bulle d'info, séparés par des virgules
- `field_names="no*|yes"` - afficher ou pas les noms des champs dans la bulle d'info
- `load_points="yes*|no"` - faut-il essayer de charger dynamiquement (en ajax) une liste de points à afficher sur la carte?

* = valeur par défaut si rien n'est indiqué