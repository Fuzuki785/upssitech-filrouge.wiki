* [Premier lancement du programme](#premier-lancement)
* [Mode Indexation](#indexation)
* [Mode Recherche](#recherche)
* [Mode Configuration](#configuration)

## Premier lancement

Au premier lancement du programme, il vous sera demandé d'entrer les chemins vers les répertoires de documents texte, image et audio que vous souhaitez indexer.  
Après avoir entré ces chemins, le programme va automatiquement indexer les fichiers de ces répertoires.  
Vous aurez ensuite accès au menu principal. Il est recommandé de quitter le programme à ce point pour que le fichier de configuration soit sauvegardé. Relancez le programme pour être directement ammené sur le menu principal.

## Indexation

Depuis le menu pricipal du programme, entrez `3` pour accéder au menu d'indexation.  
Depuis ce menu vous pouvez réindexer les fichiers des répertoires configurés. Cela est utile par exemple si vous avez ajouté un fichier dans un des répertoires et que vous voulez qu'il puisse être obtenu en résultat de recherche.

## Recherche

Depuis le menu pricipal du programme, entrez `1` pour accéder au menu de recherche.  
Depuis ce menu vous pouvez lancer l'une des 6 opérations de recherche proposées:

* Recherche texte
  * Recherche par mots clés: donnez une liste de mots clés séparés par des espaces pour obtenir de fichiers contenant ces mots clés.
  * Recherche par fichier: donnez le chemin du fichier à comparer pour obtenir les fichiers les plus semblables (mots clés similaires).
* Recherche image
  * Recherche par code couleur hexadécimal: donnez un code couleur hexadécimal (exemple:`FFFA02`) pour obtenir les images contenant le plus de couleurs proches de celle-ci.
  * Recherche par couleur nommée: selectionnez une des couleurs proposée pour obtenir les images contenant le plus de couleurs proches de celle-ci.
  * Recherche par fichier: donnez le chemin du fichier à comparer pour obtenir les images les plus proches (couleurs similaires).
* Recherche audio
  * Recherche par fichier: donnez le chemin du fichier "jingle" à comparer pour obtenir les temps d'apparition dans les fichiers audio indexés (score descendant entre paranthèses: plus le score est bas, plus la probabilité que le fichier "jingle" apparaisse à ce temps est élevée.

## Configuration


Depuis le menu pricipal du programme, entrez `Z` pour accéder au menu de configuration.  
Depuis ce menu vous pouvez changer les paramètres par défaut d'indexation et de recherche.  
Notez qu'il n'est pas recommandé de modifier ces paramètres car ils peuvent altérer le comportement du programme et rendre les résultats de recherche incohérents.
