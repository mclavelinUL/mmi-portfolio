# MMI Portfolio

Plugin WordPress pour la gestion du portfolio pédagogique en BUT MMI.

Ce plugin nécessite l'ajout d'ACF Pro dans le dossier `vendor/advanced-custom-fields-pro`.

## Prérequis
1. L'extension ACF pro doit être installée et activée

## Installation

1. Extensions → Ajouter une extension → Téléverser une extension
2. Téléverser le fichier zip
3. Activer l'extension
4. Ajouter un lien personnalisé dans votre menu: http[s]://votreurl.ext/portfolio-pedagogique/realisation-mmi/
5. Aller dans réglages -> permalien et enregistrer les permaliens.

## Utilisation

Le custom post type créé par le plugin est realisation-mmi
Pour créer vos propres templates à destination d'un public large (portfolio pro), basez vous sur cette clé.

Pour utiliser les champs alternatifs (en dessous des champs pédagogiques de chaque réalisation), utilisez ces clés : 

Titre alternatif : titre
Image à la une : image_a_la_une
Description alternative : description
Galerie : galerie

Vous pouvez également créer vos propres groupes de champs en les reliant à realisation-mmi avec le plugin ACF

