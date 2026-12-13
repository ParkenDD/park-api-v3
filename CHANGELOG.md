# Changelog

## 0.55.0

Released 2026-12-13

### Features

* [ParkAPI Sources: more DATEX II converters via Mobilithek](https://github.com/ParkenDD/parkapi-sources-v3/pull/462)
* [ParkAPI Sources: new Konstanz disabled converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/461)
* [ParkAPI Sources: Freiburg parking spot type](https://github.com/ParkenDD/parkapi-sources-v3/pull/471)
* [ParkAPI Sources: new DATEX II data sources](https://github.com/ParkenDD/parkapi-sources-v3/pull/472)
* [ParkAPI Sources: Esslingen adaptions](https://github.com/ParkenDD/parkapi-sources-v3/pull/469)


### Fixes

* [ParkAPI Sources: Ubuntu 26.04 support with platform-independent coordinate rounding](https://github.com/ParkenDD/parkapi-sources-v3/pull/473)


### Maintenance

* [ParkAPI Sources: Contipark mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/466)
* [Dependency updates](https://github.com/ParkenDD/park-api-v3/pull/455)


## 0.54.0

Released 2026-10-26

### Features

* [Incremental updates](https://github.com/ParkenDD/park-api-v3/pull/447)
* [Improved tileserver](https://github.com/ParkenDD/park-api-v3/pull/448)
* [Add type to source](https://github.com/ParkenDD/park-api-v3/pull/449)


## 0.53.0

Released 2026-10-25

### Features

* [Mirror Mode support](https://github.com/ParkenDD/park-api-v3/pull/444)
* [CORS support for all public endpoints](https://github.com/ParkenDD/park-api-v3/pull/445)
* [ParkAPI Sources: licence clarifications](https://github.com/ParkenDD/parkapi-sources-v3/pull/449)
* [ParkAPI Sources: BFRK stellplatzanzahl filter](https://github.com/ParkenDD/parkapi-sources-v3/pull/450)
* [ParkAPI Sources: BFRK privatparkplatz filter](https://github.com/ParkenDD/parkapi-sources-v3/pull/451)
* [ParkAPI Sources: Basel filter](https://github.com/ParkenDD/parkapi-sources-v3/pull/452)
* [ParkAPI Sources: BFRK coordinates filter](https://github.com/ParkenDD/parkapi-sources-v3/pull/453)
* [ParkAPI Sources: better defaults at Karlsruhe](https://github.com/ParkenDD/parkapi-sources-v3/pull/456)
* [ParkAPI Sources: new DATEX II converters via Mobilithek](https://github.com/ParkenDD/parkapi-sources-v3/pull/458)
* [ParkAPI Sources: new Karlsruhe and Dortmund converters](https://github.com/ParkenDD/parkapi-sources-v3/pull/459)
* [ParkAPI Sources: User-Agent for all HTTP requests](https://github.com/ParkenDD/parkapi-sources-v3/pull/460)


### Fixes

* [ParkAPI Sources: Freiburg capacity fix](https://github.com/ParkenDD/parkapi-sources-v3/pull/454)
* [ParkAPI Sources: fix several Herrenberg bike issues](https://github.com/ParkenDD/parkapi-sources-v3/pull/455)
* [ParkAPI Sources: fix missing readings at Karlsruhe](https://github.com/ParkenDD/parkapi-sources-v3/pull/457)


### Maintenance

* [Project maintenance and User-Agent](https://github.com/ParkenDD/park-api-v3/pull/446)


## 0.52.0

Released 2026-10-24

### Features

* [ParkAPI Sources: migrate ParkAPI v2 converters](https://github.com/ParkenDD/parkapi-sources-v3/pull/447)
* [ParkAPI Sources: several smaller fixes](https://github.com/ParkenDD/parkapi-sources-v3/pull/448)


### Fixes

* [Handle negative realtime_free_capacity by setting it to zero](https://github.com/ParkenDD/park-api-v3/pull/438)


## 0.51.0

Released 2026-10-24

### Features

* [Internal vector tile server](https://github.com/ParkenDD/park-api-v3/pull/443)


### Maintenance

* [Dependency updates](https://github.com/ParkenDD/park-api-v3/pull/442)
* [ParkAPI Sources: introduce syrupy](https://github.com/ParkenDD/parkapi-sources-v3/pull/434)
* [ParkAPI Sources: dependency updates](https://github.com/ParkenDD/parkapi-sources-v3/pull/446)


## 0.50.0

Released 2026-10-20

### Features

* [Parking spot orientation](https://github.com/ParkenDD/park-api-v3/pull/440)
* [ParkAPI Sources: Parking spot orientation](https://github.com/ParkenDD/parkapi-sources-v3/pull/436)


### Fixes

* [ParkAPI Sources: BFRK: Update bike parking types for SAFE_WALL_LOOPS and WALL_LOOPS](https://github.com/ParkenDD/parkapi-sources-v3/pull/437)
* [ParkAPI Sources: fix definition](https://github.com/ParkenDD/parkapi-sources-v3/pull/444)
* [ParkAPI Sources: Hotfix: bfrk_bw_bike - Add SAFE_WALL_LOOPS and WALL_LOOPS](https://github.com/ParkenDD/parkapi-sources-v3/pull/445)


### Maintenance

* [ParkAPI Sources: Add Herrenberg mapping for ParkingSite and ParkingSpot](https://github.com/ParkenDD/parkapi-sources-v3/pull/412)


## 0.49.2

Released 2026-10-03

> [!NOTE]
> Outdated realtime data no longer removes the `realtime_*` fields from the API output, it just sets
> `has_realtime_data` to `false`. The config value `UNSET_REALTIME_AFTER_MINUTES` has been replaced by
> `UNSET_REALTIME_PULL_AFTER_MINUTES` (default 30 minutes) and `UNSET_REALTIME_PUSH_AFTER_MINUTES` (default 24 hours).


### Fixes

* [More sophisticated `has_realtime_data` output](https://github.com/ParkenDD/park-api-v3/pull/435)
* [Better source status at push endpoints](https://github.com/ParkenDD/park-api-v3/pull/434)
* [Extend OpenAPI docs](https://github.com/ParkenDD/park-api-v3/pull/433)
* [Fix parking site group schema](https://github.com/ParkenDD/park-api-v3/pull/432)
* [Fix schema title from `ParkingSiteHistory` to `ParkingSiteGroup`](https://github.com/ParkenDD/park-api-v3/pull/420)
* [ParkAPI Sources: Correct usage of Push and PullConverter](https://github.com/ParkenDD/parkapi-sources-v3/pull/427)
* [ParkAPI Sources: Correct Mapping Spec for Orientation in Esslingen](https://github.com/ParkenDD/parkapi-sources-v3/pull/430)
* [ParkAPI Sources: Update mapping konstanz disabled](https://github.com/ParkenDD/parkapi-sources-v3/pull/424)
* [ParkAPI Sources: Add missing public_urls](https://github.com/ParkenDD/parkapi-sources-v3/pull/432)


### Maintenance

* [Dependency updates](https://github.com/ParkenDD/park-api-v3/pull/436)
* [ParkAPI Sources: Add Esslingen to README](https://github.com/ParkenDD/parkapi-sources-v3/pull/429)
* [ParkAPI Sources: fix readme sources](https://github.com/ParkenDD/parkapi-sources-v3/pull/435)
* [ParkAPI Sources: dependency updates](https://github.com/ParkenDD/parkapi-sources-v3/pull/433)


## 0.49.1

Released 2026-09-28

> [!WARNING]
> **Breaking change:** the legacy attribute `restricted_to` (parking sites and parking spots) is no longer accepted
> as input and no longer part of the API output, use `restrictions` instead. The legacy output attribute
> `is_supervised` has been removed as well, use `supervision_type` instead.

### Maintenance

* Remove legacy attributes `restricted_to` and `is_supervised`


## 0.49.0

Released 2026-09-28

> [!WARNING]
> **Breaking change:** the legacy capacity attributes, deprecated since 0.35.0, have been removed. This affects
> `capacity_{audience}`, `realtime_capacity_{audience}` and `realtime_free_capacity_{audience}` for the audiences
> `disabled`, `woman`, `family`, `charging`, `carsharing`, `truck` and `bus`. They are no longer accepted as input
> and no longer part of the API output, and the corresponding database columns are dropped by a migration. Please use
> `restrictions` instead.

### Maintenance

* [Remove legacy attributes](https://github.com/ParkenDD/park-api-v3/pull/428)


## 0.48.0

Released 2026-09-07

### Features

* [`modified_since` filter for parking sites and parking spots](https://github.com/ParkenDD/park-api-v3/pull/407)
* [ParkAPI Sources: Nagold Bike Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/416)
* [ParkAPI Sources: Update mapping nagold bike](https://github.com/ParkenDD/parkapi-sources-v3/pull/417)


### Fixes

* [ParkAPI Sources: Sensade: update park and ride type to CARPOOL](https://github.com/ParkenDD/parkapi-sources-v3/pull/420)
* [ParkAPI Sources: radvis update](https://github.com/ParkenDD/parkapi-sources-v3/pull/421)
* [ParkAPI Sources: RADVIS: add new mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/419)
* [ParkAPI Sources: updated friedrichshafen easypark](https://github.com/ParkenDD/parkapi-sources-v3/pull/423)
* [ParkAPI Sources: Friedrichshafen: Update permissions_translation](https://github.com/ParkenDD/parkapi-sources-v3/pull/413)


### Maintenance

* [Dependency updates](https://github.com/ParkenDD/park-api-v3/pull/409)
* [Dependency updates](https://github.com/ParkenDD/park-api-v3/pull/418)
* [ParkAPI Sources: dependency updates](https://github.com/ParkenDD/parkapi-sources-v3/pull/415)
* [ParkAPI Sources: dependency updates](https://github.com/ParkenDD/parkapi-sources-v3/pull/422)


## 0.47.4

Released 2026-07-13

### Fixes

* [ParkAPI Sources: readable name for esslingen](https://github.com/ParkenDD/parkapi-sources-v3/pull/407)
* [ParkAPI Sources: change name to readable names from parking type](https://github.com/ParkenDD/parkapi-sources-v3/pull/410)
* [ParkAPI Sources: fix timeout issues](https://github.com/ParkenDD/parkapi-sources-v3/pull/411)


## 0.47.3

Released 2026-07-13

### Fixes

* [ParkAPI Sources: fix more karlsruhe ca](https://github.com/ParkenDD/parkapi-sources-v3/pull/409)


## 0.47.2

Released 2026-07-13

### Fixes

* [ParkAPI Sources: remove karlsruhe cert injection](https://github.com/ParkenDD/parkapi-sources-v3/pull/408)


## 0.47.1

Released 2026-07-08

### Fixes

* [ParkAPI Sources: add child class attributes at toll collect](https://github.com/ParkenDD/parkapi-sources-v3/pull/405)


## 0.47.0

Released 2026-07-06

### Features

* [ParkAPI Sources: Toll Collect truck parking](https://github.com/ParkenDD/parkapi-sources-v3/pull/400)


### Fixes

* [ParkAPI Sources: add vrn p+r realtime fix](https://github.com/ParkenDD/parkapi-sources-v3/pull/401)
* [ParkAPI Sources: ignore apcoa hidden, add mapping docs](https://github.com/ParkenDD/parkapi-sources-v3/pull/403)
* [ParkAPI Sources: allow any apcoa type and ignore it](https://github.com/ParkenDD/parkapi-sources-v3/pull/404)
* [ParkAPI Sources: fix heidelberg disabled name](https://github.com/ParkenDD/parkapi-sources-v3/pull/402)



## 0.46.0

Released 2026-06-21

### Features

* [ParkAPI Sources: Ellwangen parking via Sensit API](https://github.com/ParkenDD/parkapi-sources-v3/pull/390)
* [ParkAPI Sources: velobrix `park_and_ride_type=TRAIN`](https://github.com/ParkenDD/parkapi-sources-v3/pull/388)


### Fixes

* [Adapt to OSM opening time breaking change](https://github.com/ParkenDD/park-api-v3/commit/e46f76d2e7fc71f9707a22b3787cd632272ae4b6)
* [ParkAPI Sources: fix BOM issues](https://github.com/ParkenDD/parkapi-sources-v3/pull/389)


### Maintenance

* [Move to uv](https://github.com/ParkenDD/park-api-v3/pull/391)
* [Update GitHub actions](https://github.com/ParkenDD/park-api-v3/pull/393)
* [ParkAPI Sources: move to uv](https://github.com/ParkenDD/parkapi-sources-v3/pull/392)
* [ParkAPI Sources: test converter registration](https://github.com/ParkenDD/parkapi-sources-v3/pull/391)


## 0.45.1

Released 2026-06-16

### Fixes

* [ParkAPI Sources: fix friedrichshafen easypark converter registration](https://github.com/ParkenDD/parkapi-sources-v3/pull/387)


## 0.45.0

Released 2026-06-13

### Features

* [linear_parking_position support](https://github.com/ParkenDD/park-api-v3/pull/381)
* [Improves has_realtime_data and realtime data output, disabling for data older then 30 min](https://github.com/ParkenDD/park-api-v3/pull/377)
* [ParkAPI Sources: Freiburg Easypark](https://github.com/ParkenDD/parkapi-sources-v3/pull/382)
* [Regionalschluessel Support](https://github.com/ParkenDD/park-api-v3/pull/379)


### Fixes

* [ParkAPI Sources: `PARK_API_KARLSRUHE_CAR_IGNORE_MISSING_CAPACITIES` flag for Karlsruhe to reduce repeating log messages](https://github.com/ParkenDD/parkapi-sources-v3/pull/380)
* [numeric lat/lon output](https://github.com/ParkenDD/park-api-v3/pull/380)


### Maintenance

* [Move to structlog](https://github.com/ParkenDD/park-api-v3/pull/378)
* [Improved documentation](https://github.com/ParkenDD/park-api-v3/pull/376)


## 0.44.1

Released 2026-05-06

### Fixes

* [fix duplicate reference error](https://github.com/ParkenDD/park-api-v3/pull/374)


## 0.44.0

Released 2026-05-04

### Features

* [ParkAPI Sources: Recreate konstanz bike](https://github.com/ParkenDD/parkapi-sources-v3/pull/374)


### Fixes

* [ParkAPI Sources: Adapt BFRK bike parking changes](https://github.com/ParkenDD/parkapi-sources-v3/pull/373)


## 0.43.2

Released 2026-03-16

* [ParkAPI Sources: herrenberg bike: remove empty restrictions](https://github.com/ParkenDD/parkapi-sources-v3/pull/367)


## 0.43.1

Released 2026-03-16

### Fixes

* [ParkAPI Sources: Add support for static patches to xlsx push converters and others](https://github.com/ParkenDD/parkapi-sources-v3/pull/362)
* [ParkAPI Sources: refactor bfrk car source](https://github.com/ParkenDD/parkapi-sources-v3/pull/366)
* [ParkAPI Sources: herrenberg bike: update url and fix AttributeError](https://github.com/ParkenDD/parkapi-sources-v3/pull/355)


### Maintenance

* [dependency updates](https://github.com/ParkenDD/park-api-v3/pull/373)



## 0.43.0

Released 2026-02-10

### Features

* [ParkAPI Sources: Bielefeld](https://github.com/ParkenDD/parkapi-sources-v3/pull/347)
* [ParkAPI Sources: Jena](https://github.com/ParkenDD/parkapi-sources-v3/pull/344)
* [ParkAPI Sources: Basel](https://github.com/ParkenDD/parkapi-sources-v3/pull/86)


### Fixes

* [ParkAPI Sources: herrenberg_bike: update to the new mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/340)
* [ParkAPI Sources: heilbronn_goldbeck: add static data patching possibility](https://github.com/ParkenDD/parkapi-sources-v3/pull/345)


## 0.42.0

Released 2026-01-18

### Features

* [output existing duplicates](https://github.com/ParkenDD/park-api-v3/pull/371)


# 0.41.3

Released 2026-01-17

### Fixes

* [ParkAPI Sources: add bfrk filter and add tests](https://github.com/ParkenDD/parkapi-sources-v3/issues/322)
* [ParkAPI Sources: set karlsruhe disabled attribute properly](https://github.com/ParkenDD/parkapi-sources-v3/pull/338)
* [ParkAPI Sources: better-realtime_data_updated_at-logic-at-combined-inputs](https://github.com/ParkenDD/parkapi-sources-v3/pull/337)


## 0.41.2

Released 2026-01-15

### Fixes

* [ParkAPI Sources: fix karlsruhe tls](https://github.com/ParkenDD/parkapi-sources-v3/pull/336)


## 0.41.1

Released 2026-01-12

### Fixes

* [ParkAPI Sources: enable realtime at karlsruhe disabled](https://github.com/ParkenDD/parkapi-sources-v3/pull/334)


## 0.41.0

Released 2026-01-05

### Features

* [ParkAPI Sources: Stadtwerke Heilbronn: GOLDBECK Parking Services](https://github.com/ParkenDD/parkapi-sources-v3/pull/315)
* [ParkAPI Sources: Karlsruhe Disabled: Realtime Extension](https://github.com/ParkenDD/parkapi-sources-v3/pull/330)
* [ParkAPI Sources: Parking Audience Enum update, now supporting CARGOBIKE](https://github.com/ParkenDD/parkapi-sources-v3/pull/332)
* [GET and DELETE ParkingSite / ParkingSpot](https://github.com/ParkenDD/park-api-v3/pull/372)


## 0.40.1

Released 2025-12-19

### Fixes

* [Various smaller fixes from ParkAPI Sources](https://github.com/ParkenDD/parkapi-sources-v3/releases/tag/0.32.1)
* Dependency updates


## 0.40.0

Released 2025-12-01

### Features

* [Parking spot site relation](https://github.com/ParkenDD/park-api-v3/pull/367)
* [ParkAPI Sources: relation between parking sites and spots](https://github.com/ParkenDD/parkapi-sources-v3/pull/306)


### Fixes

* [ParkAPI Sources: set disabled restriction at konstanz disabled](https://github.com/ParkenDD/parkapi-sources-v3/pull/307)
* [ParkAPI Sources: add max_stay to restrictions](https://github.com/ParkenDD/parkapi-sources-v3/pull/308)
* [deprecate parking_site.max_stay](https://github.com/ParkenDD/park-api-v3/pull/366)
* [fix patches at rest updates](https://github.com/ParkenDD/park-api-v3/pull/361)


## 0.39.0

Released 2025-11-17

### Features

* [ParkAPI Sources: ParkRaumCheck mapping + implementation](https://github.com/ParkenDD/parkapi-sources-v3/pull/196)


### Fixes

* [ParkingSpotRestriction docs fix](https://github.com/ParkenDD/park-api-v3/pull/358)
* [better deprecation notices](https://github.com/ParkenDD/park-api-v3/pull/359)
* [ParkAPI Sources: freiburg_vag_bike: Map Bike + Ride to park_and_ride_type](https://github.com/ParkenDD/parkapi-sources-v3/pull/304)
* [ParkAPI Sources: Hotfix: for mismatched realtime_free_capacity data](https://github.com/ParkenDD/parkapi-sources-v3/pull/303)


### Maintenance

* [dependency updates](https://github.com/ParkenDD/park-api-v3/pull/360)


## 0.38.1

Released 2025-11-12

### Fixes

* [ParkAPI Sources: bfrk: add missing base class](https://github.com/ParkenDD/parkapi-sources-v3/pull/302)


## 0.38.0

Released 2025-11-10

### Features

* [bfrk disabled spots](https://github.com/ParkenDD/parkapi-sources-v3/pull/300)


### Fixes

* [legacy restricted to, tests](https://github.com/ParkenDD/park-api-v3/pull/356)


## 0.37.0

Released 2025-11-03

### Features

* [ParkAPI Sources: Add Freiburg VAG bike boxes](https://github.com/ParkenDD/parkapi-sources-v3/pull/296)


### Fixes

* [legacy api fields support](https://github.com/ParkenDD/park-api-v3/pull/354)
* [add max_width to docs](https://github.com/ParkenDD/park-api-v3/pull/353)


## 0.36.0

Released 2025-10-27

### Features

* [bounding box search](https://github.com/ParkenDD/park-api-v3/pull/352)


## 0.35.0

Released 2025-10-20

This release introduces the new `restrictions` system to get rid of `capacity_{audience}` fields, which are
deprecated.

### Features

* [restrictions](https://github.com/ParkenDD/park-api-v3/pull/350)


## 0.34.1

Released 2025-10-14

### Fixes

* [ParkAPI Sources: Change Enum ParkingSiteType to ParkingSpotType at Sensade](https://github.com/ParkenDD/parkapi-sources-v3/pull/293)


## 0.34.0

Released 2025-10-13

### Features

* [ParkAPI Sources: Integrate P+M or carpooling from Sensade API](https://github.com/ParkenDD/parkapi-sources-v3/pull/288)


### Fixes

* [ParkAPI Sources: kienzler: change public_url to use direct_link value](https://github.com/ParkenDD/parkapi-sources-v3/pull/290)
* [ParkAPI Sources: ensure valid osm opening times](https://github.com/ParkenDD/parkapi-sources-v3/pull/289)
* [more robust opening time handler, dependency updates](https://github.com/ParkenDD/park-api-v3/pull/345)


## 0.33.0

Released 2025-09-22

### Features

* [reset duplicates](https://github.com/ParkenDD/park-api-v3/pull/336)


### Fixes

* [logging fixes](https://github.com/ParkenDD/park-api-v3/pull/335)


## 0.32.1

Released 2025-09-15

### Fixes

* [ParkAPI Sources: allow linestrings at radolfzell](https://github.com/ParkenDD/parkapi-sources-v3/pull/285)


## 0.32.0

Released 2025-09-10

### Features

* [Extended logging, including OpenTelemetry formatter](https://github.com/ParkenDD/park-api-v3/pull/251)


## 0.31.0

Released 2025-09-08

### Features

* [success metrics](https://github.com/ParkenDD/park-api-v3/pull/330)


### Fixes

* [Better duration support, more efficient sub-object updates, support geojson upload](https://github.com/ParkenDD/park-api-v3/pull/329)
* [ParkAPI Sources: update spatial.vrn.de link](https://github.com/ParkenDD/parkapi-sources-v3/pull/280)


### Maintenance

* [dependency updates](https://github.com/ParkenDD/park-api-v3/pull/331)


## 0.30.0

Released 2025-08-31

### Features

* [ParkAPI Sources: Kienzler: Ulm Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/277)
* [ParkAPI Sources: Radolfzell Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/276)
* [ParkAPI Sources: Ladenburg Parkraumcheck Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/275)
* [ParkAPI Sources: Karlsruhe Disabled Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/274)
* [ParkAPI Sources: Heidelberg Disabled Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/273)


### Fixes

* [ParkAPI Sources: bfrk validation errors for osmlinks](https://github.com/ParkenDD/parkapi-sources-v3/pull/272)
* [ParkAPI Sources: Fix missing konstanz data: made realtime data optional](https://github.com/ParkenDD/parkapi-sources-v3/pull/271)


## 0.29.1

Released 2025-08-18

### Fixes

* [limit restricion fields](https://github.com/ParkenDD/park-api-v3/pull/323)
* [ParkAPI Sources: fix patching system subobjects](https://github.com/ParkenDD/parkapi-sources-v3/pull/268)
* [ParkAPI Sources: Heidelberg: Fix uid mismatch and missing realtime data](https://github.com/ParkenDD/parkapi-sources-v3/pull/267)
* [ParkAPI Sources: freiburg scanner address](https://github.com/ParkenDD/parkapi-sources-v3/pull/266)
* [ParkAPI Sources: better pbw realtime data field](https://github.com/ParkenDD/parkapi-sources-v3/pull/265)


### Maintenance

* Several dependency updates, most notably `lxml` 5.x -> 6.x.


## 0.29.0

Released 2025-08-11

### Features

* [ParkAPI Sources: Aalen converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/258)
* [ParkAPI Sources: Unify Patching to support ParkingSpot patches](https://github.com/ParkenDD/parkapi-sources-v3/pull/260)
* [ParkAPI Sources: Konstanz Disabled converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/257)
* [Additional type filter](https://github.com/ParkenDD/park-api-v3/pull/315)


### Fixes

* [Bahn_v2: Add park_and_ride_type=TRAIN](https://github.com/ParkenDD/parkapi-sources-v3/pull/259)


## 0.28.0

Released 2025-07-28

⚠️ From admin management perspective, this release is breaking, as the endpoint for generic uploads changes from
`/api/admin/v1/generic-parking-sites` to `/api/admin/v1/generic`. Data consumers do not experience any breaking
changes.


### Features

* [extend data model, more abstract admin api](https://github.com/ParkenDD/park-api-v3/pull/310)
* [ParkAPI Sources: Synchronize and extend data model](https://github.com/ParkenDD/parkapi-sources-v3/pull/249)
* [ParkAPI Sources: Esslingen Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/250)
* [ParkAPI Sources: Freiburg Scanner Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/251)
* [ParkAPI Sources: Heidelberg EasyPark Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/252)
* [ParkAPI Sources: Keltern Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/253)
* [ParkAPI Sources: Reutlingen Disabled Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/254)



## 0.27.0

Released 2025-07-21

### Features

* [generic parking site push endpoints](https://github.com/ParkenDD/park-api-v3/pull/305)


### Fixes

* [ParkAPI Sources: Extend Friedrichshafen](https://github.com/ParkenDD/parkapi-sources-v3/pull/244)
* [more parking spots](https://github.com/ParkenDD/park-api-v3/pull/297)


### Maintenance

* Dependency Updates



## 0.26.0

Released 2025-07-14

### Features

* [ParkAPI Sources: Integrate B+B Parkhaus Push Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/237)


### Fixes

* [ParkAPI Sources: Freiburg: fixed closed status](https://github.com/ParkenDD/parkapi-sources-v3/pull/242)
* [ParkAPI Sources: recreate Makefile](https://github.com/ParkenDD/parkapi-sources-v3/pull/241)



## 0.25.1

### Fixes

* [ParkAPI Sources: Freiburg P+R Attribute](https://github.com/ParkenDD/parkapi-sources-v3/pull/235)
* [ParkAPI Sources: Freiburg OpeningTime logic](https://github.com/ParkenDD/parkapi-sources-v3/pull/234)


## 0.25.0

Released 2025-06-23

### Features

* [ParkAPI Sources: Freiburg P+R Converters](https://github.com/ParkenDD/parkapi-sources-v3/pull/230)


## 0.24.0

Released 2025-06-02

### Features

* [Sources + ParkingSpot Admin REST API](https://github.com/ParkenDD/park-api-v3/pull/293)


## 0.23.1

Released 2025-06-02

### Fixes

* [ParkAPI Sources: Extend static data to Freiburg](https://github.com/ParkenDD/parkapi-sources-v3/pull/226)


## 0.23.0

Released 2025-05-18

### Features

* [ParkAPI Sources: ParkingSite patch system](https://github.com/ParkenDD/parkapi-sources-v3/pull/208)
* [ParkAPI Sources: Freiburg ParkingSpots](https://github.com/ParkenDD/parkapi-sources-v3/pull/214)
* [ParkAPI Sources: Ulm Sensors ParkingSites and ParkingSpots](https://github.com/ParkenDD/parkapi-sources-v3/pull/203)
* [ParkAPI Sources: ParkingSpot type support for Friedrichshafen Sensors](https://github.com/ParkenDD/parkapi-sources-v3/pull/213)


### Maintenance

* Dependency updates


## 0.22.1

Released 2025-05-10

### Features

* [ensure valid metrics](https://github.com/ParkenDD/park-api-v3/pull/284)


## 0.22.0

Released 2025-05-10

### Features

* [better realtime monitoring](https://github.com/ParkenDD/park-api-v3/pull/283)


## 0.21.3

Released 2025-05-08

### Fixes

* Fixes migration in 0.21.2


## 0.21.2

Released 2025-05-08

### Fixes

* [Fixes realtime updates at heartbeat mechanism](https://github.com/ParkenDD/park-api-v3/pull/282)


## 0.21.1

Released 2025-04-12

This release introduces automated OpenAPI docs testing in integration tests.

### Fixes

* [Better OpenAPI documentation with automated OpenAPI testing with documentation fixes](https://github.com/ParkenDD/park-api-v3/pull/271)


## 0.21.0

Released 2025-04-09

This release is a major change, as it introduces parking spots. The new parking spot endpoint can be accessed via
`/api/public/v3/parking-spots`, you will find the documentation at
`/documentation/public.html#/paths/v3-parking-spots/get`.

Additionally, the project introduces integration tests via CI and multiple automated endpoint tests.

### Features

* [Parking spots and integration tests](https://github.com/ParkenDD/park-api-v3/pull/268)
* [ParkAPI Sources: Friedrichshafen Sensors](https://github.com/ParkenDD/parkapi-sources-v3/pull/198)


## 0.20.4

Released 2025-04-02

### Fixes

* [ParkAPI Sources: Update pum_bw mapping and data](https://github.com/ParkenDD/parkapi-sources-v3/pull/197)
* [ParkAPI Sources: Changed source_url for herrenberg_bike](https://github.com/ParkenDD/parkapi-sources-v3/pull/194)
* [Fixed bug in setting realtime_free_capacity greater than capacity](https://github.com/ParkenDD/park-api-v3/pull/263)
* [support unsetting duplicates](https://github.com/ParkenDD/park-api-v3/pull/267)


## 0.20.3

Release 2025-03-07

### Fixes

* [ParkAPI Sources: Fix and reduce validation errors in converters](https://github.com/ParkenDD/parkapi-sources-v3/pull/191)


## 0.20.2

Release 2025-02-22

### Fixes

* [ParkAPI Sources: introduce request helper](https://github.com/ParkenDD/parkapi-sources-v3/pull/190)


## 0.20.1

Released 2025-02-19

## Fixes

* [ParkAPI Sources: Fix bahn converter by creating session for client cert requests](https://github.com/ParkenDD/parkapi-sources-v3/pull/189)


## 0.20.0

Released 2025-02-19

## Features

* [Debug Mechanism](https://github.com/ParkenDD/park-api-v3/pull/250)
* [ParkAPI Sources: Debug Mode for dumping full communication per source](https://github.com/ParkenDD/parkapi-sources-v3/pull/187)
* [ParkAPI Sources: Add Aachen](https://github.com/ParkenDD/parkapi-sources-v3/pull/186)


## Maintenance

* [ParkAPI Sources: Datex2 Refactoring for good parent classes for any Datex2 source](https://github.com/ParkenDD/parkapi-sources-v3/pull/186)



## 0.19.0

### Features

* [Duplicate query: Add source_id and source_uid ](https://github.com/ParkenDD/park-api-v3/pull/242)


## 0.18.1

### Fixes

* [Hotfix ParkAPI OpeningTime output for ParkAPI v1](https://github.com/ParkenDD/park-api-v3/pull/241)


## 0.18.0

### Features

* [Switch to Alpine base image and Python 3.12](https://github.com/ParkenDD/park-api-v3/pull/237)


### Fixes

* [ParkAPI Sources: Add required attributes at several converters](https://github.com/ParkenDD/parkapi-sources-v3/pull/183)


### Maintenance

* [Several dependency updates](https://github.com/ParkenDD/park-api-v3/pull/237)


## 0.17.3

Released 2025-01-24

### Fixes

* [Better sources output and documentation](https://github.com/ParkenDD/park-api-v3/pull/231)


## 0.17.2

Released 2025-01-21

### Fixes

* Catch even more exceptions at plausibility check


## 0.17.1

Released 2025-01-21

### Fixes

* Fix issue with database fields which can be None


## 0.17.0

Released 2025-01-21

### Features

* [Add plausibility check for realtime_free_capacity values](https://github.com/ParkenDD/park-api-v3/pull/222)
* [ParkAPI Sources: Add VRN Park and Ride Realtime Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/180)
* [ParkAPI Sources: Add bahnv2 bike parking locked and open](https://github.com/ParkenDD/parkapi-sources-v3/pull/172)

### Fixes

* [ParkAPI Sources: opendata_swiss: change to new source_url](https://github.com/ParkenDD/parkapi-sources-v3/pull/179)


## 0.16.5

Released 2025-01-07

### Fixes

* [Fixes a config format issue](https://github.com/ParkenDD/park-api-v3/pull/230)


## 0.16.4

Released 2024-12-31

### Fixes

* [Fixes an issue with default minute value at crontab](https://github.com/ParkenDD/park-api-v3/pull/227)


## 0.16.3

Released 2024-12-26

### Fixes

* [Fixes an issue with logs not sent to Loki in Celery](https://github.com/ParkenDD/park-api-v3/pull/226)


## 0.16.2

Released 2024-11-28

### Fixes

* [Fixes an issue with Celery Tasks sometimes preventing static data imports](https://github.com/ParkenDD/park-api-v3/pull/224)


## 0.16.1

Released 2024-11-27

### Fixes

* [Improved cron and logging](https://github.com/ParkenDD/park-api-v3/pull/223)
* [ParkAPI Sources: GeoJSON Approach cleanup](https://github.com/ParkenDD/parkapi-sources-v3/pull/173)
* [ParkAPI Sources: Fix DateTime Format at Karlsruhe](https://github.com/ParkenDD/parkapi-sources-v3/pull/173)
* [ParkAPI Sources: Fix optional attributes at Kienzler](https://github.com/ParkenDD/parkapi-sources-v3/pull/173)


## 0.16.0

Released 2024-11-25

## Features

* [ParkAPI Sources: New Source: Velobrix](https://github.com/ParkenDD/parkapi-sources-v3/pull/165)
* [ParkAPI Sources: Kienzler: use static data as additional data input](https://github.com/ParkenDD/parkapi-sources-v3/pull/168)


## 0.15.3

Released 2024-11-20

### Fixes

* [Allow Realtime Opening Status Null](https://github.com/ParkenDD/park-api-v3/pull/221)


## 0.15.2

Released 2024-11-12

### Fixes

* [ParkAPI Sources: APCOA: Remove park control objects and added production endpoint](https://github.com/ParkenDD/parkapi-sources-v3/pull/162)
* [ParkAPI Sources: radvis_bw: filter unprintable characters](https://github.com/ParkenDD/parkapi-sources-v3/pull/167)
* [ParkAPI Sources: multiple converters: set opening status to none if unset](https://github.com/ParkenDD/parkapi-sources-v3/pull/160)


## 0.15.1

Released 2024-10-29

## Fixes

* [documentation fixes](https://github.com/ParkenDD/park-api-v3/pull/218)
* [ruff modernization](https://github.com/ParkenDD/park-api-v3/pull/218)
* [ParkAPI Sources: Fixed Karlsruhe format for stand_stammdaten ](https://github.com/ParkenDD/parkapi-sources-v3/pull/152)
* [ParkAPI Sources: ruff modernization](https://github.com/ParkenDD/parkapi-sources-v3/pull/155)


## 0.15.0

Released 2024-10-17

### Features

* [ParkAPI Sources: Add Kienzler VVS Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/147)


### Fixes

* [ParkAPI Sources: Update pbw data for static parking sites](https://github.com/ParkenDD/parkapi-sources-v3/pull/144)
* [ParkAPI Sources: Update kienzler data for static parking sites](https://github.com/ParkenDD/parkapi-sources-v3/pull/145)
* [ParkAPI Sources: Fix bfrk_bw_car attribute after source change](https://github.com/ParkenDD/parkapi-sources-v3/pull/149)


## 0.14.3

Released 2024-09-24

### Fixes

* [ParkAPI Sources: Fix BFRK infraid](https://github.com/ParkenDD/parkapi-sources-v3/pull/140)


## 0.14.2

Released 2024-09-24

### Fixes

* [ParkAPI Sources: enforce capacity](https://github.com/ParkenDD/parkapi-sources-v3/pull/133)
* [ParkAPI Sources: remove confusing herrenberg field](https://github.com/ParkenDD/parkapi-sources-v3/pull/134)
* [ParkAPI Sources: set kienzler public url](https://github.com/ParkenDD/parkapi-sources-v3/pull/135)
* [ParkAPI Sources: fix Herrenberg parking type mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/136)


## 0.14.1

Released 2024-09-22

### Fixes

* [Remove generic bike](https://github.com/ParkenDD/park-api-v3/pull/205)
* [ParkAPI Sources: Add VRS data](https://github.com/ParkenDD/parkapi-sources-v3/pull/123)
* [ParkAPI Sources: Fix bahn mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/124)
* [ParkAPI Sources: Fix PBW Mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/125)
* [ParkAPI Sources: Fix Heidelberg fee](https://github.com/ParkenDD/parkapi-sources-v3/pull/126)
* [ParkAPI Sources: Split up kienzler requests](https://github.com/ParkenDD/parkapi-sources-v3/pull/128)
* [ParkAPI Sources: Fix bfrk mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/129)


## 0.14.0

Released 2024-09-16

### Features

* [ParkAPI Sources: Herrenberg static bike pull converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/110)


### Fixes

* [ParkAPI Sources: Park and Ride at BFRK](https://github.com/ParkenDD/parkapi-sources-v3/pull/121)
* [small fixes in openapi docs](https://github.com/ParkenDD/park-api-v3/pull/200)


## 0.13.1

Released 2024-09-09

### Fixes

* [ParkAPI Sources: has_fee True at all Heidelberg parking sites](https://github.com/ParkenDD/parkapi-sources-v3/pull/117)


## 0.13.0

Released 2024-09-03

### Features

* [ParkAPI Sources: Hüfner Push Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/106)


### Fixes

* [ParkAPI Sources: BFRK: Make URL configurable](https://github.com/ParkenDD/parkapi-sources-v3/pull/114)
* [ParkAPI Sources: Karlsruhe Bike: Ignore missing capacities](https://github.com/ParkenDD/parkapi-sources-v3/pull/113)
* [ParkAPI Sources: APCOA: Ignore missing coordinates](https://github.com/ParkenDD/parkapi-sources-v3/pull/112)
* [ParkAPI Sources: APCOA: Fox OSM Opening Times](https://github.com/ParkenDD/parkapi-sources-v3/pull/107)


## 0.12.0

Released 2024-08-24

### Features

* [ParkAPI Sources: BFRK: Use API](https://github.com/ParkenDD/parkapi-sources-v3/pull/109)
* [Add max_width Support](https://github.com/ParkenDD/park-api-v3/pull/194)


### Fixes

* [ParkAPI Sources: Dynamic Realtime Setting at Karlsruhe](https://github.com/ParkenDD/parkapi-sources-v3/pull/105)
* [ParkAPI Sources: Fixes VRS UID mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/108)


## 0.11.0

Released 2024-08-20

### Features

* [ParkAPI Sources: Converters for Bondorf, Kirchheim, Neustadt and Vaihingen](https://github.com/ParkenDD/parkapi-sources-v3/pull/98)
* [ParkAPI Sources: Converter for Konstanz](https://github.com/ParkenDD/parkapi-sources-v3/pull/102)


### Fixes

* [ParlAPI Sources: Fixes env vars at Kienzler split-up](https://github.com/ParkenDD/parkapi-sources-v3/pull/101)


## 0.10.0

Released 2024-08-15

### Features

* [Introduce parking site groups](https://github.com/ParkenDD/park-api-v3/pull/192)
* [ParkAPI Sources: parking site groups](https://github.com/ParkenDD/parkapi-sources-v3/pull/95)
* [ParkAPI Sources: split up kienzler](https://github.com/ParkenDD/parkapi-sources-v3/pull/96)


### Fixes

* [Query optimization for much faster response times with large dataabses](https://github.com/ParkenDD/park-api-v3/pull/192)
* [ParkAPI Sources: Karlsruhe converter: Updated parking place name and opening_status attributes](https://github.com/ParkenDD/parkapi-sources-v3/pull/94)


## 0.9.0

Released 2024-08-08

### Features

* [ParkAPI Sources: Opendata Swiss pull converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/70)

### Fixes

* [ParkAPI Sources: Ellwangen converter: Added OSM opening_hours](https://github.com/ParkenDD/parkapi-sources-v3/pull/90)
* [ParkAPI Sources: Updated the source_url Karlsruhe converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/88)
* [ParkAPI Sources: Goldbeck converter: Added OSM opening_hours](https://github.com/ParkenDD/parkapi-sources-v3/pull/89)
* [ParkAPI Sources: Fix Ulm scraper](https://github.com/ParkenDD/parkapi-sources-v3/pull/82)
* [ParkAPI Sources: Fix Herrenberg address](https://github.com/ParkenDD/parkapi-sources-v3/pull/83)
* [ParkAPI Sources: Fix Herrenberg state mapping](https://github.com/ParkenDD/parkapi-sources-v3/pull/84)
* [ParkAPI Sources: Fix BFRK is_covered naming](https://github.com/ParkenDD/parkapi-sources-v3/pull/85)



## 0.8.0

Released 2024-07-23

### Features

* [Goldbeck support](https://github.com/ParkenDD/parkapi-sources-v3/pull/68)


## 0.7.6

Released 2024-07-23

### Features

* [Add pull errors to log](https://github.com/ParkenDD/park-api-v3/pull/178)

### Maintenance

* Dependency updates


## 0.7.5

Released 2024-07-18

### Fixes

* Fix more metrics logic


## 0.7.4

Released 2024-07-18

### Fixes

* Fix metrics logic


## 0.7.3

Released 2024-07-18

### Fixes

* [Add free capacity to Parking Site metrics, better labels](https://github.com/ParkenDD/park-api-v3/pull/177)


## 0.7.2

Released 2024-07-18

### Fixes

* [Add names to Parking Site metrics](https://github.com/ParkenDD/park-api-v3/pull/176)


## 0.7.1

Released 2024-07-13

### Fixes

* [ParkAPI Sources: Fix Herrenberg base class to fix realtime updates](https://github.com/ParkenDD/parkapi-sources-v3/pull/73)


## Version 0.7.0

Released 2024-07-13

### Features

* [ParkAPI Sources: Add Herrenberg converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/71)
* [ParkAPI Sources: Add APCOA converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/72)


## Version 0.6.3

Released 2024-06-19

### Fixes

* [set karlsruhe to realtime](https://github.com/ParkenDD/parkapi-sources-v3/pull/65)


## Version 0.6.2

Released 2024-06-18

### Fixes

* [Add ACTIVE status to P+M BW Converter](https://github.com/ParkenDD/parkapi-sources-v3/pull/64)


## Version 0.6.1

Released 2024-06-18

### Fixes

* [ParkAPI Sources: Renames and extends P+M BW Converter with static data](https://github.com/ParkenDD/parkapi-sources-v3/pull/63)


## Version 0.6.0

Released 2024-06-14

### Features

* [Multiple new converters at ParkAPI Sources 0.5.0](https://github.com/ParkenDD/parkapi-sources-v3/blob/main/CHANGELOG.md#050)

### Fixes

* [Fixes calculating geo-distance at matching service](https://github.com/ParkenDD/park-api-v3/pull/162)
* [Multiple fixes at ParkAPI Sources 0.5.0](https://github.com/ParkenDD/parkapi-sources-v3/blob/main/CHANGELOG.md#050)

### Maintenance

* Replace black by ruff formatter
* Dependency updates


## Version 0.5.1

Released 2024-06-04

### Fixes

* [Fixes an issue with wrong koordinates at Karlsruhe](https://github.com/ParkenDD/parkapi-sources-v3/pull/48)
* [Fixes an issue with Bahn data without capacity](https://github.com/ParkenDD/parkapi-sources-v3/pull/49)
* [Better usability of the get-new-duplicates script](https://github.com/ParkenDD/park-api-v3/pull/155)


## Version 0.5.0

Released 2024-05-30

### Features

* Deletes ParkingSites if they don't exist in the latest pull / push
* Several Improvements for Duplicate Matching Service:
  * Don't offer ParkingSites with different purposes as duplicates
  * Don't offer ParkingSites from the same source as duplicates as this is an data source issue
  * Add several fields at the duplicate JSON / CSV output
  * Add header line to duplicate CSVs
  * Give the ability to set the radius from client side


### Fixes

* Add missing fields to OpenAPI documentation


## Version 0.4.3

Released 2024-05-29

### Fixes

* Version updates in dependencies, especially a lat-lon bugfix in parkapi-sources


## Version 0.4.2

Released 2024-05-28

### Fixes

* Fixes issue in database migration downgrade leading to database not matching the model
* Catches and logs an issue with invalid data at duplicate distance calculation


## Version 0.4.1

Released 2024-05-16

### Fixes

* Issue in database migration leading to database not matching the model


## Version 0.4.0

Released 2024-05-16

### Features

* [New ParkAPI sources](https://github.com/ParkenDD/parkapi-sources-v3/blob/main/CHANGELOG.md#040)
* [New experimental ParkAPI source RadVIS](https://github.com/ParkenDD/parkapi-sources-v3/blob/main/CHANGELOG.md#040)
* [Experimental duplicate matching](https://github.com/ParkenDD/park-api-v3/pull/144),
  additional information [at README](https://github.com/ParkenDD/park-api-v3?tab=readme-ov-file#flag-duplicates-via-command-line-interface)
* Data model extension at `ParkingSite.type` (new enum values), `ParkingSite.tags` (generic tag system) and `ParkingSite.photo_url` (photos)

### Fixes

* [Some converter fixes from ParkAPI sources project](https://github.com/ParkenDD/parkapi-sources-v3/blob/main/CHANGELOG.md#040)


### Fixes and Maintenance

* Dependency updates


## Version 0.3.0

Released 2024-05-08

### Features

* Parking-Site endpoints now support optional cursor-pagination


## Version 0.2.0

Released 2024-05-03

### Features

* [New ParkAPI sources](https://github.com/ParkenDD/parkapi-sources-v3/blob/main/CHANGELOG.md#030)
* [Normalizes radius search](https://github.com/ParkenDD/park-api-v3/pull/133)

### Fixes and Maintenance

* [Fixes OpenAPI response schema at generic parking site endpoints](https://github.com/ParkenDD/park-api-v3/pull/135)
* Dependency updates


## Version 0.1.1

Released 2024-04-21

### Fixes

* Update dependencies, include fixing CVE-2024-1135 at gunicorn
* Fix issue with heartbeat and new python module approach


## Version 0.1.0

Released 2024-04-21

First release with SemVer versioning. Included refactored ParkAPI Sources, now
[based on Python module instead of Git Submodules](https://pypi.org/project/parkapi-sources/), and bike parking
support. Includes a data model change, therefore a database migration is required.
