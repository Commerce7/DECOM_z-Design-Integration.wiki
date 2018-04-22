
# Widgets

## Include the Commerce7 Javascript and CSS snippets to every page on your site.

### CSS

Add the following snippet to the `</head>` tag.

    <link href="https://cdn.commerce7.com/beta/commerce7.css" rel="stylesheet">

### Javascript

Add the following snippets above the closing `</body>` tag. Replace the tenantId with the id provided to you.

    <script type="text/javascript" src="https://cdn.commerce7.com/beta/c7manifest.js"></script>
    <script type="text/javascript" src="https://cdn.commerce7.com/beta/c7vendor.js"></script>
    <script type="text/javascript" src="https://cdn.commerce7.com/beta/commerce7.js" id="c7-javascript" data-tenant="tenantId"></script>

## Login/Logout at the top of the page. 

(Will output "Hello Andrew | Logout") for a logged in user.

    <div id="c7-login></div>

## Side cart where you want a cart to show on a page.

    <div id="c7-cart></div>

## Output a list of products on a homepage or other page.

Make sure you inject your collection slug in the data-collection-slug.

    <div id="c7-product-collection" data-collection-slug="slug"></div>

## Create a "buy" button on a product where the product is designed in the CMS.

Make sure you inject your sku in the data-sku.

    <div id="c7-buy-variant" data-sku="sku"></div>