### [[Previous Step|Step 2]]

# Code Solution

Now that we have created and configured the project, it's time for the fun stuff...the code.

## Import Libraries

Import the ```PlaceholderName``` to render the banner to the ```Top``` area of the modern page. We will also reference the ```SPBanner``` external library.

```ts
import { override } from '@microsoft/decorators';
import { Log } from '@microsoft/sp-core-library';
import { BaseApplicationCustomizer, PlaceholderName } from '@microsoft/sp-application-base';

import * as strings from 'SpBannerApplicationCustomizerStrings';
const LOG_SOURCE: string = 'SpBannerApplicationCustomizer';

// Reference the external library to render the banner
import "sp-banner-2013";
declare var SPBanner;
```

## Navigation Bars

### Update onInit Event

Replace the initialization event to render the banner.

```
@override
public onInit(): Promise<void> {
    // Log
    Log.info(LOG_SOURCE, `Initialized ${strings.Title}`);

    // Handle possible changes on the existence of placeholders
    this.context.placeholderProvider.changedEvent.add(this, this.renderBanner);

    // Resolve the promise
    return Promise.resolve();
}
```

### Create Render Method

The external library will be loaded, so we can reference the SPBanner global variable to render the banner.

```
  // Renders the banner
  private _elBanner: HTMLElement = null;
  private renderBanner() {
    // Do nothing if we have already created the banner
    if (this._elBanner) { return; }

    // Create the element
    this._elBanner = this.context.placeholderProvider.tryCreateContent(PlaceholderName.Top).domElement;

    // Generate the banner
    SPBanner(this._elBanner);
  }
```

### [[Next Step|Step 4]]
