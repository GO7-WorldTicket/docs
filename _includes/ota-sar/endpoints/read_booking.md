## Read booking

### Read the existing booking in SMS to display the booking information (ReadRQ)

### Request Parameters in the header (all required)

| Parameter  | Type    | Description        | Example                  |
| ---------- | ------- | ------------------ | ------------------------ |
| x-api-key  | Header  | Access Token       | [Access token]({{ sar_profile.documentation_root }}/OTA_API_SAR.html#api-key) |
| local-name | Header  | Custom HTTP header | OTA_ReadRQ               |
| agentId    | Payload | Custom HTTP header | ota                      |
| agencyId   | Payload | Custom HTTP header | ota                      |

### Booking deadlines

- `confirmationTimeLimit` is the deadline to pay and confirm the booking. If it passes before confirmation, the held booking expires.
- `updateTravellersTimeLimit` is the deadline to provide or update traveller details.
- `cancellationTimeLimit` is the deadline that applies to cancellation of the confirmed booking. Refunds and penalties depend on the fare rules.

Penalty rule descriptions carry the locale labels supplied by HHR. An `ar_SA` entry can contain English text.

Timestamps ending in `Z` are in UTC. Compare them with departure times using the offset in each timestamp.

#### Request

```
curl -X POST \
    {base_url} \
    -H 'x-api-key: {api-key}' \
    -H 'local-name: {local_name}' \
```

<details open>
  <summary>Request Payload</summary>

  <pre><code>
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
  "readRequests": {
    "readRequest": [
      {
        "uniqueID": {
          "id": "N6G2NW",
          "type": "14"
        }
      }
    ]
  }
}
  </code></pre>
</details>

#### Response

`OTA_AirBookRS` response contains:
* **Itinerary**: segment information
* **Traveler**: traveler information
* **Ticketing**: ticket number, coupon status, ticket download URI, HHR ticket details and ticket QR code etc

> **NOTE / LIMITATION:** When a flight segment has been cancelled, no policy information will be returned for that segment.

<details>
  <summary>Response Payload</summary>

  <pre><code>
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
    "priceInfo": {
      "itinTotalFare": [
        {
          "baseFare": {
            "currencyCode": "SAR",
            "amount": 10
          },
          "equivFare": [],
          "taxes": {
            "tax": [
              {
                "taxCode": "VAT",
                "currencyCode": "SAR",
                "amount": 1.5
              }
            ],
            "amount": 1.5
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
            "amount": 97.75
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
                "value": "ApplPayGreater"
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
              "chargesRules": {
                "voluntaryRefunds": {
                  "TPA_Extensions": {
                    "penaltyRules": [
                      {
                        "passengerTypeCode": "ADT",
                        "rules": [
                          {
                            "currency": "SAR",
                            "refundable": true,
                            "base": 50.00,
                            "tax": 7.50,
                            "total": 57.50,
                            "vat": 15.00,
                            "applyFromTime": "2024-03-22T06:40:00Z",
                            "applyUntilTime": "2024-03-22T07:00:00Z",
                            "description": [
                              {
                                "locale": "en_GB",
                                "value": "Less than 20 minutes (%)"
                              },
                              {
                                "locale": "ar_SA",
                                "value": "Less than 20 minutes (%)"
                              }
                            ]
                          }
                        ]
                      }
                    ]
                  }
                },
                "voluntaryChanges": {
                  "TPA_Extensions": {
                    "penaltyRules": [
                      {
                        "passengerTypeCode": "ADT",
                        "rules": [
                          {
                            "currency": "SAR",
                            "refundable": true,
                            "base": 15.00,
                            "tax": 2.25,
                            "total": 17.25,
                            "vat": 15.00,
                            "applyFromTime": "2024-03-21T07:00:00Z",
                            "applyUntilTime": "2024-03-22T06:40:00Z",
                            "description": [
                              {
                                "locale": "en_GB",
                                "value": "Between 20 minutes - 24hours (%)"
                              },
                              {
                                "locale": "ar_SA",
                                "value": "Between 20 minutes - 24hours (%)"
                              }
                            ]
                          }
                        ]
                      }
                    ]
                  }
                }
              },
              "tpaextensions": {
                "updateTravellersTimeLimit": "2024-03-19T07:00:00Z",
                "confirmationTimeLimit": "2024-03-18T10:49:00Z",
                "cancellationTimeLimit": "2024-03-22T07:00:00Z"
              }
            },
            "rph": "1"
          },
          {
            "fareReference": [
              {
                "value": "ApplPayGreater"
              }
            ],
            "marketingAirline": [],
            "date": [],
            "fareInfo": [],
            "city": [],
            "airport": [],
            "rph": "2"
          },
          {
            "fareReference": [
              {
                "value": "ApplPayGreater"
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
                "value": "ApplPayGreater"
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
                "value": "ApplPayGreater"
              }
            ],
            "marketingAirline": [],
            "date": [],
            "fareInfo": [],
            "city": [],
            "airport": [],
            "rph": "5"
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
                  "value": "ApplPayGreater",
                  "flightSegmentRPH": "1"
                }
              ]
            },
            "passengerFare": [
              {
                "baseFare": {
                  "currencyCode": "SAR",
                  "amount": 10
                },
                "equivFare": [],
                "taxes": {
                  "tax": [
                    {
                      "taxCode": "VAT",
                      "taxName": "VAT",
                      "currencyCode": "SAR",
                      "amount": 1.5
                    }
                  ],
                  "amount": 1.5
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
                  "amount": 97.75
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
                    "value": "ApplPayGreater",
                    "resBookDesigCode": "Y",
                    "accountCode": "ApplPayGreater"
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
          "personName": {
            "namePrefix": [
              "MR"
            ],
            "givenName": [
              "AHMED"
            ],
            "middleName": [],
            "surname": "ALI",
            "nameSuffix": [],
            "nameTitle": []
          },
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
          "gender": "Male",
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
          ],
          /* couponProviderDetails is only present for paid bookings */
          "couponProviderDetails": [
            {
              "coach": "006",
              "flightRefRPH": "1",
              "providerTicketNumber": "1055061429202077",
              "seat": "116",
              "qrCodeData": "06291125133000002CAA3F7A21055061429202077..."
            }
          ],
          "links": [
            {
              "href" : "https://domain.com/tickets/download?ref=11",
              "rel" : "downloadTicket",
              "segmentRPH" : "1",
              "travelerRPH" : "1"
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
          ],
          "links": [
            {
              "href" : "https://domain.com/tickets/download?ref=12",
              "rel" : "downloadTicket",
              "segmentRPH" : "1",
              "travelerRPH" : "2"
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
          ],
          "links": [
            {
              "href" : "https://domain.com/tickets/download?ref=13",
              "rel" : "downloadTicket",
              "segmentRPH" : "1",
              "travelerRPH" : "3"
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
          ],
          "links": [
            {
              "href" : "https://domain.com/tickets/download?ref=14",
              "rel" : "downloadTicket",
              "segmentRPH" : "1",
              "travelerRPH" : "4"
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
          ],
          "links": [
            {
              "href" : "https://domain.com/tickets/download?ref=15",
              "rel" : "downloadTicket",
              "segmentRPH" : "1",
              "travelerRPH" : "5"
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
  </code></pre>
</details>

#### Coupon Provider Details

Coupon provider details contain the information about the HHR ticket for a given passenger and segment.

| Field                                                         | Type   | Description |
|---------------------------------------------------------------|--------|-------------|
| `tpaExtensions.couponProviderDetails[].flightRefRPH`          | String | Reference to the flight segment of the coupon |
| `tpaExtensions.couponProviderDetails[].providerTicketNumber`  | String | HHR ticket number of the coupon |
| `tpaExtensions.couponProviderDetails[].coach`                 | String | Coach number |
| `tpaExtensions.couponProviderDetails[].seat`                  | String | Seat number |
| `tpaExtensions.couponProviderDetails[].qrCodeData`            | String | QR code content of the HHR ticket |

Coupon provider details of a named passenger on a paid booking will contain `qrCodeData`, the QR code content issued by HHR for that passenger and segment (one QR code per ticket coupon). Partners can render this value as a QR code, together with the booking and journey information, to build their own ticket confirmation without downloading the ticket document.
