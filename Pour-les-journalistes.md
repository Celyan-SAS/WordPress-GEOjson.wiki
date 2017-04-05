Ce guide résume en quelques points la démarche pour créer une carte à insérer dans un article:

1 - Mettre les noms des colonnes **(sans espace ni accent ni apostrophe ni ponctuation)** à la première ligne d'un tableau Excel contenant les données

2 - Coder les informations avec du texte (ou des chiffres) dans les colonne du tableau, ne pas utiliser de couleurs
  - Option: si on veut indiquer une icône particulière pour les marqueurs (épingles sur la carte), il faut ajouter une colonne dont le titre est **iconUrl**, et pour chaque ligne de données indiquer dans cette colonne l'URL complet de l'image à afficher comme pictogramme du marqueur pour cette adresse. On peut appeler des images contenues dans la médiathèque WordPress par exemple.

3 - Mettre les adresses à géocoder dans une colonne dédiée

4 - Mettre le code postal (ou le code commune INSEE) dans une colonne séparée pour faciliter/fiabiliser le géocodage des adresses

5 - "Enregistrer sous" en CSV (utiliser de préférence un codage utf-8 pour les accents et un séparateur virgule ou point-virgule pour les champs)

6 - Utiliser ce site libre et gratuit pour géocoder les adresses en France : http://adresse.data.gouv.fr/csv/ (très simple à utiliser)

7 - Corriger les adresses / CP si nécessaire, jusqu'à ce que tout se géocode bien (les données retournées par la BAN continennent un score, se méfier de tout score inférieur à 0.7 - vérifier que les adresses renvoyées par le géocodeur correspondent et sont dans la bonne ville)

8 - Utiliser ce site (en anglais) pour convertir les données en GeoJSON : http://www.convertcsv.com/csv-to-geojson.htm, et y envoyer le fichier obtenu à l'étape précédente. Il y a quelques réglages assez triviaux à faire pour obtenir le fichier GeoJson (principalement indiquer les colonnes qui contiennent la longitude et la latitude, et le format du fichier CSV)

9 - Envoyer ce fichier sur le serveur (ou à un endroit où il sera accessible en http)

10 - Il reste à mettre un shortcode dans l'article là où on veut mettre la carte, qui ressemble à ça :

~~~
[su_wpgeojson_map file="https://94.citoyens.com/media/geojson/liste-bureaux-ps-94.geo.json" height="450" popup_fields="Adresse,Lieu,Ville,Bureaux"]
~~~

paramètres:

  - file : URL complet du fichier de l'étape 9 (sur le serveur ou sur le web)
  - height: hauteur de la carte en pixels (450 est une bonne valeur à essayer par défaut)
  - popup_fields: séparé avec des virgules, nom des colonnes définies à l'étape 1, qu'on veut voir apparaître dans les bulles d'information qui s'ouvrent quand on clique sur les marqueurs de la carte