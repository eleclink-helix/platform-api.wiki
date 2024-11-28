# Fetching _Transmission Rights_

To fetch your _Transmission Rights_ as a Participant user using the [`getTransmissionRightsOverview `](https://eleclink-helix.github.io/platform-api/#/transmission-right/getTransmissionRightsOverview) endpoint, it is required to supply the following parameters to the request:

* specify a "Delivery Day" which fits your query in the `deliveryDay` query parameter
* specify the `timescales` query parameter, with at least one timescale
  - use the parameter 3 times for aggregated all 3 timescales
* always include the `X-Participant-Ids` header parameter, with your [Participant ID](https://github.com/eleclink-helix/platform-api#-what-is-participant-id) as its _single value_

An example request by a Participant would look like this:

```bash
curl -X 'GET' \
  'https://<api_base_url>/v1/transmission-rights/overview?deliveryDay=2025-06-01&timescales=LONG_TERM&timescales=DAY_AHEAD&timescaleTypes=INTRA_DAY' \
  -H 'accept: application/json' \
  -H 'X-API-Key: <your_api_key>' \
  -H 'X-Participant-Ids: <your_participant_id>'
```
and result in the `TransmissionRightsOverview` schema to be returned with a `200 OK` response code
