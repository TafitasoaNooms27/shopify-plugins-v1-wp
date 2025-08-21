wp-shopify (WPS) est un plugin [Vuepress](https://github.com/funkhaus/vuepress) qui intègre l'[API Shopify Storefront](https://help.shopify.com/api/custom-storefronts/storefront-api) à Vuepress pour une création de boutique rapide et puissante.

Vous aurez besoin de celui-ci ainsi que du [plugin Vue](https://github.com/funkhaus/wp-shopify-js) pour utiliser WP-Shopify.

# Table des matières

- [Table des matières](#table-des-matières)
- [Installation](#installation)
  - [Répartition des responsabilités](#répartition-des-responsabilités)
  - [Synchronisation](#synchronisation)
  - [Collections](#collections)
- [Front-End](#front-end)
- [Avancé](#avancé)
  - [Slug de structure de permalien](#slug-de-structure-de-permalien)
  - [Fonctions utilitaires](#fonctions-utilitaires)
    - [Général](#général)
    - [Single `wps-product`](#single-wps-product)

# Installation

1.  Configurer Shopify :

    1.  Configurez une boutique Shopify et créez une nouvelle application privée.

        1.  Allez dans votre panneau d'administration Shopify (`votre-boutique.myshopify.com/admin`).
        1.  Cliquez sur "Gérer les applications privées" en bas de l'écran. Vous arriverez sur `votre-boutique.myshopify.com/admin/apps/private`.
        1.  Cliquez sur "Créer une nouvelle application privée".
        1.  Gardez les permissions API par défaut et assurez-vous que `Autoriser cette application à accéder aux données de votre boutique via l'API Storefront` en bas de l'écran est coché.
        1.  Cliquez sur Enregistrer pour continuer.

    1.  Notez le jeton d'accès Storefront (Storefront Token) en bas de la page suivante :

    ![Capture d'écran montrant une référence visuelle pour le jeton d'accès storefront](docs/storefront-access-token.png)

    Cette page est accessible à tout moment depuis `votre-boutique.myshopify.com/admin/apps/private`.

1.  Configurer Vuepress :
    1.  [Installez Vuepress](https://github.com/funkhaus/vuepress/wiki).
    1.  Téléchargez ce dépôt et placez-le dans votre dossier de plugins. Activez-le via vos paramètres de plugin, puis naviguez vers `Paramètres > WP-Shopify`.
    1.  Entrez votre domaine Shopify (c'est-à-dire `votre-boutique.myshopify.com`) et le jeton Storefront obtenu précédemment dans les paramètres de WPS.
    1.  Enregistrez vos modifications, puis cliquez sur Actualiser les produits. Vos produits et collections seront automatiquement peuplés depuis votre boutique Shopify.

## Répartition des responsabilités

WP-Shopify suppose que vous répartirez les responsabilités de votre boutique.

-   Shopify sera la source de vérité pour :
    -   Les noms de produits
    -   Les variantes
    -   Les prix
    -   La disponibilité
    -   Les collections
    -   Les vendeurs
-   WordPress sera la source de vérité pour :
    -   Les descriptions de produits
    -   Les images
    -   Les autres métadonnées

## Synchronisation

**TL;DR** Allez dans "Paramètres -> WP-Shopify" et cliquez sur "Actualiser les produits" chaque fois que vous voulez synchroniser les produits de votre boutique.

**Plus de détails :**

Votre site Wordpress sera maintenant synchronisé avec vos Produits et Collections Shopify. Les produits sont stockés comme un type de publication personnalisé appelé `wps-product`.

Le champ de métadonnée d'ID de produit (stocké sous la clé `_wshop_product_id` sur un `wps-product`) connecte un produit à ses données sur Shopify.

Les seuls moments où vous devez actualiser manuellement votre boutique (Paramètres > WP-Shopify > Actualiser les produits) sont lorsque :

-   Vous voulez ajouter ou supprimer des Produits de votre site Wordpress après les avoir configurés sur Shopify, ou
-   Vous voulez mettre à jour les informations de vos Collections.

En gros, c'est une bonne pratique d'actualiser manuellement votre boutique après avoir effectué des changements significatifs sur Shopify.

## Collections

Les collections sont une taxonomie personnalisée pour les produits, gérée automatiquement lors de la synchronisation des produits.

WPS importe les Collections comme une taxonomie personnalisée appelée `wps_collection`. Chaque Collection dans Shopify devient un terme dans la taxonomie `wps_collection`.

# Front-End

Une fois que vous avez installé ce plugin et synchronisé vos données Shopify vers votre site WordPress, rendez-vous sur le [plugin Vue front-end](https://github.com/funkhaus/wp-shopify-js) pour afficher les données à l'utilisateur final.

# Avancé

## Slug de structure de permalien

Vous verrez cette option sous **Paramètres > WP-Shopify**. Changer sa valeur réécrira le répertoire parent de la boutique :
// Slug de structure de permalien défini sur 'store'
votre-site.com/store/product-1

// Slug de structure de permalien défini sur 'xyz'
votre-site.com/xyz/product-1

text

## Fonctions utilitaires

### Général

WPS inclut quelques fonctions utilitaires :

-   `get_wshop_collections_slug()` - Obtenir le slug de la page d'archive des Collections
-   `get_wshop_shop_slug()` - Obtenir le slug de la page d'archive des wps-product
-   `get_wshop_domain()` - Obtenir le domaine Shopify
-   `get_wshop_api_key()` - Obtenir la clé API Shopify

### Single `wps-product`

WPS inclut des fonctions PHP utilitaires pour vérifier, récupérer et afficher les IDs de produits. Notez que `$post` est optionnel dans toutes ces fonctions et utilise le post actuel par défaut.

-   `has_product( $post )` retourne `true` si la page a un ID de produit défini, `false` sinon.
-   `get_the_product_id( $post )` retourne l'ID de produit d'une page donnée, tel que défini dans les métadonnées 'Product ID'. S'il n'y a pas d'ID de produit attaché à une page, retourne une chaîne vide.
-   `the_product_id( $post )` affiche la valeur de retour de `get_the_product_id()`.

---

**wp-shopify**

http://funkhaus.us

Version : 3.0

Nécessite au moins WP 3.8