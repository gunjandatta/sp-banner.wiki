### [[Previous Step|Step 1]]

# Configure Project

## [Update the SPFx Configuration](https://gunjandatta.github.io/extras/bs/spfx)

### config/config.json

Update the project configuration to reference the ```sp-banner.js``` from the [previous example](https://github.com/gunjandatta/sp-banner-2013/wiki) solution library as an external resource. This will ensure we do not duplicate the code.

```
  "externals": {
    "sp-banner-2013": {
      "globalName": "SPBanner",
      "path": "https://dattabase.sharepoint.com/clientsideassets/sp-banner/sp-banner.js"
    }
  },
```
_Although the path should be the CDN url, it may take time for the file to be available. For this example, we will use the actual path to ensure it's loaded. The url should be ```https://publiccdn.sharepoint.com/dattabase.sharepoint.com/clientsideassets/sp-banner/sp-banner.js```._

### config/package-solution.json

Update the ```includeClientSideAssets``` configuration value to ```false```.

### config/serve.json

Create a test page, for testing the solution without deploying it.

```
"serveConfigurations": {
  "default": {
    "pageUrl": "https://dattabase.sharepoint.com/sites/demo/SitePages/Custom-IE-Banner.aspx",
    "customActions": {
      "5c0207e3-2909-49e1-a63c-7ed352750fbb": {
        "location": "ClientSideExtension.ApplicationCustomizer"
      }
    }
  },
  "navBar": {
    "pageUrl": "https://dattabase.sharepoint.com/sites/demo/SitePages/Custom-IE-Banner.aspx",
    "customActions": {
      "5c0207e3-2909-49e1-a63c-7ed352750fbb": {
        "location": "ClientSideExtension.ApplicationCustomizer"
      }
    }
  }
}
```

### config/write-manifest.json

Update the ```cdnBasePath``` to the O365 CDN url ```https://dattabase.sharepoint.com/clientsideassets/sp-banner```.

_Although the path should be the CDN url, it may take time for the file to be available. For this example, we will use the actual path to ensure it's loaded. The url should be ```https://publiccdn.sharepoint.com/dattabase.sharepoint.com/clientsideassets/sp-banner/sp-banner.js```._

### [[Next Step|Step 3]]