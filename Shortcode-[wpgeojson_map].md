Ce shortcode permet d'afficher une carte géographique dans une contenu WordPress.

## Attributs

### Attributs officiels, documentés et réglables via Shortcodes Ultimate

- `map_type="leaflet*|openlayers|google-maps"` - définit l'API cartographique à utiliser pour afficher la carte; voir: [leaflet](http://leafletjs.com/), [openlayers](https://openlayers.org/), [google-maps](https://developers.google.com/maps/?hl=fr)
- `post_type="post*|<custom post_type name>"` - si un CPT est spécifié et que le paramètre `load_points` est "yes", une requête sera automatiquement générée pour afficher des points géographiques issus de données associées à ce CPT. Ces données (latitudes, longitudes) devront être dans un champ de méta-données associé au CPT, au [format ACF "Google Map"](https://www.advancedcustomfields.com/resources/google-map/).
- `selection="all*|<post_id>|<relation:clé:valeur>"` - permet de restreindre les points affichés à une certaine sélection (filtrage), basée sur différents critères. Si un entier est indiqué, seul le point dont l'identifiant correspond à ce post_id sera retourné. Le mot clé relation: permet de filtrer sur un champ ACF relationnel. La clé et la valeur de postmeta utilisées pour le filtrage sont séparées par un double-point. Exemple: `selection="relation:auteur:kafka"`. Afin de rendre ce paramètre dynamique, on peut également récupérer la valeur à utiliser dans les paramètres query_var. Exemple: `selection="relation:marques_distribuees:_query_var(marque_rel)"` (où marque_rel doit être une des [query_vars](https://codex.wordpress.org/WordPress_Query_Vars) natives de WordPress, ou une query_var sur mesure, possiblement déclarée avec le filtre `query_vars` et récupérée via une règle d'URL (_rewrite_rules_).) - dans ce cas le 3ème paramètre `<valeur>`doit contenir le slug du contenu relationnel qui doit servir à filtrer.
- `file="<url>"` - pour charger un fichier de données GeoJSON à superposer à la carte
- `height="250*|<nb pixels>"` - hauteur de la carte en pixels
- `marker_icon="none*|<url>"`
- `popup_fields="field1,field2,field3,..."` - liste de champs de données à récupérer et afficher dans la bulle d'info, séparés par des virgules
- `field_names="no*|yes"` - afficher ou pas les noms des champs dans la bulle d'info
- `load_points="yes*|no"` - faut-il essayer de charger dynamiquement (en ajax) une liste de points à afficher sur la carte?
- `map_options="option1:valeur1,option2:valeur2,..."` - préciser des options de mise en forme de la carte. Voir les options disponibles [ici pour Leaflet](http://leafletjs.com/reference.html#map-dragging) et [ici pour Google Maps](https://developers.google.com/maps/documentation/javascript/reference?hl=fr). Plus d'informations et exemples [dans ce ticket](https://github.com/Celyan-SAS/WordPress-GEOjson/issues/3).

* = valeur par défaut si rien n'est indiqué

### Attributs "non officiels"
(ne fonctionnent qu'avec certaines cartes utilisant une API ou l'autre)

- `more_text="<text>"`
- `gray_if_no="<field_name>"` - pour les cartes de zones géographiques (communes,...) indique qu'il faut appliquer la couleur grise si une certaine donnée n'est pas présente (résultat électoral,...)
- `marker_icon_2="<url>"`
- `marker_icon_3="<url>"`
- `marker_icon_4="<url>"`
- `big_cluster_icon="<url>"` - ne fonctionne que pour les cartes Google-maps avec clustering
- `medium_cluster_icon="<url>"` - ne fonctionne que pour les cartes Google-maps avec clustering
- `small_cluster_icon="<url>"` - ne fonctionne que pour les cartes Google-maps avec clustering

