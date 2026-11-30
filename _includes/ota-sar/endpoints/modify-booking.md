{% capture sar_document %}
## Modify booking

Supported modification types:

| Operation             | Type | Description                                                                                                                                                                  |
|-----------------------|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cancel passenger      | 2    | Cancels individual passenger. See also [Cancel booking]({{ sar_profile.documentation_root }}/endpoints/cancel_booking.html#full-booking-cancellation)                                                                                             |
| Change passenger name | 3    | Updates a passenger name, with additional restrictions after payment. |
| Change passenger info | 40   | Changes other passenger information other than name.                                                                                                                         |
| Other                 | 5    | Other modifications such as special services and seats.                                                                                                                      |
| Split booking         | 6    | Moves passenger or segment into a new booking.                                                                                                                               |
| Cancel segment        | 10   | Cancels individual segment. See also [Cancel booking]({{ sar_profile.documentation_root }}/endpoints/cancel_booking.html#full-booking-cancellation)                                                                                               |

To update contact details using modification type `40`, include the updated `CTC` contact and an existing passenger entry in `airBookModifyRQ.travelerInfo.airTraveler`. The passenger details can remain unchanged.

### Request Parameters

| Parameter  | Type    | Description        | Example                  |
|------------|---------|--------------------|--------------------------|
| x-api-key  | Header  | Access Token       | [Access token]({{ sar_profile.documentation_root }}/OTA_API_SAR.html#api-key) |
| local-name | Header  | Custom HTTP header | OTA_AirBookModifyRQ      |
| agentId    | Payload | Custom HTTP header | ota                      |
| agencyId   | Payload | Custom HTTP header | ota                      |

#### Request

```
curl -X POST \
    {base_url} \
    -H 'x-api-key: {api-key}' \
    -H 'local-name: {local_name}' \
```

### Change passenger name

Use type `3` with the original passenger reference (RPH). Before payment, an existing name can be updated subject to booking validation. After payment, only an unnamed group passenger’s placeholder can be replaced with their actual name. Submit the update before the booking’s `updateTravellersTimeLimit`.

#### Change Passenger in One Way Booking

<details>
  <summary>Request Payload</summary>
  <pre>
    {
      "version": "2.001",
      "pos": {
        "source": [
          {
            "bookingChannel": {
              "type": "OTA"
            },
            "isoCurrency": "SAR",
            "requestorID": {
              "type": "5",
              "id": "<ins>agentId</ins>",
              "name": "<ins>agencyId</ins>"
              "location": "CPH"
            }
          }
        ]
      },
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "TEST QA"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330007692",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330007693",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330007694",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330007695",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330007696",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "N6G2NW",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "C83EEA626",
            "flightRefNumberRPHList": []
          }
        ],
        "offer": {
          "summary": [],
          "priced": [
            {
              "shortDescription": [],
              "longDescription": [],
              "originDestination": [],
              "otherServices": [],
              "restriction": [],
              "termsAndConditions": [],
              "commission": [],
              "multimedia": [],
              "bookingReferenceID": [],
              "id": "1385505",
              "tpaExtensions": {
                "orderInfo": {
                  "action": "CREATE_BOOKING",
                  "currencyCode": "SAR",
                  "direction": "PAYMENT",
                  "orderType": "BOOKING",
                  "status": "PAID",
                  "totalAmount": "97.75"
                }
              }
            }
          ],
          "purchased": []
        },
        "createDateTime": "2024-03-15T10:13:19.700Z",
        "emdinfo": []
      },
      "airBookModifyRQ": {
        "modificationType": "3",
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "KITTY"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "123456"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [
                {
                  "bldgRoom": [],
                  "addressLine": [],
                  "cityName": "Makkha",
                  "countryName": {
                    "code": "SA"
                  }
                }
              ],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "birthDate": "1979-01-01",
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "PETER"
                ],
                "middleName": [
                  "PAXXXX"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1979-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Male"
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "middleName": [
                  "RPAXXXX"
                ],
                "givenName": [
                  "ROSE"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1979-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Male"
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "SANDRA"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1999-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Female"
            },
            {
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "OKAN"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1999-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "NADIA"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1999-01-15"
                }
              ],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            }
          ]
        }
      }
    }
  </pre>
</details>
<details>
  <summary>Response Payload</summary>
  <pre>
    {
      "success": {},
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "KITTY"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "123456"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [
                {
                  "bldgRoom": [],
                  "addressLine": [],
                  "cityName": "Makkha",
                  "countryName": {
                    "code": "SA"
                  }
                }
              ],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "birthDate": "1979-01-01",
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "PETER PAXXXX"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1979-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "ROSE RPAXXXX"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1979-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "SANDRA"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1999-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "OKAN"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1999-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "NADIA"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1999-01-15",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330007692",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330007693",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330007694",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330007695",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330007696",
            "miscTicketingCode": []
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "N6G2NW",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "C83EEA626",
            "flightRefNumberRPHList": []
          }
        ],
        "createDateTime": "2024-03-15T10:13:21.740Z",
        "emdinfo": []
      },
      "version": 2.001
    }
  </pre>
</details>

#### Change Passenger in Round Trip Booking

<details>
  <summary>Request Payload</summary>
  <pre>
    {
      "version": "2.001",
      "pos": {
        "source": [
          {
            "bookingChannel": {
              "type": "OTA"
            },
            "isoCurrency": "SAR",
            "requestorID": {
              "type": "5",
              "id": "<ins>agentId</ins>",
              "name": "<ins>agencyId</ins>"
              "location": "CPH"
            }
          }
        ]
      },
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-04-12T09:00:00.000+03:00",
                    "arrivalDateTime": "2024-04-12T11:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "testEco",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              },
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "DMX"
                    },
                    "arrivalAirport": {
                      "locationCode": "MKX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0141"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-04-12T15:30:00.000+03:00",
                    "arrivalDateTime": "2024-04-12T17:55:00.000+03:00",
                    "rph": "2",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0141",
                    "fareBasisCode": "testEco",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "2"
              }
            ]
          }
        },
        "priceInfo": {
          "itinTotalFare": [
            {
              "baseFare": {
                "currencyCode": "SAR",
                "amount": 2000
              },
              "equivFare": [],
              "taxes": {
                "tax": [
                  {
                    "taxCode": "VAT",
                    "currencyCode": "SAR",
                    "amount": 300
                  }
                ],
                "amount": 300
              },
              "fees": {
                "fee": [
                  {
                    "feeCode": "FE1",
                    "currencyCode": "SAR",
                    "amount": 150
                  },
                  {
                    "feeCode": "VAT",
                    "currencyCode": "SAR",
                    "amount": 22.5
                  },
                  {
                    "feeCode": "VAT_VAT",
                    "currencyCode": "SAR",
                    "amount": 0
                  }
                ],
                "amount": 172.5
              },
              "totalFare": {
                "currencyCode": "SAR",
                "amount": 2472.5
              },
              "fareBaggageAllowance": [],
              "remark": []
            }
          ],
          "fareInfos": {
            "fareInfo": [
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "filingAirline": {
                  "value": "HHR"
                },
                "marketingAirline": [],
                "departureAirport": {
                  "locationCode": "MKX"
                },
                "arrivalAirport": {
                  "locationCode": "DMX"
                },
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "ruleInfo":{
                  "tpaextensions": {
                    "updateTravellersTimeLimit": "2024-04-12T10:20:00Z",
                    "confirmationTimeLimit": "2024-04-12T10:49:00Z",
                    "cancellationTimeLimit": "2024-04-12T08:40:00Z"
                  }
                },
                "rph": "1"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "filingAirline": {
                  "value": "HHR"
                },
                "marketingAirline": [],
                "departureAirport": {
                  "locationCode": "DMX"
                },
                "arrivalAirport": {
                  "locationCode": "MKX"
                },
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "ruleInfo":{
                  "tpaextensions": {
                    "updateTravellersTimeLimit": "2024-04-12T10:20:00Z",
                    "confirmationTimeLimit": "2024-04-12T10:49:00Z",
                    "cancellationTimeLimit": "2024-04-12T08:40:00Z"
                  }
                },
                "rph": "2"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "3"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "4"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "5"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "6"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "7"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "8"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "9"
              },
              {
                "fareReference": [
                  {
                    "value": "testEco"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": [],
                "rph": "10"
              }
            ]
          },
          "ptcfareBreakdowns": {
            "ptcfareBreakdown": [
              {
                "passengerTypeQuantity": {
                  "code": "ADT",
                  "quantity": 5
                },
                "fareBasisCodes": {
                  "fareBasisCode": [
                    {
                      "value": "testEco",
                      "flightSegmentRPH": "1"
                    }
                  ]
                },
                "passengerFare": [
                  {
                    "baseFare": {
                      "currencyCode": "SAR",
                      "amount": 1000
                    },
                    "equivFare": [],
                    "taxes": {
                      "tax": [
                        {
                          "taxCode": "VAT",
                          "taxName": "VAT",
                          "currencyCode": "SAR",
                          "amount": 150
                        }
                      ],
                      "amount": 150
                    },
                    "fees": {
                      "fee": [
                        {
                          "feeCode": "FE1",
                          "currencyCode": "SAR",
                          "amount": 75
                        },
                        {
                          "feeCode": "VAT",
                          "currencyCode": "SAR",
                          "amount": 11.25
                        },
                        {
                          "feeCode": "VAT_VAT",
                          "currencyCode": "SAR",
                          "amount": 0
                        }
                      ],
                      "amount": 86.25
                    },
                    "totalFare": {
                      "currencyCode": "SAR",
                      "amount": 1236.25
                    },
                    "fareBaggageAllowance": [],
                    "remark": []
                  }
                ],
                "travelerRefNumber": [
                  {
                    "rph": "1"
                  },
                  {
                    "rph": "2"
                  },
                  {
                    "rph": "3"
                  },
                  {
                    "rph": "4"
                  },
                  {
                    "rph": "5"
                  }
                ],
                "ticketDesignators": {
                  "ticketDesignator": [
                    {
                      "flightRefRPH": "1"
                    }
                  ]
                },
                "fareInfo": [
                  {
                    "fareReference": [
                      {
                        "value": "testEco",
                        "resBookDesigCode": "Y",
                        "accountCode": "testEco"
                      }
                    ],
                    "marketingAirline": [],
                    "date": [],
                    "fareInfo": [],
                    "city": [],
                    "airport": []
                  }
                ],
                "pricingUnit": [],
                "flightRefNumberRPHList": [
                  "1"
                ]
              },
              {
                "passengerTypeQuantity": {
                  "code": "ADT",
                  "quantity": 5
                },
                "fareBasisCodes": {
                  "fareBasisCode": [
                    {
                      "value": "testEco",
                      "flightSegmentRPH": "2"
                    }
                  ]
                },
                "passengerFare": [
                  {
                    "baseFare": {
                      "currencyCode": "SAR",
                      "amount": 1000
                    },
                    "equivFare": [],
                    "taxes": {
                      "tax": [
                        {
                          "taxCode": "VAT",
                          "taxName": "VAT",
                          "currencyCode": "SAR",
                          "amount": 150
                        }
                      ],
                      "amount": 150
                    },
                    "fees": {
                      "fee": [
                        {
                          "feeCode": "FE1",
                          "currencyCode": "SAR",
                          "amount": 75
                        },
                        {
                          "feeCode": "VAT",
                          "currencyCode": "SAR",
                          "amount": 11.25
                        },
                        {
                          "feeCode": "VAT_VAT",
                          "currencyCode": "SAR",
                          "amount": 0
                        }
                      ],
                      "amount": 86.25
                    },
                    "totalFare": {
                      "currencyCode": "SAR",
                      "amount": 1236.25
                    },
                    "fareBaggageAllowance": [],
                    "remark": []
                  }
                ],
                "travelerRefNumber": [
                  {
                    "rph": "1"
                  },
                  {
                    "rph": "2"
                  },
                  {
                    "rph": "3"
                  },
                  {
                    "rph": "4"
                  },
                  {
                    "rph": "5"
                  }
                ],
                "ticketDesignators": {
                  "ticketDesignator": [
                    {
                      "flightRefRPH": "2"
                    }
                  ]
                },
                "fareInfo": [
                  {
                    "fareReference": [
                      {
                        "value": "testEco",
                        "resBookDesigCode": "Y",
                        "accountCode": "testEco"
                      }
                    ],
                    "marketingAirline": [],
                    "date": [],
                    "fareInfo": [],
                    "city": [],
                    "airport": []
                  }
                ],
                "pricingUnit": [],
                "flightRefNumberRPHList": [
                  "2"
                ]
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "John Junior"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [
                {
                  "bldgRoom": [],
                  "addressLine": [],
                  "cityName": "Makkha",
                  "countryName": {
                    "value": "",
                    "code": "SA"
                  }
                }
              ],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "birthDate": "1979-01-01",
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            },
            {
              "telephone": [],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Unknown",
              "comment": []
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330011359",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330011360",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330011361",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330011362",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330011363",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "O"
                }
              ]
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "9LB26F",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "4EA2FB6AF",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "10F629AE8",
            "flightRefNumberRPHList": []
          }
        ],
        "offer": {
          "summary": [],
          "priced": [
            {
              "shortDescription": [],
              "longDescription": [],
              "originDestination": [],
              "otherServices": [],
              "restriction": [],
              "termsAndConditions": [],
              "commission": [],
              "multimedia": [],
              "bookingReferenceID": [],
              "id": "1393341",
              "tpaExtensions": {
                "orderInfo": {
                  "action": "CREATE_BOOKING",
                  "currencyCode": "SAR",
                  "direction": "PAYMENT",
                  "orderType": "BOOKING",
                  "status": "PAID",
                  "totalAmount": "2472.50"
                }
              }
            }
          ],
          "purchased": []
        },
        "createDateTime": "2024-03-22T08:48:07.022Z",
        "emdinfo": []
      },
      "airBookModifyRQ": {
        "modificationType": "3",
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "KITTY"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "123456"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [
                {
                  "bldgRoom": [],
                  "addressLine": [],
                  "cityName": "Makkha",
                  "countryName": {
                    "code": "SA"
                  }
                }
              ],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "birthDate": "1979-01-01",
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "PETER"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "D0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1979-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Male"
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "ROSE"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "A0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1979-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Male"
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "SANDRA"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "B0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1999-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Female"
            },
            {
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "OKAN"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "C0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1999-01-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "NADIA"
                ],
                "surname": "TEST"
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "document": [
                {
                  "docID": "E0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "expireDate": "2027-12-12",
                  "birthDate": "1999-01-15"
                }
              ],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            }
          ]
        }
      }
    }
  </pre>
</details>
<details>
  <summary>Response Payload</summary>
  <pre>
    {
      "success": {},
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-04-12T09:00:00.000+03:00",
                    "arrivalDateTime": "2024-04-12T11:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "testEco",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              },
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "DMX"
                    },
                    "arrivalAirport": {
                      "locationCode": "MKX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0141"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-04-12T15:30:00.000+03:00",
                    "arrivalDateTime": "2024-04-12T17:55:00.000+03:00",
                    "rph": "2",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0141",
                    "fareBasisCode": "testEco",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "2"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "KITTY"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "123456"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [
                {
                  "bldgRoom": [],
                  "addressLine": [],
                  "cityName": "Makkha",
                  "countryName": {
                    "code": "SA"
                  }
                }
              ],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "birthDate": "1979-01-01",
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "PETER"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "D0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1979-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "ROSE"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "A0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1979-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "SANDRA"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "B0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1999-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "OKAN"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "C0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1999-01-01",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "NADIA"
                ],
                "middleName": [],
                "surname": "TEST",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "671234567"
                }
              ],
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "E0123456789",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1999-01-15",
                  "expireDate": "2027-12-12"
                }
              ],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330011359",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330011360",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330011361",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330011362",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330011363",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330011359",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330011360",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330011361",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330011362",
            "miscTicketingCode": []
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330011363",
            "miscTicketingCode": []
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "9LB26F",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "4EA2FB6AF",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "10F629AE8",
            "flightRefNumberRPHList": []
          }
        ],
        "createDateTime": "2024-03-22T08:48:08.942Z",
        "emdinfo": []
      },
      "version": 2.001
    }
  </pre>
</details>

Note that for paid bookings, the response will also contain links for downloading individual tickets (see [Download Tickets](download_tickets.html) for more information). In addition to this, for named passenger each ticket's `tpaextensions.couponProviderDetails` also carries the ticket QR code (`qrCodeData`) for each segment. See [Read booking](read_booking.html#coupon-provider-details) for further details.

<details>
  <summary>Response Payload (paid booking)</summary>
  <pre>
    {
      "success": {},
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "JXD"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0141"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-07-15T16:30:00.000+03:00",
                    "arrivalDateTime": "2024-07-15T17:00:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0141",
                    "fareBasisCode": "UmrahEco",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              },
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "JXD"
                    },
                    "arrivalAirport": {
                      "locationCode": "MKX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0191"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-07-16T21:21:00.000+03:00",
                    "arrivalDateTime": "2024-07-16T21:55:00.000+03:00",
                    "rph": "2",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0191",
                    "fareBasisCode": "UmrahEco",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "2"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "TEST"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [],
              "email": [
                {
                  "value": "test@test.com",
                  "defaultInd": true
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "JENNIFER LO"
                ],
                "middleName": [],
                "surname": "STEWART",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "741852369"
                }
              ],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "1111115",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "2023-03-30",
                  "expireDate": "2027-03-28"
                }
              ],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "MARY"
                ],
                "middleName": [],
                "surname": "THOMSON",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "741852369"
                }
              ],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "1111116",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "1988-03-31",
                  "expireDate": "2027-03-29"
                }
              ],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "ADT",
              "gender": "Female",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "ELIZABETH LILY"
                ],
                "middleName": [],
                "surname": "ROBERTSON",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "741852369"
                }
              ],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "1111117",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "2017-04-01",
                  "expireDate": "2027-03-30"
                }
              ],
              "travelerRefNumber": {
                "rph": "3"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "CHD",
              "gender": "Female",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PATRICIA"
                ],
                "middleName": [],
                "surname": "ANDERSON",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "741852369"
                }
              ],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "1111118",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "2017-04-02",
                  "expireDate": "2027-03-31"
                }
              ],
              "travelerRefNumber": {
                "rph": "4"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "CHD",
              "gender": "Male",
              "comment": []
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "LINDA"
                ],
                "middleName": [],
                "surname": "SCOTT",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "741852369"
                }
              ],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "1111119",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "2023-04-03",
                  "expireDate": "2027-04-01"
                }
              ],
              "travelerRefNumber": {
                "rph": "5"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "INF",
              "gender": "Female",
              "comment": [
                {
                  "value": "1",
                  "name": "attendantRph"
                }
              ]
            },
            {
              "personName": {
                "namePrefix": [
                  "MISS"
                ],
                "givenName": [
                  "BARBARA BROWN"
                ],
                "middleName": [],
                "surname": "TAYLOR",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [
                {
                  "countryAccessCode": "380",
                  "phoneNumber": "741852369"
                }
              ],
              "email": [],
              "address": [],
              "custLoyalty": [],
              "document": [
                {
                  "docLimitations": [],
                  "docID": "1111120",
                  "docType": "5",
                  "docHolderNationality": "SA",
                  "birthDate": "2023-04-04",
                  "expireDate": "2027-04-02"
                }
              ],
              "travelerRefNumber": {
                "rph": "6"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "socialMediaInfo": [],
              "passengerTypeCode": "INF",
              "gender": "Female",
              "comment": [
                {
                  "value": "2",
                  "name": "attendantRph"
                }
              ]
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330058327",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=JENNIFER&lastName=STEWART&departure=MKX&arrival=JXD"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330058328",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=MARY&lastName=THOMSON&departure=MKX&arrival=JXD"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330058329",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=ELIZABETH&lastName=ROBERTSON&departure=MKX&arrival=JXD"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330058330",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=PATRICIA&lastName=ANDERSON&departure=MKX&arrival=JXD"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330058331",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=LINDA&lastName=SCOTT&departure=MKX&arrival=JXD"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "6"
            ],
            "ticketDocumentNbr": "3333330058332",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=BARBARA&lastName=TAYLOR&departure=MKX&arrival=JXD"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "3333330058327",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=JENNIFER&lastName=STEWART&departure=JXD&arrival=MKX"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "3333330058328",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=MARY&lastName=THOMSON&departure=JXD&arrival=MKX"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "3"
            ],
            "ticketDocumentNbr": "3333330058329",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=ELIZABETH&lastName=ROBERTSON&departure=JXD&arrival=MKX"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "4"
            ],
            "ticketDocumentNbr": "3333330058330",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=PATRICIA&lastName=ANDERSON&departure=JXD&arrival=MKX"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "5"
            ],
            "ticketDocumentNbr": "3333330058331",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=LINDA&lastName=SCOTT&departure=JXD&arrival=MKX"
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "6"
            ],
            "ticketDocumentNbr": "3333330058332",
            "miscTicketingCode": [],
            "tpaextensions": {
              "url": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/6AAY88/download/passenger-segment?firstName=BARBARA&lastName=TAYLOR&departure=JXD&arrival=MKX"
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "6AAY88",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "A47013469",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "ADBBEE380",
            "flightRefNumberRPHList": []
          }
        ],
        "createDateTime": "2024-07-02T09:20:59.342Z",
        "emdinfo": []
      },
      "version": 2.001
    }
  </pre>
</details>

### Change passenger info

Use modification type 40 to change passenger information that does not affect the price, such as gender, birth date, telephone number, email address, address, or travel document. Identify the passenger to update using `travelerRefNumber.rph`.

<details>
  <summary>Request Payload</summary>
  <pre>
{
  "version": "2.001",
  "pos": {
    "source": [
      {
        "isoCurrency": "SAR",
        "requestorID": {
          "type": "5",
          "id": "<ins>agentId</ins>",
          "name": "<ins>agencyId</ins>"
        },
        "bookingChannel": {
          "type": "OTA"
        }
      }
    ]
  },
  "airReservation": {
    "bookingReferenceID": [
      {
        "companyName": {
          "code": "W1"
        },
        "type": "14",
        "id": "WT1A2B",
        "flightRefNumberRPHList": []
      },
      {
        "companyName": {
          "code": "HHR"
        },
        "type": "14",
        "id": "D9F33CB3F",
        "flightRefNumberRPHList": []
      }
    ]
  },
  "airBookModifyRQ": {
    "modificationType": "40",
    "travelerInfo": {
      "airTraveler": [
        {
          "personName": {
            "namePrefix": [
              "Ms."
            ],
            "givenName": [
              "NSNSA"
            ],
            "middleName": [
              "MID"
            ],
            "surname": "SSW",
            "nameSuffix": [
              "Jr."
            ],
            "nameTitle": []
          },
          "telephone": [
            {
              "phoneNumber": "555"
            }
          ],
          "email": [
            {
              "value": "newEmail@test.com"
            }
          ],
          "address": [
            {
              "addressLine": [
                "somewhere"
              ]
            }
          ],
          "document": [
            {
              "docID": "DOC123",
              "docType": "2",
              "docIssueCountry": "US",
              "docHolderNationality": "US",
              "expireDate": "2060-09-15",
              "birthDate": "1980-08-04"
            }
          ],
          "travelerRefNumber": {
            "rph": "1"
          },
          "passengerTypeCode": "ADT",
          "gender": "Female"
        }
      ]
    }
  }
}
  </pre>
</details>

<details>
  <summary>Response Payload</summary>
  <pre>
{
  "success": {},
  "airReservation": {
    "travelerInfo": {
      "airTraveler": [
        {
          "personName": {
            "namePrefix": [
              "Ms."
            ],
            "givenName": [
              "NSNSA"
            ],
            "middleName": [
              "MID"
            ],
            "surname": "SSW",
            "nameSuffix": [
              "Jr."
            ],
            "nameTitle": []
          },
          "telephone": [
            {
              "phoneNumber": "555"
            }
          ],
          "email": [
            {
              "value": "newEmail@test.com"
            }
          ],
          "address": [
            {
              "addressLine": [
                "somewhere"
              ]
            }
          ],
          "document": [
            {
              "docID": "DOC123",
              "docType": "2",
              "docIssueCountry": "US",
              "docHolderNationality": "US",
              "expireDate": "2060-09-15",
              "birthDate": "1980-08-04"
            }
          ],
          "travelerRefNumber": {
            "rph": "1"
          },
          "passengerTypeCode": "ADT",
          "gender": "Female"
        }
      ]
    },
    "bookingReferenceID": [
      {
        "companyName": {
          "code": "W1"
        },
        "type": "14",
        "id": "WT1A2B",
        "flightRefNumberRPHList": []
      },
      {
        "companyName": {
          "code": "HHR"
        },
        "type": "14",
        "id": "D9F33CB3F",
        "flightRefNumberRPHList": []
      }
    ]
  },
  "version": "2.001"
}
  </pre>
</details>

### Seat change

Seats can be changed after the booking has been paid for.

<details>
  <summary>Request Payload</summary>
  <pre>
{
  "version": "2.001",
  "pos": {
    "source": [
      {
        "isoCurrency": "SAR",
        "requestorID": {
          "type": "5",
          "id": "<ins>agentId</ins>",
          "name": "<ins>agencyId</ins>"
        },
        "bookingChannel": {
          "type": "OTA"
        }
      }
    ]
  },
  "airReservation": {
    "airItinerary": {
      "originDestinationOptions": {
        "originDestinationOption": [
          {
            "flightSegment": [
              {
                "departureAirport": {
                  "locationCode": "JXD"
                },
                "arrivalAirport": {
                  "locationCode": "MKX"
                },
                "operatingAirline": {
                  "code": "HHR",
                  "flightNumber": "0081"
                },
                "equipment": [],
                "departureDateTime": "2026-09-14T10:21:00.000+03:00",
                "arrivalDateTime": "2026-09-14T10:55:00.000+03:00",
                "rph": "1",
                "marketingAirline": {
                  "code": "HHR"
                },
                "flightNumber": "0081",
                "fareBasisCode": "NOTCANCEL",
                "resBookDesigCode": "Y",
                "bookingClassAvails": [],
                "comment": [],
                "stopLocation": [],
                "status": "30",
                "tpaextensions": {
                  "seatDetails": [
                    {
                      "coach": "006",
                      "seat": "116",
                      "seatType": "aisle"
                    }
                  ]
                }
              }
            ],
            "rph": "1"
          }
        ]
      }
    },
    "priceInfo": {
      "itinTotalFare": [
        {
          "baseFare": {
            "currencyCode": "SAR",
            "amount": 50.00
          },
          "equivFare": [],
          "taxes": {
            "tax": [
              {
                "taxCode": "VAT",
                "currencyCode": "SAR",
                "amount": 7.50
              }
            ],
            "amount": 7.50
          },
          "fees": {
            "fee": [
              {
                "feeCode": "VAT_VAT",
                "currencyCode": "SAR",
                "amount": 0.00
              }
            ],
            "amount": 0.00
          },
          "totalFare": {
            "currencyCode": "SAR",
            "amount": 57.50
          },
          "fareBaggageAllowance": [],
          "remark": []
        }
      ],
      "fareInfos": {
        "fareInfo": [
          {
            "fareReference": [
              {
                "value": "NOTCANCEL",
                "resBookDesigCode": "Y",
                "accountCode": "NOTCANCEL"
              }
            ],
            "ruleInfo": {
              "tpaextensions": {
                "cancellationTimeLimit": "2027-03-10T07:55:49Z",
                "confirmationTimeLimit": "2026-03-10T08:25:06Z",
                "updateTravellersTimeLimit": "2026-09-11T07:21:00Z"
              }
            },
            "filingAirline": {
              "value": "HHR"
            },
            "marketingAirline": [],
            "departureAirport": {
              "locationCode": "JXD"
            },
            "arrivalAirport": {
              "locationCode": "MKX"
            },
            "date": [],
            "fareInfo": [],
            "city": [],
            "airport": [],
            "rph": "1"
          }
        ]
      },
      "ptcfareBreakdowns": {
        "ptcfareBreakdown": [
          {
            "passengerTypeQuantity": {
              "code": "ADT",
              "quantity": 1
            },
            "fareBasisCodes": {
              "fareBasisCode": [
                {
                  "value": "NOTCANCEL",
                  "flightSegmentRPH": "1"
                }
              ]
            },
            "passengerFare": [
              {
                "baseFare": {
                  "currencyCode": "SAR",
                  "amount": 50.00
                },
                "equivFare": [],
                "taxes": {
                  "tax": [
                    {
                      "taxCode": "VAT",
                      "taxName": "VAT",
                      "currencyCode": "SAR",
                      "amount": 7.50
                    }
                  ],
                  "amount": 7.50
                },
                "fees": {
                  "fee": [
                    {
                      "feeCode": "VAT_VAT",
                      "currencyCode": "SAR",
                      "amount": 0.00
                    }
                  ],
                  "amount": 0.00
                },
                "totalFare": {
                  "currencyCode": "SAR",
                  "amount": 57.50
                },
                "fareBaggageAllowance": [],
                "remark": []
              }
            ],
            "travelerRefNumber": [
              {
                "rph": "1"
              }
            ],
            "ticketDesignators": {
              "ticketDesignator": [
                {
                  "flightRefRPH": "1"
                }
              ]
            },
            "fareInfo": [
              {
                "fareReference": [
                  {
                    "value": "NOTCANCEL",
                    "resBookDesigCode": "Y",
                    "accountCode": "NOTCANCEL"
                  }
                ],
                "marketingAirline": [],
                "date": [],
                "fareInfo": [],
                "city": [],
                "airport": []
              }
            ],
            "pricingUnit": [],
            "flightRefNumberRPHList": [
              "1"
            ]
          }
        ]
      }
    },
    "travelerInfo": {
      "airTraveler": [
        {
          "personName": {
            "namePrefix": [],
            "givenName": [
              "QA TEST"
            ],
            "middleName": [],
            "surname": "TESTER",
            "nameSuffix": [],
            "nameTitle": []
          },
          "telephone": [
            {
              "countryAccessCode": "380",
              "phoneNumber": "671234567"
            }
          ],
          "email": [
            {
              "value": "test@go7.io",
              "defaultInd": true
            }
          ],
          "address": [
            {
              "bldgRoom": [],
              "addressLine": [],
              "cityName": "Makkha",
              "countryName": {
                "value": "",
                "code": "SA"
              }
            }
          ],
          "custLoyalty": [],
          "document": [],
          "socialMediaInfo": [],
          "passengerTypeCode": "CTC",
          "comment": []
        },
        {
          "personName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "BESSIE"
            ],
            "middleName": [],
            "surname": "MACK",
            "nameSuffix": [],
            "nameTitle": []
          },
          "telephone": [
            {
              "countryAccessCode": "380",
              "phoneNumber": "671234567"
            }
          ],
          "email": [
            {
              "value": "test@go7.io"
            }
          ],
          "address": [],
          "custLoyalty": [],
          "document": [
            {
              "docLimitations": [],
              "birthDate": "1979-01-01"
            },
            {
              "docLimitations": [],
              "docID": "11234567899",
              "docType": "5",
              "docHolderNationality": "SA",
              "expireDate": "2027-12-12"
            }
          ],
          "travelerRefNumber": {
            "rph": "1"
          },
          "flightSegmentRPHs": {
            "flightSegmentRPH": [
              "1"
            ]
          },
          "socialMediaInfo": [],
          "passengerTypeCode": "ADT",
          "gender": "Female",
          "comment": []
        }
      ],
      "specialReqDetails": []
    },
    "ticketing": [
      {
        "ticketAdvisory": [],
        "ticketType": "E_TICKET",
        "flightSegmentRefNumber": [],
        "travelerRefNumber": [
          "1"
        ],
        "ticketDocumentNbr": "3333330491443",
        "passengerTypeCode": "ADT",
        "miscTicketingCode": [],
        "tpaextensions": {
          "couponInfos": [
            {
              "flightRefRPH": "1",
              "number": "1",
              "status": "O"
            }
          ],
          "couponProviderDetails": [
            {
              "coach": "006",
              "providerTicketNumber": "1055061429202077",
              "seat": "116"
            }
          ]
        }
      },
      {
        "ticketAdvisory": [],
        "ticketTimeLimit": "2026-03-10T11:25:06.000+03:00",
        "ticketType": "E_TICKET",
        "flightSegmentRefNumber": [
          "1"
        ],
        "travelerRefNumber": [],
        "miscTicketingCode": []
      }
    ],
    "bookingReferenceID": [
      {
        "companyName": {
          "code": "W1"
        },
        "type": "14",
        "id": "48A22J",
        "flightRefNumberRPHList": []
      },
      {
        "companyName": {
          "code": "HHR"
        },
        "type": "14",
        "id": "632411C25",
        "flightRefNumberRPHList": []
      }
    ],
    "offer": {
      "summary": [],
      "priced": [
        {
          "shortDescription": [],
          "longDescription": [],
          "originDestination": [],
          "otherServices": [],
          "restriction": [],
          "termsAndConditions": [],
          "commission": [],
          "multimedia": [],
          "bookingReferenceID": [],
          "id": "2274702",
          "tpaextensions": {
            "orderInfo": {
              "action": "CREATE_BOOKING",
              "currencyCode": "SAR",
              "direction": "PAYMENT",
              "orderType": "BOOKING",
              "status": "PAID",
              "totalAmount": "57.50"
            }
          }
        }
      ],
      "purchased": []
    },
    "createDateTime": "2026-03-10T07:55:06.956Z",
    "emdinfo": []
  },
  "airBookModifyRQ": {
    "modificationType": "5",
    "travelerInfo": {
      "specialReqDetails": [
        {
          "seatRequests": {
            "seatRequest": [
              {
                "flightRefNumberRPHList": [
                  "1"
                ],
                "travelerRefNumberRPHList": [
                  "1"
                ],
                "seatNumber": "139"
              }
            ]
          }
        }
      ]
    }
  }
}</pre>
</details>

The request consists of:
* `pos`, the point of sale information of the booking
* `airReservation` the details of the booking reservation, this can be acquired from the `OTA_Read` response.
* `airBookModifyRQ` the modification request. In the case of seat change this consists of:
  * `modificationType` set to `5`
  * `travelerInfo` details of the modification request, which includes:
    * `specialReqDetails` request details for seat change, which includes:
      * `seatRequests` details of the seat change request, which includes:
        * `flightRefNumberRPHList` the flight reference number of the flight segment to change seat for.
        * `travelerRefNumberRPHList` the traveller reference number of the traveller to change seat for
        * `seatNumber` the seat number to be changed to

<details>
  <summary>Response Payload</summary>
  <pre>
{
    "airReservation": {
        "airItinerary": {
            "originDestinationOptions": {
                "originDestinationOption": [
                    {
                        "flightSegment": [
                            {
                                "departureAirport": {
                                    "locationCode": "JXD"
                                },
                                "arrivalAirport": {
                                    "locationCode": "MKX"
                                },
                                "operatingAirline": {
                                    "code": "HHR",
                                    "flightNumber": "0081"
                                },
                                "equipment": [],
                                "departureDateTime": "2026-09-14T10:21:00.000+03:00",
                                "arrivalDateTime": "2026-09-14T10:55:00.000+03:00",
                                "rph": "1",
                                "marketingAirline": {
                                    "code": "HHR"
                                },
                                "flightNumber": "0081",
                                "fareBasisCode": "NOTCANCEL",
                                "resBookDesigCode": "Y",
                                "bookingClassAvails": [],
                                "comment": [],
                                "stopLocation": [],
                                "status": "30",
                                "tpaextensions": {
                                    "seatDetails": [
                                        {
                                            "coach": "006",
                                            "seat": "139",
                                            "seatType": "aisle"
                                        }
                                    ]
                                }
                            }
                        ],
                        "rph": "1"
                    }
                ]
            }
        },
        "priceInfo": {
            "itinTotalFare": [
                {
                    "baseFare": {
                        "currencyCode": "SAR",
                        "amount": 50.00
                    },
                    "equivFare": [],
                    "taxes": {
                        "tax": [
                            {
                                "taxCode": "VAT",
                                "currencyCode": "SAR",
                                "amount": 7.50
                            }
                        ],
                        "amount": 7.50
                    },
                    "fees": {
                        "fee": [
                            {
                                "feeCode": "VAT_VAT",
                                "currencyCode": "SAR",
                                "amount": 0.00
                            }
                        ],
                        "amount": 0.00
                    },
                    "totalFare": {
                        "currencyCode": "SAR",
                        "amount": 57.50
                    },
                    "fareBaggageAllowance": [],
                    "remark": []
                }
            ],
            "fareInfos": {
                "fareInfo": [
                    {
                        "fareReference": [
                            {
                                "value": "NOTCANCEL",
                                "resBookDesigCode": "Y",
                                "accountCode": "NOTCANCEL"
                            }
                        ],
                        "ruleInfo": {
                            "tpaextensions": {
                                "cancellationTimeLimit": "2027-03-10T07:55:49Z",
                                "confirmationTimeLimit": "2026-03-10T08:25:06Z",
                                "updateTravellersTimeLimit": "2026-09-11T07:21:00Z"
                            }
                        },
                        "filingAirline": {
                            "value": "HHR"
                        },
                        "marketingAirline": [],
                        "departureAirport": {
                            "locationCode": "JXD"
                        },
                        "arrivalAirport": {
                            "locationCode": "MKX"
                        },
                        "date": [],
                        "fareInfo": [],
                        "city": [],
                        "airport": [],
                        "rph": "1"
                    }
                ]
            },
            "ptcfareBreakdowns": {
                "ptcfareBreakdown": [
                    {
                        "passengerTypeQuantity": {
                            "code": "ADT",
                            "quantity": 1
                        },
                        "fareBasisCodes": {
                            "fareBasisCode": [
                                {
                                    "value": "NOTCANCEL",
                                    "flightSegmentRPH": "1"
                                }
                            ]
                        },
                        "passengerFare": [
                            {
                                "baseFare": {
                                    "currencyCode": "SAR",
                                    "amount": 50.00
                                },
                                "equivFare": [],
                                "taxes": {
                                    "tax": [
                                        {
                                            "taxCode": "VAT",
                                            "taxName": "VAT",
                                            "currencyCode": "SAR",
                                            "amount": 7.50
                                        }
                                    ],
                                    "amount": 7.50
                                },
                                "fees": {
                                    "fee": [
                                        {
                                            "feeCode": "VAT_VAT",
                                            "currencyCode": "SAR",
                                            "amount": 0.00
                                        }
                                    ],
                                    "amount": 0.00
                                },
                                "totalFare": {
                                    "currencyCode": "SAR",
                                    "amount": 57.50
                                },
                                "fareBaggageAllowance": [],
                                "remark": []
                            }
                        ],
                        "travelerRefNumber": [
                            {
                                "rph": "1"
                            }
                        ],
                        "ticketDesignators": {
                            "ticketDesignator": [
                                {
                                    "flightRefRPH": "1"
                                }
                            ]
                        },
                        "fareInfo": [
                            {
                                "fareReference": [
                                    {
                                        "value": "NOTCANCEL",
                                        "resBookDesigCode": "Y",
                                        "accountCode": "NOTCANCEL"
                                    }
                                ],
                                "marketingAirline": [],
                                "date": [],
                                "fareInfo": [],
                                "city": [],
                                "airport": []
                            }
                        ],
                        "pricingUnit": [],
                        "flightRefNumberRPHList": [
                            "1"
                        ]
                    }
                ]
            }
        },
        "travelerInfo": {
            "airTraveler": [
                {
                    "personName": {
                        "namePrefix": [],
                        "givenName": [
                            "QA TEST"
                        ],
                        "middleName": [],
                        "surname": "TESTER",
                        "nameSuffix": [],
                        "nameTitle": []
                    },
                    "telephone": [
                        {
                            "countryAccessCode": "380",
                            "phoneNumber": "671234567"
                        }
                    ],
                    "email": [
                        {
                            "value": "test@go7.io",
                            "defaultInd": true
                        }
                    ],
                    "address": [
                        {
                            "bldgRoom": [],
                            "addressLine": [],
                            "cityName": "Makkha",
                            "countryName": {
                                "value": "",
                                "code": "SA"
                            }
                        }
                    ],
                    "custLoyalty": [],
                    "document": [],
                    "socialMediaInfo": [],
                    "passengerTypeCode": "CTC",
                    "comment": []
                },
                {
                    "personName": {
                        "namePrefix": [
                            "MISS"
                        ],
                        "givenName": [
                            "BESSIE"
                        ],
                        "middleName": [],
                        "surname": "MACK",
                        "nameSuffix": [],
                        "nameTitle": []
                    },
                    "telephone": [
                        {
                            "countryAccessCode": "380",
                            "phoneNumber": "671234567"
                        }
                    ],
                    "email": [
                        {
                            "value": "test@go7.io"
                        }
                    ],
                    "address": [],
                    "custLoyalty": [],
                    "document": [
                        {
                            "docLimitations": [],
                            "birthDate": "1979-01-01"
                        },
                        {
                            "docLimitations": [],
                            "docID": "11234567899",
                            "docType": "5",
                            "docHolderNationality": "SA",
                            "expireDate": "2027-12-12"
                        }
                    ],
                    "travelerRefNumber": {
                        "rph": "1"
                    },
                    "flightSegmentRPHs": {
                        "flightSegmentRPH": [
                            "1"
                        ]
                    },
                    "socialMediaInfo": [],
                    "passengerTypeCode": "ADT",
                    "gender": "Female",
                    "comment": []
                }
            ],
            "specialReqDetails": []
        },
        "ticketing": [
            {
                "ticketAdvisory": [],
                "ticketType": "E_TICKET",
                "flightSegmentRefNumber": [],
                "travelerRefNumber": [
                    "1"
                ],
                "ticketDocumentNbr": "3333330491443",
                "passengerTypeCode": "ADT",
                "miscTicketingCode": [],
                "tpaextensions": {
                    "couponInfos": [
                        {
                            "flightRefRPH": "1",
                            "number": "1",
                            "status": "O"
                        }
                    ],
                    "couponProviderDetails": [
                        {
                            "coach": "006",
                            "providerTicketNumber": "1405467BA9202197",
                            "seat": "139",
                            "qrCodeData": "06291125133000002CAA3F7A21405467BA9202197..."
                        }
                    ]
                }
            },
            {
                "ticketAdvisory": [],
                "ticketTimeLimit": "2026-03-10T11:25:06.000+03:00",
                "ticketType": "E_TICKET",
                "flightSegmentRefNumber": [
                    "1"
                ],
                "travelerRefNumber": [],
                "miscTicketingCode": []
            }
        ],
        "bookingReferenceID": [
            {
                "companyName": {
                    "code": "W1"
                },
                "type": "14",
                "id": "48A22J",
                "flightRefNumberRPHList": []
            },
            {
                "companyName": {
                    "code": "HHR"
                },
                "type": "14",
                "id": "632411C25",
                "flightRefNumberRPHList": []
            }
        ],
        "offer": {
            "summary": [],
            "priced": [
                {
                    "shortDescription": [],
                    "longDescription": [],
                    "originDestination": [],
                    "otherServices": [],
                    "restriction": [],
                    "termsAndConditions": [],
                    "commission": [],
                    "multimedia": [],
                    "bookingReferenceID": [],
                    "id": "2274702",
                    "tpaextensions": {
                        "orderInfo": {
                            "action": "CREATE_BOOKING",
                            "currencyCode": "SAR",
                            "direction": "PAYMENT",
                            "orderType": "BOOKING",
                            "status": "PAID",
                            "totalAmount": "57.50"
                        }
                    }
                }
            ],
            "purchased": []
        },
        "createDateTime": "2026-03-10T07:55:06.956Z",
        "emdinfo": []
    },
    "success": {},
    "version": 2.001
}  </pre>

</details>

In the case where the seat was successfully changed, the returned response will be the details of the booking with the updated seat (and coach) number. The system will also send a ticket update notification. Note that since changing the seat re-issues the HHR ticket, so `couponProviderDetails[].providerTicketNumber` and `couponProviderDetails[].qrCodeData` in the response are the values of the new HHR ticket. Partners that build their own ticket confirmation from `qrCodeData` must replace the previous QR code with the new one. See [Read booking](read_booking.html#coupon-provider-details) for further details.

### Cancel segment

Partial segment cancellation can be done after the booking has been paid for (for full cancellation, see [Cancel booking]({{ sar_profile.documentation_root }}/endpoints/cancel_booking.html#full-booking-cancellation)).

To cancel a segment, use a modify booking request with modification type 10, and the segment to be cancelled.

<details>
  <summary>Request Payload</summary>
  <pre>
    {
      "version": "2.001",
      "pos": {
        "source": [
          {
            "bookingChannel": {
              "type": "OTA"
            },
            "isoCurrency": "SAR",
            "requestorID": {
              "type": "5",
              "id": "<ins>agentId</ins>",
              "name": "<ins>agencyId</ins>",
              "location": "CPH"
            }
          }
        ]
      },
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              },
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "DMX"
                    },
                    "arrivalAirport": {
                      "locationCode": "MKX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0081"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "2",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0081",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "2"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "TEST QA"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "passengerTypeCode": "ADT",
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PONE"
                ],
                "middleName": [
                  "MNAME"
                ],
                "surname": "LASTNAME"
              },
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "telephone": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "gender": "Male"
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "0000000000001",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "O"
                }
              ]
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "N6G2NW",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "C83EEA626",
            "flightRefNumberRPHList": []
          }
        ],
        "offer": {
          "summary": [],
          "priced": [
            {
              "shortDescription": [],
              "longDescription": [],
              "originDestination": [],
              "otherServices": [],
              "restriction": [],
              "termsAndConditions": [],
              "commission": [],
              "multimedia": [],
              "bookingReferenceID": [],
              "id": "1385505",
              "tpaExtensions": {
                "orderInfo": {
                  "action": "CREATE_BOOKING",
                  "currencyCode": "SAR",
                  "direction": "PAYMENT",
                  "orderType": "BOOKING",
                  "status": "PAID",
                  "totalAmount": "97.75"
                }
              }
            }
          ],
          "purchased": []
        },
        "createDateTime": "2024-03-15T10:13:19.700Z",
        "emdinfo": []
      },
      "airBookModifyRQ": {
        "modificationType": "10",
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "DMX"
                    },
                    "arrivalAirport": {
                      "locationCode": "MKX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0081"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "2",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0081",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "2"
              }
            ]
          }
        }
      }
    }
  </pre>
</details>
<details>
  <summary>Response Payload</summary>
  <pre>
    {
      "success": {},
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              },
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "DMX"
                    },
                    "arrivalAirport": {
                      "locationCode": "MKX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0081"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "2",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0081",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "16"
                  }
                ],
                "rph": "2"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "TEST QA"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "passengerTypeCode": "ADT",
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PONE"
                ],
                "middleName": [
                  "MNAME"
                ],
                "surname": "LASTNAME"
              },
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "telephone": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1",
                  "2"
                ]
              },
              "gender": "Male"
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "0000000000001",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                },
                {
                  "flightRefRPH": "2",
                  "number": "2",
                  "status": "R"
                }
              ]
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "N6G2NW",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "C83EEA626",
            "flightRefNumberRPHList": []
          }
        ],
        "offer": {
          "summary": [],
          "priced": [
            {
              "shortDescription": [],
              "longDescription": [],
              "originDestination": [],
              "otherServices": [],
              "restriction": [],
              "termsAndConditions": [],
              "commission": [],
              "multimedia": [],
              "bookingReferenceID": [],
              "id": "1385505",
              "tpaExtensions": {
                "orderInfo": {
                  "action": "CREATE_BOOKING",
                  "currencyCode": "SAR",
                  "direction": "PAYMENT",
                  "orderType": "BOOKING",
                  "status": "PAID",
                  "totalAmount": "97.75"
                }
              }
            }
          ],
          "purchased": []
        },
        "createDateTime": "2024-03-15T10:13:19.700Z",
        "emdinfo": []
      },
      "version": 2.001
    }
  </pre>
</details>
{% endcapture %}
{{ sar_document
  | replace: 'https://api.sar.worldticket.cloud', sar_profile.production_origin
  | replace: 'https://test-auth.worldticket.net', sar_profile.test_auth_origin
  | replace: 'https://test-api.worldticket.net', sar_profile.test_api_origin
  | replace: 'https://test.worldticket.net', sar_profile.test_gateway_origin
  | replace: 'https://api.worldticket.net', sar_profile.legacy_api_origin
  | replace: 'test@go7.io', sar_profile.sample_email
  | replace: 'test@test.com', sar_profile.test_com_email
  | replace: 'newEmail@test.com', sar_profile.new_email_example }}

### Cancel passenger

To cancel a passenger, use a modify booking request with modification type 2, and the passenger to be cancelled (for full cancellation, see [Cancel booking]({{ sar_profile.documentation_root }}/endpoints/cancel_booking.html#full-booking-cancellation)).

<details>
  <summary>Request Payload</summary>
  <pre>
    {
      "version": "2.001",
      "pos": {
        "source": [
          {
            "bookingChannel": {
              "type": "OTA"
            },
            "isoCurrency": "SAR",
            "requestorID": {
              "type": "5",
              "id": "<ins>agentId</ins>",
              "name": "<ins>agencyId</ins>",
              "location": "CPH"
            }
          }
        ]
      },
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "TEST QA"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "passengerTypeCode": "ADT",
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PONE"
                ],
                "middleName": [
                  "MNAME"
                ],
                "surname": "LASTNAME"
              },
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "telephone": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "gender": "Male"
            },
            {
              "passengerTypeCode": "ADT",
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PTWO"
                ],
                "middleName": [
                  "MNAME"
                ],
                "surname": "LASTNAME"
              },
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "telephone": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "gender": "Male"
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "0000000000001",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          },
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "2"
            ],
            "ticketDocumentNbr": "0000000000002",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "N6G2NW",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "C83EEA626",
            "flightRefNumberRPHList": []
          }
        ],
        "offer": {
          "summary": [],
          "priced": [
            {
              "shortDescription": [],
              "longDescription": [],
              "originDestination": [],
              "otherServices": [],
              "restriction": [],
              "termsAndConditions": [],
              "commission": [],
              "multimedia": [],
              "bookingReferenceID": [],
              "id": "1385505",
              "tpaExtensions": {
                "orderInfo": {
                  "action": "CREATE_BOOKING",
                  "currencyCode": "SAR",
                  "direction": "PAYMENT",
                  "orderType": "BOOKING",
                  "status": "PAID",
                  "totalAmount": "97.75"
                }
              }
            }
          ],
          "purchased": []
        },
        "createDateTime": "2024-03-15T10:13:19.700Z",
        "emdinfo": []
      },
      "airBookModifyRQ": {
        "modificationType": "2",
        "travelerInfo": {
          "airTraveler": [
            {
              "passengerTypeCode": "ADT",
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PTWO"
                ],
                "middleName": [
                  "MNAME"
                ],
                "surname": "LASTNAME"
              },
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "telephone": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "2"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "gender": "Male"
            }
          ]
        }
      }
    }
  </pre>
</details>
<details>
  <summary>Response Payload</summary>
  <pre>
    {
      "success": {},
      "airReservation": {
        "airItinerary": {
          "originDestinationOptions": {
            "originDestinationOption": [
              {
                "flightSegment": [
                  {
                    "departureAirport": {
                      "locationCode": "MKX"
                    },
                    "arrivalAirport": {
                      "locationCode": "DMX"
                    },
                    "operatingAirline": {
                      "code": "HHR",
                      "flightNumber": "0080"
                    },
                    "equipment": [],
                    "departureDateTime": "2024-03-22T10:00:00.000+03:00",
                    "arrivalDateTime": "2024-03-22T12:25:00.000+03:00",
                    "rph": "1",
                    "marketingAirline": {
                      "code": "HHR"
                    },
                    "flightNumber": "0080",
                    "fareBasisCode": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "bookingClassAvails": [],
                    "comment": [],
                    "stopLocation": [],
                    "status": "30"
                  }
                ],
                "rph": "1"
              }
            ]
          }
        },
        "travelerInfo": {
          "airTraveler": [
            {
              "personName": {
                "namePrefix": [],
                "givenName": [
                  "TEST QA"
                ],
                "middleName": [],
                "surname": "TESTER",
                "nameSuffix": [],
                "nameTitle": []
              },
              "telephone": [],
              "email": [
                {
                  "value": "tester@example.com",
                  "defaultInd": true
                }
              ],
              "address": [],
              "custLoyalty": [],
              "document": [],
              "socialMediaInfo": [],
              "passengerTypeCode": "CTC",
              "comment": []
            },
            {
              "passengerTypeCode": "ADT",
              "personName": {
                "namePrefix": [
                  "MR"
                ],
                "givenName": [
                  "PONE"
                ],
                "middleName": [
                  "MNAME"
                ],
                "surname": "LASTNAME"
              },
              "email": [
                {
                  "value": "tester@example.com"
                }
              ],
              "telephone": [],
              "document": [],
              "travelerRefNumber": {
                "rph": "1"
              },
              "flightSegmentRPHs": {
                "flightSegmentRPH": [
                  "1"
                ]
              },
              "gender": "Male"
            }
          ],
          "specialReqDetails": []
        },
        "ticketing": [
          {
            "ticketAdvisory": [],
            "ticketType": "E_TICKET",
            "flightSegmentRefNumber": [],
            "travelerRefNumber": [
              "1"
            ],
            "ticketDocumentNbr": "0000000000001",
            "passengerTypeCode": "ADT",
            "miscTicketingCode": [],
            "tpaExtensions": {
              "couponInfos": [
                {
                  "flightRefRPH": "1",
                  "number": "1",
                  "status": "O"
                }
              ]
            }
          }
        ],
        "bookingReferenceID": [
          {
            "companyName": {
              "code": "W1"
            },
            "type": "14",
            "id": "N6G2NW",
            "flightRefNumberRPHList": []
          },
          {
            "companyName": {
              "code": "HHR"
            },
            "type": "14",
            "id": "C83EEA626",
            "flightRefNumberRPHList": []
          }
        ],
        "offer": {
          "summary": [],
          "priced": [
            {
              "shortDescription": [],
              "longDescription": [],
              "originDestination": [],
              "otherServices": [],
              "restriction": [],
              "termsAndConditions": [],
              "commission": [],
              "multimedia": [],
              "bookingReferenceID": [],
              "id": "1385505",
              "tpaExtensions": {
                "orderInfo": {
                  "action": "CREATE_BOOKING",
                  "currencyCode": "SAR",
                  "direction": "PAYMENT",
                  "orderType": "BOOKING",
                  "status": "PAID",
                  "totalAmount": "97.75"
                }
              }
            }
          ],
          "purchased": []
        },
        "createDateTime": "2024-03-15T10:13:19.700Z",
        "emdinfo": []
      },
      "version": 2.001
    }
  </pre>
</details>
