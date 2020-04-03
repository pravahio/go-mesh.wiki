# Getting real-time and historical district level COVID-19 data for India

The data follows [/Covid19District](https://github.com/pravahio/protocols/blob/covid/protocols/health/Covid19District.proto) data sharing standard. Go through the data format to know more about the data points that are available. **Patient data is not available**

JSON map for state code to name can be found [here](https://gist.github.com/upperwal/fbc4f898fed9c34c5df869066d63b313).


Free API Key: `1cDpdkE2Qvq26OvUAxkXswmHcXEPUBS6Wcig6ERQvPrQ`

## Getting historical data
```py
# Historical data

# Setting up
# pip3 install pravah

import pravah

p = pravah.Pravah(
    channel='/Covid19District', 
    auth_token='<PRAVAH_API_KEY>'
)

cur = p.get_historical_data(past_hours=20)
for i in cur:
    print(i)
```

## Getting real-time data from REST API
```py
# Real-time using REST API

import pravah

p = pravah.Pravah(
    channel='/Covid19District', 
    auth_token='<PRAVAH_API_KEY>'
)

data = p.latest()
print(data)
```

## Getting a stream of real-time data using Pub-Sub
Data is broadcasted as soon as it becomes available.
```py
# Real-time data with a stream (Pub-Sub)

import pravah

p = pravah.Pravah(
    channel='/Covid19District', 
    auth_token='<PRAVAH_API_KEY>'
)

feed = p.subscribe('/in')

for m, c in feed:
    # m is a `FeedMessage` instance as given in c
    # c is the channel name which currently is `/in/ncr`
    print(m.header)
    print(m.countries[0])
```

## Example Data
```json
{
    "_id": {
        "$oid": "5e8220db0bebaa8250db912f"
    },
    "geospace": "/in",
    "item": {
        "header": {
            "version": "0.0.1",
            "timestamp": "1585586394",
            "provider": {
                "name": "scrapper"
            }
        },
        "countries": [
            {
                "states": [
                    {
                        "code": "IN-AN",
                        "stats": {
                            "totalPositiveCases": 9,
                            "activePositiveCases": 9
                        },
                        "districts": [
                            {
                                "code": "South Andaman",
                                "stats": {
                                    "activePositiveCases": 9
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-AP",
                        "stats": {
                            "totalPositiveCases": 19,
                            "activePositiveCases": 18,
                            "curedCases": 1
                        },
                        "districts": [
                            {
                                "code": "Chitoor",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 2
                                },
                                "code": "East Godavari"
                            },
                            {
                                "code": "Guntur",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Krishna",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Nellore",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Prakasam",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Vizag",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-BR",
                        "stats": {
                            "totalPositiveCases": 11,
                            "activePositiveCases": 10,
                            "deathCases": 1
                        },
                        "districts": [
                            {
                                "code": "Munger",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Siwan",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Patna",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "Nalanda",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-CH",
                        "stats": {
                            "totalPositiveCases": 8,
                            "activePositiveCases": 8
                        },
                        "districts": [
                            {
                                "code": "Chandigarh",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-CT",
                        "stats": {
                            "totalPositiveCases": 7,
                            "activePositiveCases": 7
                        },
                        "districts": [
                            {
                                "code": "Raipur",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Rajnandgaon"
                            },
                            {
                                "code": "Durg",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Bilaspur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-DL",
                        "stats": {
                            "totalPositiveCases": 53,
                            "activePositiveCases": 45,
                            "curedCases": 6,
                            "deathCases": 2
                        },
                        "districts": [
                            {
                                "code": "Central",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "East Delhi",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            },
                            {
                                "code": "North Delhi",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "North East",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            },
                            {
                                "code": "North West",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            },
                            {
                                "code": "South Delhi",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "South West",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "West Delhi",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-GA",
                        "stats": {
                            "totalPositiveCases": 5,
                            "activePositiveCases": 5
                        },
                        "districts": [
                            {
                                "stats": {
                                    "activePositiveCases": 3
                                },
                                "code": "unknown"
                            }
                        ]
                    },
                    {
                        "code": "IN-GJ",
                        "stats": {
                            "totalPositiveCases": 58,
                            "activePositiveCases": 52,
                            "curedCases": 1,
                            "deathCases": 5
                        },
                        "districts": [
                            {
                                "code": "Ahmedabad",
                                "stats": {
                                    "activePositiveCases": 18
                                }
                            },
                            {
                                "code": "Gandhinagar",
                                "stats": {
                                    "activePositiveCases": 9
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Kutch"
                            },
                            {
                                "code": "Rajkot",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "Mehsana",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Surat",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Vadodara",
                                "stats": {
                                    "activePositiveCases": 9
                                }
                            },
                            {
                                "code": "Bhavnagar",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-HR",
                        "stats": {
                            "totalPositiveCases": 33,
                            "activePositiveCases": 16,
                            "curedCases": 17
                        },
                        "districts": [
                            {
                                "code": "Faridabad",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Gurugram",
                                "stats": {
                                    "activePositiveCases": 24
                                }
                            },
                            {
                                "code": "Palwal",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Panchkula",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Panipat",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "Sonipat",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-HP",
                        "stats": {
                            "totalPositiveCases": 3,
                            "activePositiveCases": 2,
                            "deathCases": 1
                        },
                        "districts": [
                            {
                                "code": "Kangra",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-JK",
                        "stats": {
                            "totalPositiveCases": 31,
                            "activePositiveCases": 28,
                            "curedCases": 1,
                            "deathCases": 2
                        },
                        "districts": [
                            {
                                "code": "Jammu",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Rajauri",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Udhampur",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Srinagar",
                                "stats": {
                                    "activePositiveCases": 12
                                }
                            },
                            {
                                "code": "Bandipora",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "Budgam",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Pulwama",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "stats": {
                            "curedCases": 5,
                            "deathCases": 3,
                            "totalPositiveCases": 80,
                            "activePositiveCases": 72
                        },
                        "districts": [
                            {
                                "stats": {
                                    "activePositiveCases": 26
                                },
                                "code": "Bbmp"
                            },
                            {
                                "code": "Bengaluru Urban",
                                "stats": {
                                    "activePositiveCases": 17
                                }
                            },
                            {
                                "code": "Chikkaballapura",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Dakshin Kannada",
                                "stats": {
                                    "activePositiveCases": 7
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Dharwad"
                            },
                            {
                                "code": "Kalaburgi",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Kodagu",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Mysore",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Tumkuru"
                            },
                            {
                                "code": "Udupi",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Uttar Kannada",
                                "stats": {
                                    "activePositiveCases": 7
                                }
                            },
                            {
                                "code": "Davangere",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            }
                        ],
                        "code": "IN-KA"
                    },
                    {
                        "code": "IN-KL",
                        "stats": {
                            "totalPositiveCases": 194,
                            "activePositiveCases": 174,
                            "curedCases": 19,
                            "deathCases": 1
                        },
                        "districts": [
                            {
                                "code": "Alappuzha",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Ernakulam",
                                "stats": {
                                    "activePositiveCases": 19
                                }
                            },
                            {
                                "code": "Idukki",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Kannur",
                                "stats": {
                                    "activePositiveCases": 27
                                }
                            },
                            {
                                "code": "Kasargod",
                                "stats": {
                                    "activePositiveCases": 78
                                }
                            },
                            {
                                "code": "Kottayam",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Kozhikode",
                                "stats": {
                                    "activePositiveCases": 9
                                }
                            },
                            {
                                "code": "Palakkad",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "Pathanamthitta",
                                "stats": {
                                    "activePositiveCases": 10
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Wayanad"
                            },
                            {
                                "code": "Thiruvanthpuram",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "Mallapuram",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "Thrissur",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Kollam",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            }
                        ]
                    },
                    {
                        "districts": [
                            {
                                "code": "Kargil",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Leh",
                                "stats": {
                                    "activePositiveCases": 11
                                }
                            }
                        ],
                        "code": "IN-LA",
                        "stats": {
                            "totalPositiveCases": 13,
                            "activePositiveCases": 10,
                            "curedCases": 3
                        }
                    },
                    {
                        "code": "IN-MP",
                        "stats": {
                            "deathCases": 2,
                            "totalPositiveCases": 33,
                            "activePositiveCases": 31
                        },
                        "districts": [
                            {
                                "code": "Bhopal",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Gwalior",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Indore",
                                "stats": {
                                    "activePositiveCases": 10
                                }
                            },
                            {
                                "code": "Shivpuri",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Ujjain",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 8
                                },
                                "code": "Jabalpur"
                            },
                            {
                                "code": "unknown",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            }
                        ]
                    },
                    {
                        "stats": {
                            "totalPositiveCases": 193,
                            "activePositiveCases": 160,
                            "curedCases": 25,
                            "deathCases": 8
                        },
                        "districts": [
                            {
                                "stats": {
                                    "activePositiveCases": 3
                                },
                                "code": "Ahmednagar"
                            },
                            {
                                "code": "Aurangabad",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Mumbai",
                                "stats": {
                                    "activePositiveCases": 81
                                }
                            },
                            {
                                "code": "Gondia",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 12
                                },
                                "code": "Nagpur"
                            },
                            {
                                "code": "Kolhapur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Palghar",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Pune",
                                "stats": {
                                    "activePositiveCases": 31
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Raigad"
                            },
                            {
                                "code": "Ratnagiri",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Sangli",
                                "stats": {
                                    "activePositiveCases": 24
                                }
                            },
                            {
                                "code": "Satara",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Sindhudurg",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Thane",
                                "stats": {
                                    "activePositiveCases": 16
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 4
                                },
                                "code": "Yavatmal"
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 5
                                },
                                "code": "unknown"
                            }
                        ],
                        "code": "IN-MH"
                    },
                    {
                        "code": "IN-MN",
                        "stats": {
                            "totalPositiveCases": 1,
                            "activePositiveCases": 1
                        },
                        "districts": [
                            {
                                "code": "Imphal West",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "districts": [
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Aizwal (W)"
                            }
                        ],
                        "code": "IN-MZ",
                        "stats": {
                            "activePositiveCases": 1,
                            "totalPositiveCases": 1
                        }
                    },
                    {
                        "code": "IN-OR",
                        "stats": {
                            "totalPositiveCases": 3,
                            "activePositiveCases": 3
                        },
                        "districts": [
                            {
                                "code": "Khurda",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-PY",
                        "stats": {
                            "totalPositiveCases": 1,
                            "activePositiveCases": 1
                        },
                        "districts": [
                            {
                                "code": "Mahe",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "stats": {
                            "activePositiveCases": 36,
                            "curedCases": 1,
                            "deathCases": 1,
                            "totalPositiveCases": 38
                        },
                        "districts": [
                            {
                                "code": "Amritsar",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Hoshiarpur",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Jalandhar",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            },
                            {
                                "code": "Ludhiana",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Nawanshahr"
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 6
                                },
                                "code": "Sas Nagar"
                            },
                            {
                                "code": "Sbs Nagar",
                                "stats": {
                                    "activePositiveCases": 18
                                }
                            }
                        ],
                        "code": "IN-PB"
                    },
                    {
                        "code": "IN-RJ",
                        "stats": {
                            "totalPositiveCases": 57,
                            "activePositiveCases": 54,
                            "curedCases": 3
                        },
                        "districts": [
                            {
                                "code": "Bhilwara",
                                "stats": {
                                    "activePositiveCases": 22
                                }
                            },
                            {
                                "code": "Jaipur",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "Jhunjhunu",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Jodhpur",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Pali",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Dungarpur",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Ajmer",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Pratapgarh",
                                "stats": {
                                    "activePositiveCases": 2
                                }
                            },
                            {
                                "code": "Sikar",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Churu",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "unknown",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            }
                        ]
                    },
                    {
                        "stats": {
                            "totalPositiveCases": 50,
                            "activePositiveCases": 45,
                            "curedCases": 4,
                            "deathCases": 1
                        },
                        "districts": [
                            {
                                "code": "Ariyalur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Chennai",
                                "stats": {
                                    "activePositiveCases": 18
                                }
                            },
                            {
                                "code": "Coimbatoor",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Erode",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            },
                            {
                                "code": "Kanchipurum",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Madurai",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "Salem",
                                "stats": {
                                    "activePositiveCases": 6
                                }
                            },
                            {
                                "code": "Thanjavur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Tiruneveli",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Tirupur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Trichy",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 2
                                },
                                "code": "Vellore"
                            }
                        ],
                        "code": "IN-TN"
                    },
                    {
                        "code": "IN-TG",
                        "stats": {
                            "deathCases": 1,
                            "totalPositiveCases": 69,
                            "activePositiveCases": 67,
                            "curedCases": 1
                        },
                        "districts": [
                            {
                                "code": "Bhadradri Kothagudam",
                                "stats": {
                                    "activePositiveCases": 4
                                }
                            },
                            {
                                "code": "Hyderabad",
                                "stats": {
                                    "activePositiveCases": 27
                                }
                            },
                            {
                                "code": "Karimnagar",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Madchal",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Mahboobnagar",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Medchal",
                                "stats": {
                                    "activePositiveCases": 3
                                }
                            },
                            {
                                "code": "Ranga Reddy",
                                "stats": {
                                    "activePositiveCases": 7
                                }
                            },
                            {
                                "code": "Warangal (U)",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "unknown",
                                "stats": {
                                    "activePositiveCases": 21
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-UP",
                        "stats": {
                            "totalPositiveCases": 75,
                            "activePositiveCases": 64,
                            "curedCases": 11
                        },
                        "districts": [
                            {
                                "code": "Agra",
                                "stats": {
                                    "activePositiveCases": 10
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 22
                                },
                                "code": "Gb Nagar"
                            },
                            {
                                "code": "Ghaziabad",
                                "stats": {
                                    "activePositiveCases": 5
                                }
                            },
                            {
                                "code": "Jaunpur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Kanpur",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Lakhimpur Kheri",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Lucknow",
                                "stats": {
                                    "activePositiveCases": 8
                                }
                            },
                            {
                                "code": "Moradabd",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 2
                                },
                                "code": "Philibhit"
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Shamli"
                            },
                            {
                                "stats": {
                                    "activePositiveCases": 1
                                },
                                "code": "Bagpat"
                            },
                            {
                                "code": "Meerut",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "Varanasi",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    },
                    {
                        "code": "IN-UT",
                        "stats": {
                            "totalPositiveCases": 7,
                            "activePositiveCases": 5,
                            "curedCases": 2
                        },
                        "districts": [
                            {
                                "stats": {
                                    "activePositiveCases": 4
                                },
                                "code": "Dehradun"
                            },
                            {
                                "code": "Pauri Garhwal",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            },
                            {
                                "code": "unknown",
                                "stats": {
                                    "activePositiveCases": 1
                                }
                            }
                        ]
                    }
                ],
                "code": "IN",
                "stats": {
                    "activePositiveCases": 942,
                    "curedCases": 99,
                    "deathCases": 29,
                    "otherCases": 1,
                    "totalPositiveCases": 1071
                }
            }
        ]
    }
}
```
