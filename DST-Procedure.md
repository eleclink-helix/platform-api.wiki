# Daylight Saving Time Overview 

The [Daylight Saving Time](https://en.wikipedia.org/wiki/Daylight_saving_time) (DST) period in starts on the _last Sunday of March_ and ends on the _last Sunday of October_. The exact date will change each year but the day and month stay constant.

* On the _last Sunday of March_ at 02:00, clocks will move 1 hour forward to 03:00 - "spring forward", resulting in a **short day**
* On the _last Sunday of October_ at 02:00, clocks will move 1 hour back to 01:00 - "fall back", resulting in a **long day**

As **Helix** [follows](https://github.com/eleclink-helix/platform-api#-data-formats) the `Europe/Paris` time, DST impacts Nominations for all three timescales.

DST is managed within **Helix** as follows:

* On the _last Sunday of March_:
   - There will be **one less MTU** than usual because 02:00 to 03:00 will be skipped ("short day")
   - This will impact _Long Term_, _Day Ahead_ and _Intraday_ Nominations
* On the _last Sunday of October_:
   - There will be **one more MTU** than usual because 02:00 to 03:00 will be duplicated ("long day")
   - This will impact _Long Term_, _Day Ahead_ and _Intraday_ Nominations

# Submitting _Long Term_, _Day Ahead_ or _Intraday_ Nominations 

## Synchronising your system with **Helix**

To ensure that you submit valid nominations, it is recommended to first get the current Nominations for the desired Delivery Day, Timescale and Border Direction in order to [synchronise your system with Helix](https://github.com/eleclink-helix/platform-api/wiki/Nominations#synchronising-your-system-with-helix). Use the [`getNominations`](https://eleclink-helix.github.io/platform-api/#/nomination/getNominations) endpoint for this.

As the Backend works in `UTC` _(which is not impacted by DST)_ will return the **correct number of MTUs** for each Delivery Day, and these exact MTUs are required to be "sent back" when submitting Nominations for the respective Delivery Days.

* on a "short" day _(last Sunday of March)_ the API return will include 
   - 23 MTUs for all Timescales  
* on a "long" day _(last Sunday of October)_ the API return will include 
   - 25 MTUs for all Timescales 

## Submit Nominations through the JSON API

The [`submitNominations`](https://eleclink-helix.github.io/platform-api/#/nomination/submitNominations) endpoint provides a straightforward way to [submit your Organisation's Nominations](https://github.com/eleclink-helix/platform-api/wiki/Nominations#submit-nominations-through-the-json-api) via **Helix's** REST API.

As the Backend works in `UTC` _(which is not impacted by DST)_ you will need to send the **correct number of MTUs** for the respective Delivery Days: 

* on a "short" day _(last Sunday of March)_ the API request must include 
   - 23 MTUs for all Timescales  
* on a "long" day _(last Sunday of October)_ the API request must include 
   - 25 MTUs for all Timescales 
