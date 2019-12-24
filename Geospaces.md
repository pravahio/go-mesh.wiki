## GTFS-Realtime [*VehiclePosition*]

Channel: `/PublicBus`

| GEOSPACE | Country | City | Description |
|----------|---------|------|-------------|
|`/in/delhi` |India    | Delhi|  |
| `/in/mp/indore` | India | Indore | |
| `/in/karnataka/mysore` | India | Mysore | |
|||||
|`/us/oregon/portland` | US | Portland ||
|`/us/kentucky/louisville` | US | Louisville ||
|`/us/massachusetts/bostonMetro` | US | Massachusetts ||
|`/us/california/contraCostaCounty` | US | California ||
|`/us/connecticut` | US | Connecticut ||
|`/us/mta` | US | Metropolitan Transportation Authority ||
|||||
|`/aus/nsw` | Australia | New South Wales ||
|`/aus/victoria/kingston` | Australia | Kingston ||

Output: `FeedMessage` with `VehiclePosition` as defined in [GTFS-Realtime](https://github.com/google/transit/blob/master/gtfs-realtime/proto/gtfs-realtime.proto) format.


## Air Quality

Channel: `/AirQuality`

| GEOSPACE | Country | Region | Description |
|----------|---------|------|-------------|
|`/in/ncr` |India    | NCR|  |

Output: `FeedMessage` as defined in [Air Quality Standard](https://github.com/pravahio/mesh-air-quality/blob/master/air-quality.proto) format.

Example: [Readme](https://github.com/pravahio/mesh-air-quality/blob/master/README.md)