# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v1.15.0 - 2026-12-25

- :arrow_up: Update `@tak-ps/node-safeurl` to v1.11.0 - guards the connect address against DNS rebinding and drops credential headers on a cross-origin redirect
- :rocket: Pass the tag name to the release workflow through the environment & add a `.dockerignore`

### v1.14.0

- :arrow_up: Update Core Dependencies

### v1.13.0  - 2026-11-17

- :arrow_up: Migrate to TS7 for blazing build times
- :arrow_up: Migrate off ESLint onto OXLint for blazing lint times
- :bug: Fix numerous small bugs in the codebase surfaced by OXLint

### v1.12.0  - 2026-11-10

- :bug: Units assigned to a call are read from the `Unit` array Pro Suite returns - a call where a configured agency is only assisting was discarded by the `Agencies` filter and no unit Assignments were written
- :rocket: Unit Assignments take their role from the unit's most recent command log status, the call `Status` is added to the Event remarks and `Agencies` also matches an agency `Name`

### v1.11.0  - 2026-11-08

- :tada: The CAD `CommandLog` of each call for service is written to the Event Timeline as `unit`, `status` and `comment` entries instead of a table in the remarks - each entry carries a content-derived `external_id` so CloudTAK upserts it in place and a poll never duplicates an entry, nothing is cached per entry. Requires the new `timeline:create` permission, which the `CommandLog` input is gated on
- :arrow_up: `@tak-ps/etl` 11.2.0 for `api.Timeline`

### v1.10.0

- :arrow_up: Update Core Dependencies

### v1.9.0

- :tada: The CAD `CommandLog` of each call for service is appended to the Event remarks as a markdown table - disable with the `CommandLog` input
- :rocket: The `Agencies` filter also keeps calls where any assigned unit belongs to a configured agency - a non-primary agency assisting on another agency's call is no longer discarded

### v1.8.3

- :bug: The `Agencies` filter also matches `PrimaryResponseAgency` - calls dispatched by a consolidated dispatch centre on behalf of a configured agency were discarded

### v1.8.2

- :rocket: Show Primary Response Agency in remarks

### v1.8.1

- :bug: Filter out `Unknown` portions of an address which were resulting in poor quality geocodes

### v1.8.0

- :tada: The dispatcher who took a call (`CallTaker`) is added to the Event Assignments under the `Call Taker` role
- :rocket: Split `task.ts` into control flow only - the Pro Suite client moves to `lib/central-square.ts`, CAD record parsing to `lib/cad.ts`, CloudTAK Search geocoding to `lib/geocode.ts` and Event reconciliation to `lib/events.ts` (the `EventSync` shared with `etl-active911`)
- :rocket: A cache miss now resolves the existing Event through an index of the Events visible to the layer by external ID rather than an Event name filter, so a renamed Event is still found
- :white_check_mark: Add unit tests for the Pro Suite client, pagination, token caching and CAD record parsing

### v1.7.0

- :tada: `Calls for Service` are written directly to CloudTAK Events via the `@tak-ps/etl` SDK instead of being submitted as CoT - one Event per CFS number filed under the `central-square` external ID, with the dispatched Units reconciled as Event Assignments and the Event ended once the call is no longer active
- :rocket: CAD `Priority` levels are mapped onto the Event priority scale and the address becomes the Event location
- :rocket: The Event ID & a digest of the last state written are cached in the layer ephemeral store so unchanged calls cost no API calls; the Pro Suite token is merged into the same store
- :tada: Add the `ExpireHours` input (default `1`) - every write sets the Event to end that far out so a call ends on its own if the layer stops reporting; unchanged calls have their expiry pushed out once half the window has elapsed
- :arrow_up: `@tak-ps/etl@^10.24.1`

### v1.6.0

- :arrow_up: Update Core Dependencies

### v1.5.0

- :tada: Add `Agencies` input - an array of Dispatch Agency codes; records whose `DispatchAgency` does not match are discarded before submission

### v1.4.0

- :tada: Expose `CADEvent` & `CADUnit` as named Output schemas via `@tak-ps/etl` Named Schema support - both are returned regardless of `DataType`
- :arrow_up: `@tak-ps/etl@^10.18.0`

### v1.3.0

- :tada: Geocode Calls for Service that have an address but no coordinates via the CloudTAK Search API
- :tada: Add optional `BoundingBox` (`minLon,minLat,maxLon,maxLat`) - geocoded results outside of the box are discarded
- :rocket: Request `event:create`, `event:read`, `event:update` & `search:read` permissions in `capabilities.json`
- :pencil2: Document CloudTAK permissions & geocoding behaviour

### v1.2.0

- :rocket: Build & push via `cloudtak-etl` so `capabilities.json` is annotated onto the OCI manifest

### v1.1.0

- :tada: Add optional `FallbackCoordinates` (`Latitude,Longitude`) used for records without coordinates

### v1.0.0

- :tada: Post CentralSquare Pro Suite Calls for Service locations to the map via `POST /cfs_core/search`
- :tada: Post CentralSquare Pro Suite AVL Unit locations to the map via `POST /units/search`
- :rocket: Cache the OAuth Bearer Token in the layer ephemeral store to respect Pro Suite token rate limits
- :rocket: MVP input surface limited to `BaseURL`, `Username`, `Password`, `Domain`, `DataType` & `DEBUG` - API version, `From` header, active-only filtering, stale time & page limits are fixed constants
- :pencil2: Document agency setup, configuration, limitations, and required Pro Suite permissions
