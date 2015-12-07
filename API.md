### Instruction pour mettre à jour la documentation de l'API Entourage :

La documentation de l'API est au format [apiblueprint](https://apiblueprint.org/)

Le fichier de description de l'API se trouve à la racinne du projet : [entourage.apib](https://github.com/ReseauEntourage/entourage-ror/blob/master/entourage.apib)

Lorsqu'une modification est apportée à l'API il faut reporter cette modification dans le fichier [entourage.apib](https://github.com/ReseauEntourage/entourage-ror/blob/master/entourage.apib)

### Instruction pour générer la documentation HTML de l'API Entourage :

Une fois que la documentation est à jour, on peut générer sa représentation au format HTML.
La documentation est générée avec [Aglio](https://github.com/danielgtaylor/aglio)
Pour générer la documentation :

``` aglio -i entourage.apib -o public/developer.html --theme-full-width ```

Un fichier HTML est créé dans ``` public/developer.html ```

Ce fichier est accessible en preprod à l'addresse : https://entourage-back-preprod.herokuapp.com/developer