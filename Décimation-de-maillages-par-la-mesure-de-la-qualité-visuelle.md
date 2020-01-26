# Introduciton :
## Décimation : 
Dans le milieu de l'informatique, la "résolution" d'un maillage, ou autrement dit son nombre de sommets, faces et aretes peut être diminué a l'aide d'une décimation. Décimer un maillage est devenue une opération importante dans le milieu de l'informatique, que cela soit dans les jeux videos, les simulations ou même dans l'animation, un maillage eloigné n'a pas besoin d'être aussi bien défini qu'un maillage eloigné de la caméra. Dans d'autres cas comme pour la CAO un objet même apres décimation ce doit de respécter différentes caractéristiques de l'objet original, tel que sa topologie ou sa forme générale.

## Qualité visuelle :
L'utilité de la qualité visuelle comme critère principale pour une décimation est de pouvoir décimer un maillage tout en gardant au maximum ses zones de forte saillance, autrement dit les zones qui attirent le plus l'oeil. Cependant la qualité visuelle d'un maillage n'est pas quelque chose de simple à évaluer, ce n'est pas une propriété géométrique a proprement parlé, cest pourquoi, dans ce travail, nous utiliserons les travaux de ABOUELAZIZ I. qui se base sur des reseaux de neurones pour calculer un score de qualité visuelle du maillage considéré sans pour autant se baser sur un maillage original.

## Objectifs : 
Dans ce projet il sera important dans un premier temps d'arriver a déterminer quels sont les caractères d'une décimation qui font baisser/augmenter la qualité visuelle d'un maillage. 
Une fois ces caractères déterminés il faudra trouvé une methode de décimation évitant au maximum les caractères faisant baisser la qualité visuelle est a l'opposer utiliser un maximum ceux qui la font augmenter.