SUSHI (aka "SUSHI Unshortens Short Hand Inputs) est un interpréteur/compilateur de ligne de commande d'implémentation de référence pour FHIR Shorthand (FSH).

Le projet SUSHI est publié sur GitHub à l’adresse suivante : <https://github.com/FHIR/sushi>

Prenons l’exemple de la version 2.0.0-beta.1 de SUSHI. 

L’installation se fait en ligne de commande par l’exécution de la ligne suivante : npm install -g <fsh-sushi@2.0.0-beta.1>

Les nouveautés apportées par SUSHI sont :

- Les modèles logiques et ressources (Logical Models & Resources)
- Les chemins d'indentation (Indent paths)
- Hiérarchie des concepts et règles du caret (Concept Hierarchy & Caret Rules)
- Sortie FSH prétraitée (Preprocessed FSH Output)
- D'autres changements comme :
  * L'espace avant \* est maintenant significatif 
  * Syntaxe obsolète non prise en charge
  * Format de projet hérité non pris en charge

## Sortie FSH prétraitée (Preprocessed FSH Output)

Dans cette section il faut lancer la commande : sushi -p myproject pour avoir la sortie FSH (preprocessed).

Ci-après un exemple qui montre les différences entre le fichier en entrée et celui en sortie :

![](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/Image2.png)

Pour plus d’informations sur SUSHI, le document relatif est publié sur GitHub à l’adresse suivante :

https://github.com/nizarbs2508/SUSHI-FHIR .

Ce document s'appel «FHIR_WITH_SUSHI.docx»


[![precedent.png](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/left.png)](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki/Ressources-et-outils-FSH)
[![suivant.png](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/blob/main/images/right.png)](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki/GoFSH)
