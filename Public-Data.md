Endpoints in the API Specification under the tags starting with the `public` prefix (currently only `public-auction`) do not require [authentication](https://github.com/eleclink-helix/platform-api#-getting-started) - these are the endpoints serving the publicly facing features of **Helix**.

> 💡  Users that are not registered with ElecLink are able to use the **public** endpoints without an _API Key_ for fetching publicly available data from Helix.

Both ElecLink's Market Participants & the public are **free to use** these endpoints at their convenience. No registration or API-key is needed.

* [Platform Overview](https://helix.eleclink.co.uk/public/platform-overview) - publishing a general overview of the state of the Interconnector

# Platform Overview

**Helix** publishes the following data in both Border Directions:

* Net Transfer Capacity (NTC)
* Total Nominated Capacity
* Scheduled Commercial Exchanges
* Physical Flow

Use the [`getPublicPlatformOverview`](https://eleclink-helix.github.io/platform-api/#/public-overview/getPublicPlatformOverview) endpoint to fetch the above information. Parameters that can be set are: 

* `deliveryDay` - the selected [delivery day](https://github.com/eleclink-helix/platform-api#-data-formats) in `YYYY-MM-DD` format
* `mtuSize` - the "MTU resolution" for the data to be returned in, can be one of `MTU_15_MINS`, `MTU_30_MINS` or `MTU_60_MINS`
