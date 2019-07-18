### [[Previous Step|Step 3]]

# Demo

## Test Solution

Create the ```Custom-IE-Banner``` modern page, prior to running ```gulp serve```. This command will open the test page and display the solution without deploying it to the app catalog. Once the browser opens, copy the url to IE if it's not set as the default browser. Ensure to click the dialog to load the debug scripts. Reference the [SharePoint Documentation](https://docs.microsoft.com/en-us/sharepoint/dev/spfx/extensions/get-started/using-page-placeholder-with-extensions) for additional information on this.

After the page loads in IE, you will see the banner at the top of the page.

[[https://github.com/gunjandatta/sp-banner/blob/master/images/test.png|alt=test page]]

## Deploy Solution

### Package Solution

Run the following commands to build, bundle and create the app catalog package.

```
gulp build --ship
gulp bundle --ship
gulp package-solution --ship
```

### Copy Assets

Copy the solution assets to the CDN ```https://[tenant].sharepoint.com/clientsideassets/sp-banner```.

[[https://github.com/gunjandatta/sp-banner/blob/master/images/spfxAssets.png|alt=spfx assets]]

[[https://github.com/gunjandatta/sp-banner/blob/master/images/cdnLibrary.png|alt=cdn library]]

### Upload Solution to App Catalog

Access the tenant's app catalog and upload the package located in the ```sharepoint\solution``` folder.

[[https://github.com/gunjandatta/sp-banner/blob/master/images/installSolution.png|alt=install solution]]

### Deploy the Solution

Select the option to deploy the solution, if the pop-up doesn't automatically display after uploading the solution to the app catalog.

[[https://github.com/gunjandatta/sp-banner/blob/master/images/deploySolution.png|alt=deploy solution]]

### Test Page

Access a modern page and validate that the banner is displayed in IE.

[[https://github.com/gunjandatta/sp-banner/blob/master/images/testProd.png|alt=test prod]]