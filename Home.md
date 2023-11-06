# Cahier des Charges du Projet Calendrier Lunaire

### Consignes : 

__Objectif :__ Identifier automatiquement le jour du calendrier lunaire sur base d'une photo de la lune. 

__MVP :__ Identifier le jour lunaire sur base d'une photo avec paysage et la lune non masquée par un objet (arbre ou nuage). 

__Bonus :__ Robustesse aux éléments parasites (lampadaire, arbre) ou aux nuages.

## Descrition

Le but de ce projet est de développer une application capable d'identifier automatiquement le jour du calendrier lunaire en se basant sur une photo de la lune. L'application doit être capable de reconnaître la phase lunaire en analysant la forme et l'apparence de la lune dans la photo afin de nous donner un jour précis du calendrier lunaire.

## Limites

Pour que notre projet soit efficace, on doit lui fournir une photo avec la lune dessus, sans quoi, l'application ne pourra pas nous fournir un résultat concret.
L'application ne pourra pas être 100% précice en raison de divers facteurs incontrolables, comme la qualité de l'image ou l'angle de prise mais également la méteo.

## Solutions existantes

Nous n'avons pas trouver de solutions existantes sur notre projet. Les programmes s'en rapprochant le plus permettent de trouver à partir d'un jour donné la phase lunaire.   

## Solutions pensées   

- Depuis une interface, l'utilisateur importe une image avec la lune.
- Localiser la lune sur l'image. 
- Comparer la forme de la lune avec les formes du calendrier lunaire. 
- Emmetre un résulat concluant comprenant la phase et son avancement. 
- Donner le résultat à l'utilisateur.

## Contraintes utilisateurs

L'utilisateur doit fournir une photo à endroit spéficique (à définir) avec au minimum la lune sur la photo. La photo ne doit pas être dans un format spécifique et en terme de point elle ne doit pas être trop lourde.

## Exigences Fonctionnelles

Identifier la phase lunaire de la lune sur l'image.

## Exigences Techniques

- Utilisation d'un modèle d'apprentissage automatique pour l'analyse d'image.
- Prise en charge des formats d'image courants.
- Intégration de bases de données astronomiques pour la correspondance des phases lunaires.

## Ressources

Nous devons nous former sur plusieurs points : 
- La computer vision. 
- Le machine learning. 

Nous avons également besoin d'un jeu de photos de lune avec la phase et le jour du calendrier correspondant et des photos random de lune afin d'entrainer notre model de machine learing.

## Références

Aucune référence spécifique pour le moment.
Fournissez des références à d'autres documents pertinents, tels que des contrats, des spécifications techniques, etc.


