GitHub est une plateforme d’hébergement de code pour la gestion de versions et la collaboration. Cette plateforme vous permet de travailler avec d’autres personnes sur des projets depuis n’importe où.

Dans cette section nous allons présenter les bases de GitHub comme les dépôts, les branches, les commits et les demandes de tirage (pull requests). 

Dans ce guide de démarrage rapide, nous allons : 

- Créer et utiliser un dépôt 
- Démarrer et gérer une nouvelle branche 
- Apporter des modifications à un fichier et les pousser vers GitHub sous forme de commits
- Ouvrir et fusionner une demande de tirage (pull request)
  
## Création d’un dépôt
Un dépôt s’utilise généralement pour organiser un seul projet. Les dépôts peuvent contenir des dossiers et des fichiers, des images, des vidéos, des feuilles de calcul et des jeux de données, tout ce dont le projet a besoin. 
  
Souvent, les dépôts incluent un fichier README, à savoir un fichier qui contient des informations sur le projet. Les fichiers README sont écrits en langage Markdown en texte brut. 
  
Nous pouvons utiliser cet aide-mémoire pour bien démarrer avec la syntaxe Markdown. 
  
GitHub permet d’ajouter un fichier README en même temps que nous créons notre dépôt. 

1. Naviguer vers l’url [www.github.com](http://www.github.com) et s’identifier
1. En haut à droite d’une page, utiliser le menu déroulant  et sélectionner Nouveau dépôt.
1. Dans la zone Nom du dépôt, entrer le nom du répositorie.
1. Dans la zone Description, écrivons une brève description.
1. Sélectionner Ajouter un fichier README.
1. Indiquer si notre dépôt sera public ou privé.
1. Cliquer sur Créer le dépôt.
  
## Création d’une branche
La création de branches permet d’avoir différentes versions d’un dépôt en même temps. Par défaut, un dépôt a une seule branche nommée « main » considérée comme la branche définitive. Nous pouvons créer des branches supplémentaires séparées de « main » dans notre dépôt.   
  
Nous pouvons utiliser des branches pour avoir différentes versions d’un projet en même temps. Cela s’avère utile quand nous voulons ajouter de nouvelles fonctionnalités à un projet sans modifier la source principale du code.   
  
Le travail effectué sur les différentes branches n’apparaît pas sur la branche « main » tant que nous ne l’avons pas fusionné, ce que nous allons aborder plus tard dans ce guide. Nous pouvons utiliser des branches pour expérimenter et apporter des modifications avant de les commiter dans « main ».   
  
Quand nous créons une branche en dehors de la branche « main », nous effectuons une copie, ou un instantané, de cette branche « main » telle qu’elle est à ce moment-là. Si une autre personne apporte des modifications à la branche « main » alors que nous sommes en train de travailler sur notre branche, nous pouvons tirer (pull) ces mises à jour.  
  
### Créer une branche
1. Cliquer sur l’onglet Code de notre dépôt.
1. Cliquer sur la liste déroulante située en haut de la liste des fichiers qui indique « main ».
1. Taper un nom de branche dans la zone de texte.
1. Cliquer sur Créer une branche : à partir de « main ».

Maintenant, nous avons deux branches, « main » et une deuxième. Pour le moment, elles sont strictement identiques. Par la suite, nous allons ajouter des modifications à la nouvelle branche.
  
## Apporter et commiter des modifications
Quand nous avons créé une branche à l’étape précédente, GitHub nous a amené à la page de codes de notre nouvelle branche «xxx», qui est une copie de « main ».

Nous pouvons apporter et enregistrer des modifications dans les fichiers de notre dépôt. Sur GitHub, les modifications enregistrées sont appelées commits. Chaque commit est associé à un message de commit qui décrit pourquoi une modification particulière a été apportée. Les messages de commit capturent l’historique de nos modifications afin que d’autres contributeurs puissent comprendre ce que nous avons fait et pourquoi.
  
1. Sous la branche «xxx »  que nous avons créée, cliquer sur le fichier README.md.
1. Cliquer sur  le crayon pour modifier le fichier.
1. Dans l’éditeur, présentons-nous en quelques mots. Essayer d’utiliser différents éléments Markdown.
1. Dans la zone Commiter les modifications, écrire un message de commit qui décrit les modifications.
1. Cliquer sur Commiter les changements.
  
Ces modifications sont uniquement apportées au fichier README de notre branche « xxx ». Le contenu de cette branche est donc maintenant différent de celui de « main ».
  
## Ouverture d’une demande de tirage (pull request)
Maintenant que nous avons des modifications dans une branche distincte de « main », nous pouvons ouvrir une demande de tirage (pull request).

1. Cliquer sur l’onglet Demandes de tirage de le dépôt.
1. Cliquer sur Nouvelle demande de tirage.
1. Dans la zone Exemples de comparaisons, sélectionner la branche que nous avons créée pour la comparer au « main » (l’originale).
1. Examiner les modifications dans les différences figurant dans la page Comparer pour vérifier qu’elles correspondent bien à ce que nous voulons soumettre
1. Cliquer sur Create pull request (Créer une demande de tirage).
1. Donner un titre à notre demande de tirage et décrire brièvement les modifications. Nous pouvons inclure des emojis et faire glisser des images et des gifs.
1. Cliquer éventuellement, à droite du titre et de la description, sur située en regard de Réviseurs, Destinataires, Étiquettes, Projets ou Jalons pour ajouter l’une de ces options à la demande de tirage. Nous n’avons pas besoin d’en ajouter à ce stade, mais ces options nous offrent différentes façons de collaborer en utilisant des demandes de tirage.
1. Cliquer sur Create pull request (Créer une demande de tirage).

Les collaborateurs peuvent maintenant passer en revue vos modifications et faire des suggestions.
  
## Fusion de votre demande de tirage
Dans cette dernière étape, nous allons fusionner notre branche dans la branche main. Une fois que nous avons fusionné notre demande de tirage, les modifications apportées à notre branche sont incorporées dans « main ».

Parfois, une demande de tirage peut introduire dans le code des modifications qui entrent en conflit avec le code existant sur main. En cas de conflits, GitHub nous envoie une alerte sur le code en conflit et empêchent toute fusion tant que les conflits ne sont pas résolus. Nous pouvons effectuer un commit qui résout les conflits ou utiliser des commentaires dans la demande de tirage pour discuter des conflits avec les membres de notre équipe.
  
Dans cette procédure pas à pas, nous ne devons pas avoir de conflits. Nous sommes donc prêt à fusionner notre branche dans la branche main.
  
1. Cliquer sur Fusionner la demande de tirage pour fusionner les modifications dans main.
1. Cliquer sur Confirmer la fusion. Nous allons recevoir un message indiquant que la demande a été correctement fusionnée et fermée.
1. Cliquer sur Supprimer la branche. Maintenant que notre demande de tirage est fusionnée et que nos modifications sont dans main, nous pouvons supprimer en toute sécurité la branche. Si nous voulons apporter d’autres modifications à notre projet, nous pouvons toujours créer une branche et répéter ce processus.
  
[![precedent.png](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/left.png)](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki/FSH-School)
[![suivant.png](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/right.png)](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki/Conclusion)

