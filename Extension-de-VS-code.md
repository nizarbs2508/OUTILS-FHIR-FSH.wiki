Visual Studio Code est un éditeur de code extensible développé par Microsoft pour Windows, Linux et macOS. Les fonctionnalités incluent la prise en charge du débogage, la mise en évidence de la syntaxe, la complétion intelligente du code, les snippets, la refactorisation du code et Git intégré.

IL faut tout d’abord commencer par installer Visual Studio Code Editor.

Pour installer l’extension « vscode-language-fsh » il faut aller sur la page <https://marketplace.visualstudio.com/items?itemName=MITRE-Health.vscode-language-fsh> 

et cliquer sur « Install ».

Il s’agit d’une extension de prise en charge linguistique pour le langage FHIR Shorthand (FSH).

Une fois activées, les fonctionnalités de cette extension devraient être automatiquement implémentées.
## Caractéristiques linguistiques
Les fichiers FSH ont automatiquement la syntaxe appliquée. Cela permet une lecture et une écriture plus faciles de la sténographie FHIR.
## Extraits (Snippets)
Les extraits FSH facilitent la création de nouveaux éléments FSH ! Les extraits ajoutent automatiquement des mots clés et des espaces réservés pertinents afin que vous puissiez facilement saisir toutes les métadonnées recommandées pour une définition FSH. Les extraits créeront même automatiquement l’**Id** et** le **Title** pour nous en fonction du nom.

Pour utiliser des extraits, nous saisissons l'une des phrases de déclenchement, appuyons sur la touche <TAB> ou <ENTRÉE>, saisissons la première valeur de champ et appuyons sur la touche <TAB> pour passer à l'espace réservé suivant. Tous les extraits FSH s'arrêtent toujours à la première règle de la définition.

||
| :- |

|**Trigger**|**FSH Item**|**Keywords**|
| :-: | :-: | :-: |
|pro|Profile|Profile, Parent, Id (auto), Title (auto), Description|
|ext|Extension|Extension, Id (auto), Title (auto), Description|
|log|Logical|Logical, Parent, Id (auto), Title (auto), Description|
|res|Resource|Resource, Parent (choice), Id (auto), Title (auto), Description|
|vs|ValueSet|ValueSet, Id (auto), Title (auto), Description|
|cs|CodeSystem|CodeSystem, Id (auto), Title (auto), Description|
|inst|Instance|Instance, InstanceOf, Usage (choice), Title (auto), Description|
|inv|Invariant|Invariant, Description, Expression, Severity (choice), XPath|
|map|Mapping|Mapping, Source, Target, Id, Title (auto), Description|
|rs|RuleSet|RuleSet|

||
| :- |

De plus, un extrait est fourni pour aider lors de l'écriture des règles de découpage. Lorsque le début de la phrase **^slicing** est détecté, un bloc de règles peut être inséré pour les chemins couramment définis lors de la définition du découpage sur un élément.
### Autocomplétions améliorée
Les définitions d'entités FSH ont leurs noms fournis en tant que résultats de saisie semi-automatique dans des scénarios contextuellement appropriés.

- Après le mot clé - **Parent**, les résultats incluront les noms **Profile**, **Extension**, **Logical** et **Resource** selon le type d'entité en cours de définition. 
- Après le mot clé - **InstanceOf**, les résultats incluront les noms **Profile**, **Extension** et **Resource**.
- Lors de l'écriture d'une règle **obeys**, les résultats incluront des noms **Invariant**.

Lors de l'écriture des règles qui s'appliquent à un élément, des chemins d'accès aux éléments seront suggérés. Il existe certaines limitations connues à cette fonctionnalité :

- Les éléments d'achèvement ne sont fournis que pour les règles sur un **Profile**, **Extension**, **Logical**, **Resource** ou **Instance**.
- Les noms de tranche ne sont pas inclus dans les éléments d'achèvement.
- Les éléments de complétion ne sont pas fournis pour les règles en retrait.
- Si un type est supprimé d'un élément de choix avec une **only** règle, les éléments d'achèvement seront toujours proposés pour les types supprimés.
- Les éléments ajoutés à une règle FSH **Logical** ou **Resource** par une règle FSH ne seront pas disponibles en tant qu'éléments de complétion pour d'autres règles.
- Seul le chemin de l'élément principal aura des éléments d'achèvement fournis. Une règle de caret n'aura pas d'éléments d'achèvement fournis pour le chemin du caret.
##
## Aller à la définition
Les définitions d'entités FSH dans l’espace de travail peuvent être trouvées partout où leur nom est utilisé. Pour accéder à la définition de l'entité, faites un clic droit sur le nom de l'entité et sélectionner "Aller à la définition" dans le menu contextuel. Ou, nous pouvons appuyer sur <F12> lorsque le curseur de texte se trouve sur le nom de l'entité.
## Ouvrir la documentation FHIR
Les pages de documentation peuvent être ouvertes directement à partir des fichiers FSH. Cliquer avec le bouton droit sur le nom d'une ressource FHIR ou d'un mot-clé FSH, puis sélectionner "Ouvrir la documentation FHIR" dans le menu contextuel.
## Tâches
L'extension fournit une tâche personnalisée pour exécuter SUSHI sur l'espace de travail actuel. La tâche exécutera SUSHI sur l'espace de travail, consignera les messages dans l'onglet Terminal intégré de VS Code, signalera les erreurs ou les avertissements dans l'onglet Problèmes de VS Code et mettra en évidence les erreurs et les avertissements en ligne dans le fichier FSH. La sélection d'une erreur ou d'un avertissement dans l'onglet Problèmes ouvrira le fichier dans lequel se trouve l'erreur.

Il faut notez qu'après la résolution des erreurs ou des avertissements dans le FSH, SUSHI doit être exécuté à travers la tâche pour les résoudre dans l'onglet Problèmes et en ligne dans le fichier FSH.

Pour exécuter la tâche Build SUSHI, il faut utiliser la fonction Exécuter la tâche de VS Code. La fonction "Exécuter la tâche" est accessible dans le menu "Terminal" en cliquant sur "Exécuter la tâche". Lorsque le menu s'ouvre dans VS Code, sélectionner 'fsh' puis sélectionner 'sushi'. La tâche peut également être exécutée à l'aide du raccourci clavier pour exécuter les tâches de construction, qui est ⇧⌘B sur Mac et Ctrl+Maj+B sur Windows.

Il faut noter que SUSHI doit être installé localement pour que la tâche s'exécute correctement. 
### Compilation et exécution
Exécuter npm install dans ce dossier. Cela installe tous les modules npm nécessaires dans le dossier client et serveur ouvrez VS Code sur ce dossier. 

Basculer vers la viewlet de débogage. 

Sélectionner Extension dans le menu déroulant.
## Tâches NPM
Les tâches NPM suivantes peuvent être utiles pour le développement :

|**Tâche**|**Description**|
| :-: | :-: |
|**Construire**|compile src/\*\*/\*.tsles fichiers en out/\*\*/\*.jsfichiers à l'aide du compilateur TypeScript (tsc)|
|**construire:regarder**|similaire à *build* mais construit automatiquement lorsque des modifications sont détectées dans les fichiers src|
|**Peluche**|vérifie tous les fichiers src pour s'assurer qu'ils respectent les styles et les règles du code du projet|
|**peluche:réparer**|corrige les erreurs de charpie lorsque des correctifs automatiques sont disponibles pour eux|
|**plus jolie**|vérifie tous les fichiers src pour s'assurer qu'ils respectent les conventions de formatage du projet|
|**plus joli :réparer**|corrige de plus belles erreurs en réécrivant les fichiers en utilisant les conventions de formatage du projet|
|**Test**|exécute la suite de tests|
|**Chèque**|exécute toutes les vérifications effectuées dans le cadre de ci (peluche, plus joli, test)|

Pour exécuter l'une de ces tâches, utilisez npm run. Par exemple:

|$ npm run build:watch|
| :- |

### Remarque sur les tests
La tâche **test** produira souvent (mais pas toujours) une erreur si elle est exécutée alors que VS Code est ouvert. Si nous avons cette erreur, fermer VS Code et exécuter la tâche à partir de la ligne de commande.
## Mise à jour de la grammaire
Le **src/lang/** répertoire contient le lexer et parseur FSH. Lorsque la grammaire FSH change, les fichiers de ce répertoire devront être mis à jour. Ces fichiers sont générés dans le projet SUSHI en exécutant ANTLR sur les fichiers grammaire de définition. Les fichiers sont ensuite copiés du projet SUSHI vers ce projet. Les fichiers à copier sont :

- FSH.tokens
- FSHLexer.tokens
- FSHLexer.js
- FSHListener.js
- FSHParser.js
- FSHVisitor.js


[![precedent.png](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/left.png)](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki/GoFSH)
[![suivant.png](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/right.png)](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki/FSH-en-ligne-(FSH-Online))
