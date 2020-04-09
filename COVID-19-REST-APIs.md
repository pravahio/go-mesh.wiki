Getting COVID-19 data through REST API

**Using the REST APIs directly:** [Use this guide](https://github.com/pravahio/go-mesh/wiki/COVID-19-REST-APIs)

### 1. Request an Access Token

```
Request:
POST https://auth.pravah.io:5000/token
BODY: {
	"authentication_token": <PRAVAH_API_KEY>
} 

Response:
{
  "token": <ACCESS_TOKEN>
}
```

**Note:** Generated `authentication_token` is valid for an hour so it can be used multiple times to fetch the data before it expires.

### 2. Get the latest data

```
Request:
POST api.datalake.pravah.io:4000/latest
BODY: {
	"channel": "/Covid19District",
	"access_token": <ACCESS_TOKEN>
}

Response: {
    "geospace": "/in",
    "item": {
        "countries": [
            {
                "states": [...],
                "code": "IN",
                "stats": {
                    "totalPositiveCases": 5734,
                    "activePositiveCases": 5095,
                    "curedCases": 472,
                    "deathCases": 166,
                    "otherCases": 1
                }
            }
        ],
        "header": {
            "timestamp": "1586400583",
            "provider": {
                "name": "scrapper"
            },
            "version": "0.0.1"
        }
    },
    "_id": {
        "$oid": "5e8e8d470bebaa8250db9142"
    }
}
```

### 2. Query the data

```
Request:
POST api.datalake.pravah.io:4000/get
BODY: {
	"channel": "/Covid19District",
	"access_token": <ACCESS_TOKEN>,
        "past_days": 10
}

Response: []
```

**Query Arguments**
```json
{
  "past_days": 10,
  "past_hours": 1,
  "past_minutes": 1,
  "past_seconds": 1
}
```