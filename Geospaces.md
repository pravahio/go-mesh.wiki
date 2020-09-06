## Public Bus Locations

Channel: `/PublicBus`

| GEOSPACE | Country | City | Description |
|----------|---------|------|-------------|
|`/in/delhi` |India    | Delhi|  |
| `/in/mp/indore` | India | Indore | |
| `/in/karnataka/mysore` | India | Mysore | |
|||||
|`/in/maharastra/pune`|India|Pune||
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

## Covid19 Cases in India
Data Standard: [Covid19District.proto](https://github.com/pravahio/protocols/blob/master/protocols/health/Covid19District.proto)

[Sample data and example code](https://github.com/pravahio/go-mesh/wiki/COVID19-API)

Channel: `/Covid19District`

| GEOSPACE | Country | City | Description |
|----------|---------|------|-------------|
|`/in` |India    | | Aggregated data from India and all the states along with data from some districts |

## Hospital Infra Dataset
Data Standard: [HospitalCapacity.proto](https://github.com/pravahio/protocols/blob/master/protocols/health/HospitalCapacity.proto)

Channel: `/HospitalCapacity`

| GEOSPACE | Country | City | Description |
|----------|---------|------|-------------|
|`/in/delhi` |India    | Delhi |  |


## Air Quality

Channel: `/AirQuality`

| GEOSPACE | Country | Region | Description |
|----------|---------|------|-------------|
|`/in/ncr` |India    | NCR|  |

Output: `FeedMessage` as defined in [Air Quality Standard](https://github.com/pravahio/mesh-air-quality/blob/master/air-quality.proto) format.

Example: [Readme](https://github.com/pravahio/mesh-air-quality/blob/master/README.md)


## Solar Power Production

Channel: `/SolarPowerProduction`

| GEOSPACE | Country | Region | Description |
|----------|---------|------|-------------|
|`/in/delhi` |India    | Delhi|  |

Output: `FeedMessage` as defined in [Solar Power Standard](https://github.com/pravahio/mesh-solar-production/blob/master/solar-production.proto) format.

Example: [Subscriber](https://github.com/pravahio/mesh-solar-production/blob/master/py/example_subscriber.py) and [Publisher](https://github.com/pravahio/mesh-solar-production/blob/master/py/example_publish.py)


## Airlines Departure Data

Channel: `/FlightData`

| GEOSPACE | Country | Region | Description |
|----------|---------|------|-------------|
| `/in`    | India   | All of India | |
| `/in/agartala` | India | Agartala |  | 
| `/in/agra` | India | Agra |  | 
| `/in/ahmedabad` | India |  |  | 
| `/in/aizwal` | India |  |  | 
| `/in/akola` | India |  |  | 
| `/in/allahabad` | India |  |  | 
| `/in/amritsar` | India |  |  | 
| `/in/aurangabad` | India |  |  | 
| `/in/bagdogra` | India |  |  | 
| `/in/balurghat` | India |  |  | 
| `/in/belgaum` | India |  |  | 
| `/in/bengaluru` | India |  |  | 
| `/in/bhavnagar` | India |  |  | 
| `/in/bhopal` | India |  |  | 
| `/in/bhubaneswar` | India |  |  | 
| `/in/bilaspur` | India |  |  | 
| `/in/calicut` | India |  |  | 
| `/in/chandigarh` | India |  |  | 
| `/in/chennai` | India |  |  | 
| `/in/coimbatore` | India |  |  | 
| `/in/coochbehar` | India |  |  | 
| `/in/dehradun` | India |  |  | 
| `/in/delhi` | India |  |  | 
| `/in/dibrugarh` | India |  |  | 
| `/in/dimapur` | India |  |  | 
| `/in/gaya` | India |  |  | 
| `/in/goa` | India |  |  | 
| `/in/guwahati` | India |  |  | 
| `/in/gwalior` | India |  |  | 
| `/in/hubli` | India |  |  | 
| `/in/hyderabad` | India |  |  | 
| `/in/imphal` | India |  |  | 
| `/in/indore` | India |  |  | 
| `/in/jabalpur` | India |  |  | 
| `/in/jaipur` | India |  |  | 
| `/in/jammu` | India |  |  | 
| `/in/jodhpur` | India |  |  | 
| `/in/jorhat` | India |  |  | 
| `/in/kadapa` | India |  |  | 
| `/in/kailashahar` | India |  |  | 
| `/in/kamalpur` | India |  |  | 
| `/in/kandla` | India |  |  | 
| `/in/kanpur` | India |  |  | 
| `/in/keshod` | India |  |  | 
| `/in/khajuraho` | India |  |  | 
| `/in/khowai` | India |  |  | 
| `/in/kochi` | India |  |  | 
| `/in/kolhapur` | India |  |  | 
| `/in/kolkata` | India |  |  | 
| `/in/kota` | India |  |  | 
| `/in/kullu` | India |  |  | 
| `/in/leh` | India |  |  | 
| `/in/lilabari` | India |  |  | 
| `/in/lucknow` | India |  |  | 
| `/in/ludhiana` | India |  |  | 
| `/in/madurai` | India |  |  | 
| `/in/malda` | India |  |  | 
| `/in/mangalore` | India |  |  | 
| `/in/mumbai` | India |  |  | 
| `/in/muzzafarpur` | India |  |  | 
| `/in/mysore` | India |  |  | 
| `/in/nagpur` | India |  |  | 
| `/in/pantnagar` | India |  |  | 
| `/in/patna` | India |  |  | 
| `/in/pondicherry` | India |  |  | 
| `/in/porbandar` | India |  |  | 
| `/in/portblair` | India |  |  | 
| `/in/pune` | India |  |  | 
| `/in/raipur` | India |  |  | 
| `/in/rajahmundry` | India |  |  | 
| `/in/rajkot` | India |  |  | 
| `/in/ranchi` | India |  |  | 
| `/in/rupsi` | India |  |  | 
| `/in/salem` | India |  |  | 
| `/in/satna` | India |  |  | 
| `/in/shillong` | India |  |  | 
| `/in/shimla` | India |  |  | 
| `/in/sholapur` | India |  |  | 
| `/in/silchar` | India |  |  | 
| `/in/srinagar` | India |  |  | 
| `/in/surat` | India |  |  | 
| `/in/tanjavur` | India |  |  | 
| `/in/tezpur` | India |  |  | 
| `/in/tezu` | India |  |  | 
| `/in/thiruvananthapuram` | India |  |  | 
| `/in/tiruchirappalli` | India |  |  | 
| `/in/tirupati` | India |  |  | 
| `/in/tuticorin` | India |  |  | 
| `/in/udaipur` | India |  |  | 
| `/in/vadodara` | India |  |  | 
| `/in/varanasi` | India |  |  | 
| `/in/vijayawada` | India |  |  | 
| `/in/visakhapatnam` | India |  |  | 
| `/in/warangal` | India |  |  | 

Output: `FeedMessage` as defined in Flight Data.
**Note: ** *Data ingress frequency varies geospace to geospace. Ex: You might get data in every 15 sec from Delhi airport but every one hour from Tezpur*