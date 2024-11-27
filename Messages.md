**Helix** uses various _Messages_ to communicate system-wide or Participant-specific updates to its users.

On the UI, the various _Messages_ are available under [the little ✉️  icon in the top-right corner](https://helix.eleclink.co.uk/messages). They are split into a _General System Messages_ and an _Organisation Inbox_ part. Both are also available via the API, so that the messages can be pulled by your external system to ensure that relevant notifications are received by your organisation in a timely and customised manner.

> ⚠️  It is recommended to poll the endpoints no more frequently than every 5 seconds - as this should be sufficient to be up to date and also not risk the exceeding of any API rate limits.

# General System Messages

_General System Messages_ contains system-wide announcements that might be relevant to all Participants. Such messages can be about:

* _Auctions_ being published and moving statuses
* _Nomination Windows_ opening and closing
* _Buy-Now Offers_ being published
* _Nomination Window Overrides_ defined in the system

The General Messages can be accessed via the [`getSystemMessages`](https://eleclink-helix.github.io/platform-api/#/messages/getSystemMessages) endpoint. When querying this endpoint, please ensure to have all mandatory query parameters correctly selected.

# Participant Inbox

The _Participant Inbox_ contains messages related to your organisation specifically, including:

* Nominations submitted by someone in your Organisation
* Curtailment action taken on your _Transmission Rights_ and/or _Nominations_

The _Participant Inbox_ can be queried via the [`getParticipantMessages`](https://eleclink-helix.github.io/platform-api/#/messages/getParticipantMessages) endpoint. This will fetch all messages fitting the search criteria. The [`getParticipantUnreadMessages`](https://eleclink-helix.github.io/platform-api/#/messages/getParticipantUnreadMessages) endpoint fetches the number of your "unread" messages.

> 💡 As a _Message_ being in "unread" status is **only tracked on an Organisation-level**, please keep in mind, that if you implement polling your _Participant Inbox_ frequently, this number will always stay 0 (or a very low number) as each request to the [`getParticipantMessages`](https://eleclink-helix.github.io/platform-api/#/messages/getParticipantMessages) endpoint zeroes the "unread" count!
>
> This also results in anyone in your Organisation observing the the small "unread message count" indicator on **Helix** UI will experience it automatically resetting to zero with the polling frequency.