This standard helps in collecting static and real-time data from the hospitals. One can use it to collect data points like `Details`, `Infrastructure`, `Staff` and `Equipment` of a hospital.

Data standard can also be found here: [/HospitalCapacity](https://github.com/pravahio/protocols/blob/covid/protocols/health/HospitalCapacity.proto)

```proto
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

syntax = "proto3";

package health_hospital_capacity;

import "FeedHeader.proto";

option java_package = "io.pravah.health.hospital_capacity";

message FeedMessage {
    // Metadata
    FeedHeader header = 1;

    repeated Hospital hospitals = 2;
}

message Hospital {
    Details details = 1;
    Infrastructure infrastructure = 2;
    Staff staff = 3;
    repeated Equipment equipments = 4;
}

message Details {
    enum Ownership {
        UNKNOWN = 0;
        PUBLIC = 1;
        PRIVATE = 2;
    }
    enum Speciality {
        GENERAL = 0;
        MATERNITY = 1;
        COVID = 4;
        // More can be added.
    }
    string uuid = 1;
    string name = 2;
    Location location = 3;
    Ownership ownership = 4;
    Speciality speciality = 5;
}

message Location {
    string address = 1;                         // Complete address string
    float latitude = 2;
    float longitude = 3;
}

message Infrastructure {
    repeated Ward wards = 1;                    // len(icuWards) == # of wards
}

message Ward {
    enum Type {
        UNKNOWN = 0;
        ICU = 1;
        EMERGENCY = 2;
        GENERAL = 3;
        ISOLATION = 4;                          // Same as Quarantine.
    }
    string uuid = 1;                            // Should uniquely identify an ICU across the hospitals.
    repeated Type types = 2;                    // A ward can be ISOLATED and ICU (eg for COVID cases)
    uint32 numberOfBeds = 3;
    uint32 numberOfOccupiedBeds = 4;            // Number of people can be derived assuming one person, one bed.
    uint32 extraBedsRequired = 5;
}

message Staff {
    uint32 totalDoctors = 1;
    uint32 totalNurses = 2;
    uint32 totalSupportStaff = 3;
    uint32 otherStaff = 4;
}

message Equipment {
    enum Type {
        UNKNOWN = 0;
        N95MASK = 1;
        VENTILATOR = 2;
        GLOVES = 3;
        FACE_SHIELD = 4;
    }
    string uuid = 1;
    Type type = 2;
    uint32 quantityTotal = 3;                   
    uint32 quantityInUse = 4;
    uint32 extraQuantityRequired = 5;           // How much extra quantity is required.
    repeated string tags = 6;                   // Tags like sub category of ventilator etc.
}
```

JSON equivalant (with dummy data):

```json
{
  "header": {
    "version": "0.0.1",
    "timestamp": "1586525733",
    "provider": {
      "id": "cd83f190-1571-4e41-bc93-ec9cdb839059",
      "name": "BBMP"
    }
  },
  "hospitals": [
    {
      "details": {
        "uuid": "28f52152-1fb6-4ffe-851c-77d4c8b063be",
        "name": "Victoria Hospital",
        "location": {
          "address": "Fort Rd, near City Market, New Tharagupet, Bengaluru, Karnataka 560002",
          "latitude": 12.963576316833496,
          "longitude": 77.57369995117188
        },
        "ownership": "PUBLIC",
        "speciality": "COVID"
      },
      "infrastructure": {
        "wards": [
          {
            "uuid": "d50774c8-de9d-4638-9c73-66fd1b0953f3",
            "types": [
              "ISOLATION",
              "ICU"
            ],
            "numberOfBeds": 25,
            "numberOfOccupiedBeds": 25,
            "extraBedsRequired": 10
          }
        ]
      },
      "staff": {
        "totalDoctors": 80,
        "totalNurses": 200,
        "totalSupportStaff": 400,
        "otherStaff": 50
      },
      "equipments": [
        {
          "uuid": "a4ec326f-e591-40bf-974f-f287bbdc6fa8",
          "type": "N95MASK",
          "quantityTotal": 300,
          "quantityInUse": 120,
          "extraQuantityRequired": 100,
          "tags": [
            "doctors",
            "icu"
          ]
        },
        {
          "uuid": "c179ea6e-3d99-4e51-820c-aca78b8f473d",
          "type": "VENTILATOR",
          "quantityTotal": 30,
          "quantityInUse": 30,
          "extraQuantityRequired": 90,
          "tags": [
            "icu",
            "more needed"
          ]
        },
        {
          "uuid": "579c99eb-2be6-4f2a-93bb-057bfc606c3f",
          "type": "FACE_SHIELD",
          "quantityTotal": 300,
          "quantityInUse": 300,
          "extraQuantityRequired": 200,
          "tags": [
            "icu"
          ]
        }
      ]
    }
  ]
}
```