{% capture sar_document %}
## Payment and Ticketing

The purpose is to make a payment of existing booking in SMS.

Supported payment types:

| Payment Type         | OTA Code |
| -------------------- | -------- |
| External payment     | 32       |
| Credit card          | 5        |
| Cash                 | 1        |
| Debit credit account | 4        |
| Invoice              | 40       |

### Make payment for issuing a ticket (AirDemandTicketRQ)

### Request Parameters in the header (all required)

| Parameter  | Type    | Description        | Example                  |
| ---------- | ------- | ------------------ | ------------------------ |
| x-api-key  | Header  | Access Token       | [Access token]({{ sar_profile.documentation_root }}/OTA_API_SAR.html#api-key) |
| local-name | Header  | Custom HTTP header | OTA_AirDemandTicketRQ    |
| agentId    | Payload | Custom HTTP header | ota                      |
| agencyId   | Payload | Custom HTTP header | ota                      |

#### Request

```
curl -X POST \
    {base_url} \
    -H 'x-api-key: {api-key}' \
    -H 'local-name: {local_name}' \
```

<details open>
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
            "requestorID": {
              "type": "5",
              "id": "<ins>agentId</ins>",
              "name": "<ins>agencyId</ins>",
              "location": "CPH"
            },
            "isocountry": "US",
            "isoCurrency": "SAR"
          }
        ]
      },
      "demandTicketDetail": {
        "messageFunction": [
          {
            "function": "ET"
          }
        ],
        "bookingReferenceID": {
          "id": "N6G2NW",
          "type": "14",
          "companyName": {
            "code": "{{ sar_profile.tenant_example }}",
            "companyShortName": "{{ sar_profile.tenant_example }}"
          }
        },
        "paymentInfo": [
          {
            "paymentType": "4",
            "creditCardInfo": [
              {
                "cardHolderName": "TEST TESTER"
              }
            ]
          }
        ]
      }
    }
  </pre>
</details>
<details open>
  <summary>Response Payload</summary>
  <pre>
    {
      "success": {},
      "bookingReferenceID": {
        "companyName": {
          "companyShortName": "{{ sar_profile.tenant_example }}",
          "code": "{{ sar_profile.tenant_example }}"
        },
        "type": "14",
        "id": "N6G2NW"
      },
      "ticketItemInfo": [
        {
          "passengerName": {
            "namePrefix": [
              null
            ],
            "givenName": [
              ""
            ],
            "middleName": [],
            "surname": "",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT"
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330007692",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 19.55,
          "paymentType": "4",
          "netAmount": 2
        },
        {
          "passengerName": {
            "namePrefix": [
              null
            ],
            "givenName": [
              ""
            ],
            "middleName": [],
            "surname": "",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT"
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330007693",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 19.55,
          "paymentType": "4",
          "netAmount": 2
        },
        {
          "passengerName": {
            "namePrefix": [
              null
            ],
            "givenName": [
              ""
            ],
            "middleName": [],
            "surname": "",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT"
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330007694",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 19.55,
          "paymentType": "4",
          "netAmount": 2
        },
        {
          "passengerName": {
            "namePrefix": [
              null
            ],
            "givenName": [
              ""
            ],
            "middleName": [],
            "surname": "",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT"
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330007695",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 19.55,
          "paymentType": "4",
          "netAmount": 2
        },
        {
          "passengerName": {
            "namePrefix": [
              null
            ],
            "givenName": [
              ""
            ],
            "middleName": [],
            "surname": "",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT"
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330007696",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 19.55,
          "paymentType": "4",
          "netAmount": 2
        }
      ],
      "timeStamp": "2024-03-15T10:13:19.653Z",
      "version": 2.001,
      "retransmissionIndicator": false
    }
  </pre>
</details>

Note that for bookings with named passengers, the response will also contain download links for tickets in the booking (see [Download Tickets](download_tickets.html) for more information).

<details>
  <summary>Response Payload (named passengers)</summary>

  Use `links` for ticket downloads. The `urls` field is deprecated.
  <pre>
    {
      "success": {},
      "bookingReferenceID": {
        "companyName": {
          "companyShortName": "{{ sar_profile.tenant_skywork_example }}",
          "code": "{{ sar_profile.tenant_skywork_example }}"
        },
        "type": "14",
        "id": "QN6HQV"
      },
      "ticketItemInfo": [
        {
          "passengerName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "JENNIFER LO"
            ],
            "middleName": [],
            "surname": "STEWART",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT",
            "tpaextensions": {
              "urls": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=JENNIFER&lastName=STEWART&departure=MKX&arrival=DMX https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=JENNIFER&lastName=STEWART&departure=DMX&arrival=MKX",
              "links": [
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=JENNIFER&lastName=STEWART&departure=MKX&arrival=DMX",
                  "rel" : "downloadTicket"
                },
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=JENNIFER&lastName=STEWART&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                }
              ],
              "couponProviderDetails": [
                {
                  "coach": "006",
                  "flightRefRPH": "1",
                  "providerTicketNumber": "092448F3E8985058",
                  "seat": "118",
                  "qrCodeData": "06291125133000002CAA3F7A2092448F3E8985058..."
                },
                {
                  "coach": "006",
                  "flightRefRPH": "2",
                  "providerTicketNumber": "09244843A8985061",
                  "seat": "114",
                  "qrCodeData": "06291125133000002CAA3F7A209244843A8985061..."
                }
              ]
            }
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330058951",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 460.00,
          "paymentType": "4",
          "netAmount": 400.00
        },
        {
          "passengerName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "MARY"
            ],
            "middleName": [],
            "surname": "THOMSON",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "ADT",
            "tpaextensions": {
              "urls": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=MARY&lastName=THOMSON&departure=MKX&arrival=DMX https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=MARY&lastName=THOMSON&departure=DMX&arrival=MKX",
              "links": [
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=MARY&lastName=THOMSON&departure=MKX&arrival=DMX",
                  "rel" : "downloadTicket"
                },
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=MARY&lastName=THOMSON&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                }
              ],
              "couponProviderDetails": [
                {
                  "coach": "006",
                  "flightRefRPH": "1",
                  "providerTicketNumber": "09244812C8985059",
                  "seat": "119",
                  "qrCodeData": "06291125133000002CAA3F7A209244812C8985059..."
                },
                {
                  "coach": "006",
                  "flightRefRPH": "2",
                  "providerTicketNumber": "09244867D8985062",
                  "seat": "115",
                  "qrCodeData": "06291125133000002CAA3F7A209244867D8985062..."
                }
              ]
            }
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330058952",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 460.00,
          "paymentType": "4",
          "netAmount": 400.00
        },
        {
          "passengerName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "ELIZABETH LILY"
            ],
            "middleName": [],
            "surname": "ROBERTSON",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "CHD",
            "tpaextensions": {
              "urls": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=ELIZABETH&lastName=ROBERTSON&departure=MKX&arrival=DMX https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=ELIZABETH&lastName=ROBERTSON&departure=DMX&arrival=MKX",
              "links": [
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=ELIZABETH&lastName=ROBERTSON&departure=MKX&arrival=DMX",
                  "rel" : "downloadTicket"
                },
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=ELIZABETH&lastName=ROBERTSON&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                }
              ],
              "couponProviderDetails": [
                {
                  "coach": "006",
                  "flightRefRPH": "1",
                  "providerTicketNumber": "09244823E8985060",
                  "seat": "120",
                  "qrCodeData": "06291125133000002CAA3F7A209244823E8985060..."
                },
                {
                  "coach": "006",
                  "flightRefRPH": "2",
                  "providerTicketNumber": "09244878F8985063",
                  "seat": "116",
                  "qrCodeData": "06291125133000002CAA3F7A209244878F8985063..."
                }
              ]
            }
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330058953",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 230.00,
          "paymentType": "4",
          "netAmount": 200.00
        },
        {
          "passengerName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "PATRICIA"
            ],
            "middleName": [],
            "surname": "ANDERSON",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "CHD",
            "tpaextensions": {
              "urls": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=PATRICIA&lastName=ANDERSON&departure=MKX&arrival=DMX https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=PATRICIA&lastName=ANDERSON&departure=DMX&arrival=MKX",
              "links": [
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=PATRICIA&lastName=ANDERSON&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                },
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=PATRICIA&lastName=ANDERSON&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                }
              ],
              "couponProviderDetails": [
                {
                  "coach": "006",
                  "flightRefRPH": "1",
                  "providerTicketNumber": "09244834A8985064",
                  "seat": "121",
                  "qrCodeData": "06291125133000002CAA3F7A209244834A8985064..."
                },
                {
                  "coach": "006",
                  "flightRefRPH": "2",
                  "providerTicketNumber": "09244889B8985067",
                  "seat": "117",
                  "qrCodeData": "06291125133000002CAA3F7A209244889B8985067..."
                }
              ]
            }
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330058954",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 230.00,
          "paymentType": "4",
          "netAmount": 200.00
        },
        {
          "passengerName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "LINDA"
            ],
            "middleName": [],
            "surname": "SCOTT",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "INF",
            "tpaextensions": {
              "urls": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=LINDA&lastName=SCOTT&departure=MKX&arrival=DMX https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=LINDA&lastName=SCOTT&departure=DMX&arrival=MKX",
              "links": [
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=LINDA&lastName=SCOTT&departure=MKX&arrival=DMX",
                  "rel" : "downloadTicket"
                },
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=LINDA&lastName=SCOTT&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                }
              ],
              "couponProviderDetails": [
                {
                  "coach": "006",
                  "flightRefRPH": "1",
                  "providerTicketNumber": "09244845C8985065",
                  "seat": "122",
                  "qrCodeData": "06291125133000002CAA3F7A209244845C8985065..."
                },
                {
                  "coach": "006",
                  "flightRefRPH": "2",
                  "providerTicketNumber": "09244890D8985068",
                  "seat": "112",
                  "qrCodeData": "06291125133000002CAA3F7A209244890D8985068..."
                }
              ]
            }
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330058955",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 46.00,
          "paymentType": "4",
          "netAmount": 40.00
        },
        {
          "passengerName": {
            "namePrefix": [
              "MISS"
            ],
            "givenName": [
              "BARBARA BROWN"
            ],
            "middleName": [],
            "surname": "TAYLOR",
            "nameSuffix": [],
            "nameTitle": [],
            "passengerTypeCode": "INF",
            "tpaextensions": {
              "urls": "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=BARBARA&lastName=TAYLOR&departure=MKX&arrival=DMX https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=BARBARA&lastName=TAYLOR&departure=DMX&arrival=MKX",
              "links": [
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=BARBARA&lastName=TAYLOR&departure=MKX&arrival=DMX",
                  "rel" : "downloadTicket"
                },
                {
                  "href" : "https://test-api.worldticket.net/sms-gateway-service/tickets/confirmation/QN6HQV/download/passenger-segment?firstName=BARBARA&lastName=TAYLOR&departure=DMX&arrival=MKX",
                  "rel" : "downloadTicket"
                }
              ],
              "couponProviderDetails": [
                {
                  "coach": "006",
                  "flightRefRPH": "1",
                  "providerTicketNumber": "09244856E8985066",
                  "seat": "123",
                  "qrCodeData": "06291125133000002CAA3F7A209244856E8985066..."
                },
                {
                  "coach": "006",
                  "flightRefRPH": "2",
                  "providerTicketNumber": "09244801F8985069",
                  "seat": "113",
                  "qrCodeData": "06291125133000002CAA3F7A209244801F8985069..."
                }
              ]
            }
          },
          "conjunctiveTicket": [],
          "ticketNumber": "3333330058956",
          "type": "E_TICKET",
          "itemNumber": "",
          "totalAmount": 46.00,
          "paymentType": "4",
          "netAmount": 40.00
        }
      ],
      "timeStamp": "2024-07-03T08:43:25.130Z",
      "version": 2.001,
      "retransmissionIndicator": false
    }
  </pre>
</details>

#### Coupon Provider Details

Coupon provider details contain the information about the HHR ticket for a given passenger and segment.

| Field                                                   | Type   | Description |
|---------------------------------------------------------|--------|-------------|
| `couponProviderDetails[].flightRefRPH`                  | String | Reference to the flight segment of the coupon |
| `couponProviderDetails[].providerTicketNumber`          | String | HHR ticket number of the coupon |
| `couponProviderDetails[].coach`                         | String | Coach number |
| `couponProviderDetails[].seat`                          | String | Seat number |
| `couponProviderDetails[].qrCodeData`                    | String | QR code content of the HHR ticket |

Coupon provider details of named passenger will contain `qrCodeData`, the QR code content issued by HHR for that passenger and segment (one QR code per ticket coupon). Partners can render this value as a QR code, together with the booking and journey information, to build their own ticket confirmation without downloading the ticket document.
{% endcapture %}
{{ sar_document
  | replace: 'https://api.sar.worldticket.cloud', sar_profile.production_origin
  | replace: 'https://test-auth.worldticket.net', sar_profile.test_auth_origin
  | replace: 'https://test-api.worldticket.net', sar_profile.test_api_origin
  | replace: 'https://test.worldticket.net', sar_profile.test_gateway_origin
  | replace: 'https://api.worldticket.net', sar_profile.legacy_api_origin }}
