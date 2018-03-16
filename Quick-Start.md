
# Quick Start
* [Include Commerce7 JS/CSS snippets](https://github.com/Commerce7/Design-Integration/wiki/Javascript-and-CSS-Snippets)

## Include the Commerce7 Javascript and CSS snippets to every html page or layout on your site.

### CSS

Add the following snippet just above the closing `</head>` tag.

    <link href="https://cdn.commerce7.com/beta/commerce7.css" rel="stylesheet">

### Javascript

Add the following snippets just above the closing `</body>` tag. Replace the tenantId with the id provided to you from your client.

    <script type="text/javascript" src="https://cdn.commerce7.com/beta/c7manifest.js"></script>
    <script type="text/javascript" src="https://cdn.commerce7.com/beta/c7vendor.js"></script>
    <script type="text/javascript" src="https://cdn.commerce7.com/beta/commerce7.js" id="c7-javascript" data-tenant="**tenantId**"></script>