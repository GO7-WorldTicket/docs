---
layout: go7
title: Service List (ServiceList)
---

# Service List

`POST` `{NDC_GATEWAY_BASE_URL}/v21.3.5/ServiceList`

Obtain your assigned base URL and API key from GO7; see [Base URLs](../NDC_API.md#base-urls).

---

## Description

The Service List API returns ancillary services available for a selected offer or an existing order. Use it to retrieve optional services such as bags, meals, sports equipment, and other a la carte items before the customer confirms changes or adds extras.

## Workflow (NDC API guide)

**Step 5** ([workflow index](../NDC_API.md#ndc-for-offers--orders-workflow)). `POST …/ServiceList` · ancillary service lookup. **By offer:** use **AirShopping** offer IDs in `OfferRequest` (no prior OfferPrice required), then **OfferPrice** (flight + service, or flight + seat + service) → **OrderCreate** with payment (**instant pay**). **By order:** after **OrderCreate** (pay-later path), call with **`OrderRequest`**, then **OrderQuote** → **OrderChange**. Scenarios: **[`#servicelist-by-offer`](#servicelist-by-offer)**, **[`#servicelist-by-order`](#servicelist-by-order)**.

The response returns an **`ALaCarteOffer`** with service-priced `OfferItem` rows that can be used in downstream ancillary or change flows.

See [Authentication](../NDC_API.md#http-headers) for **`x-api-key`**.

## Request

### Headers

| Header | Purpose | Format | Required | Example |
|--------|---------|--------|----------|---------|
| `x-api-key` | API key for authenticating the request | String | Yes | `x-api-key: {x-api-key}` |
| `Content-Type` | Request body media type | `application/xml` or `application/xml;charset=UTF-8` | Yes | `Content-Type: application/xml` |

**Note:** The `x-api-key` alone identifies the caller; the gateway resolves the account from it.

## Request Body

The request body must be a valid `IATA_ServiceListRQ` XML document following IATA NDC v21.3.5 standard.

**Partner keys:** `DistributionChain` must name you: your Partner ID as `ParticipatingOrg/OrgID`, with the `OrgRole` your agreement allows. See [Partner identification (DistributionChain)](../NDC_API.md#partner-identification-distributionchain).

**Message attributes:** send `PayloadAttributes` with a fresh `CorrelationID` on every request — both are required. The gateway echoes the block back unchanged, and your `CorrelationID` comes back as `Error/ErrorID` if the request fails. See [Message attributes (PayloadAttributes)](../NDC_API.md#payload-attributes).

Provide exactly one of **`OfferRequest`** or **`OrderRequest`** inside **`ServiceListCoreRequest`**. Both request modes also support **`ResponseParameters`** such as currency and language.

### ServiceList — By offer
{: #servicelist-by-offer}

Use this mode when you already have an offer from **AirShopping** and need ancillary services for that itinerary. No prior **OfferPrice** is required.

<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;IATA_ServiceListRQ xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage"
                    xmlns:cns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes"&gt;
    &lt;DistributionChain&gt;
        &lt;cns:DistributionChainLink&gt;
            &lt;cns:Ordinal&gt;1&lt;/cns:Ordinal&gt;
            &lt;cns:OrgRole&gt;Seller&lt;/cns:OrgRole&gt;
            &lt;cns:ParticipatingOrg&gt;
                &lt;cns:Name&gt;Travel Agency XYZ123511&lt;/cns:Name&gt;
                &lt;cns:OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/cns:OrgID&gt;
            &lt;/cns:ParticipatingOrg&gt;
        &lt;/cns:DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;Request&gt;
        &lt;cns:ServiceListCoreRequest xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes"&gt;
            &lt;cns:OfferRequest&gt;
                &lt;cns:Offer&gt;
                    &lt;cns:OfferID&gt;30bdde1b-cbc1-41d5-a832-ef8b2a665321&lt;/cns:OfferID&gt;
                    &lt;cns:OfferItem&gt;
                        &lt;cns:OfferItemID&gt;0bc734ea-8d1b-459f-978a-afcd9b257ec0:01484b6d-50d2-41a7-8dd3-5380baab9322&lt;/cns:OfferItemID&gt;
                    &lt;/cns:OfferItem&gt;
                    &lt;cns:OwnerCode&gt;VS&lt;/cns:OwnerCode&gt;
                &lt;/cns:Offer&gt;
            &lt;/cns:OfferRequest&gt;
        &lt;/cns:ServiceListCoreRequest&gt;
        &lt;cns:ResponseParameters&gt;
            &lt;cns:CurParameter&gt;
                &lt;cns:CurCode&gt;USD&lt;/cns:CurCode&gt;
            &lt;/cns:CurParameter&gt;
            &lt;cns:LangUsage&gt;
                &lt;cns:LangCode&gt;en&lt;/cns:LangCode&gt;
            &lt;/cns:LangUsage&gt;
        &lt;/cns:ResponseParameters&gt;
    &lt;/Request&gt;
&lt;/IATA_ServiceListRQ&gt;
</code></pre>

</details>

### ServiceList — By order
{: #servicelist-by-order}

Use this mode for an existing booking when ancillary pricing must be based on the order and its order items.

<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;IATA_ServiceListRQ xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage"
                    xmlns:cns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes"&gt;
    &lt;DistributionChain&gt;
        &lt;cns:DistributionChainLink&gt;
            &lt;cns:Ordinal&gt;1&lt;/cns:Ordinal&gt;
            &lt;cns:OrgRole&gt;Seller&lt;/cns:OrgRole&gt;
            &lt;cns:ParticipatingOrg&gt;
                &lt;cns:Name&gt;Travel Agency XYZ123511&lt;/cns:Name&gt;
                &lt;cns:OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/cns:OrgID&gt;
            &lt;/cns:ParticipatingOrg&gt;
        &lt;/cns:DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;Request&gt;
        &lt;cns:ServiceListCoreRequest xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes"&gt;
            &lt;cns:OrderRequest&gt;
                &lt;cns:Order&gt;
                    &lt;cns:OrderID&gt;754555bf-d24f-4c85-b234-4b4f00db837f&lt;/cns:OrderID&gt;
                    &lt;cns:OrderItem&gt;
                        &lt;cns:OrderItemID&gt;7dbfaecf-4938-4daa-bcff-410496261bc9&lt;/cns:OrderItemID&gt;
                    &lt;/cns:OrderItem&gt;
                    &lt;cns:OwnerCode&gt;VS&lt;/cns:OwnerCode&gt;
                &lt;/cns:Order&gt;
            &lt;/cns:OrderRequest&gt;
        &lt;/cns:ServiceListCoreRequest&gt;
        &lt;cns:ResponseParameters&gt;
            &lt;cns:CurParameter&gt;
                &lt;cns:CurCode&gt;USD&lt;/cns:CurCode&gt;
            &lt;/cns:CurParameter&gt;
            &lt;cns:LangUsage&gt;
                &lt;cns:LangCode&gt;en&lt;/cns:LangCode&gt;
            &lt;/cns:LangUsage&gt;
        &lt;/cns:ResponseParameters&gt;
    &lt;/Request&gt;
&lt;/IATA_ServiceListRQ&gt;
</code></pre>

</details>

## Response

### Success Response (200 OK)

Returns an `IATA_ServiceListRS` XML document containing `DataLists` and an `ALaCarteOffer` with service-priced offer items. The example below reflects the offer-based fixture; order-based responses use the same structure but return a reshop offer generated from the order context.

<details>
<summary>Response Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;ns2:IATA_ServiceListRS xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot; xmlns:ns2=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot;&gt;
    &lt;ns2:Response&gt;
        &lt;DataLists&gt;
            &lt;DatedMarketingSegmentList&gt;
                &lt;DatedMarketingSegment&gt;
                    &lt;Arrival&gt;
                        &lt;AircraftScheduledDateTime&gt;2026-03-19T14:30:00&lt;/AircraftScheduledDateTime&gt;
                        &lt;IATA_LocationCode&gt;AAC&lt;/IATA_LocationCode&gt;
                    &lt;/Arrival&gt;
                    &lt;CarrierDesigCode&gt;DX&lt;/CarrierDesigCode&gt;
                    &lt;DatedMarketingSegmentId&gt;DMS1&lt;/DatedMarketingSegmentId&gt;
                    &lt;DatedOperatingSegmentRefId&gt;DOS1&lt;/DatedOperatingSegmentRefId&gt;
                    &lt;Dep&gt;
                        &lt;AircraftScheduledDateTime&gt;2026-03-19T12:30:00&lt;/AircraftScheduledDateTime&gt;
                        &lt;IATA_LocationCode&gt;AAL&lt;/IATA_LocationCode&gt;
                    &lt;/Dep&gt;
                    &lt;MarketingCarrierFlightNumberText&gt;DX7879&lt;/MarketingCarrierFlightNumberText&gt;
                &lt;/DatedMarketingSegment&gt;
            &lt;/DatedMarketingSegmentList&gt;
            &lt;DatedOperatingSegmentList&gt;
                &lt;DatedOperatingSegment&gt;
                    &lt;CarrierDesigCode&gt;DX&lt;/CarrierDesigCode&gt;
                    &lt;DatedOperatingSegmentId&gt;DOS1&lt;/DatedOperatingSegmentId&gt;
                    &lt;OperatingCarrierFlightNumberText&gt;DX7879&lt;/OperatingCarrierFlightNumberText&gt;
                &lt;/DatedOperatingSegment&gt;
            &lt;/DatedOperatingSegmentList&gt;
            &lt;OriginDestList&gt;
                &lt;OriginDest&gt;
                    &lt;DestCode&gt;AAC&lt;/DestCode&gt;
                    &lt;OriginCode&gt;AAL&lt;/OriginCode&gt;
                    &lt;OriginDestID&gt;OD1&lt;/OriginDestID&gt;
                    &lt;PaxJourneyRefID&gt;JOUR1&lt;/PaxJourneyRefID&gt;
                &lt;/OriginDest&gt;
            &lt;/OriginDestList&gt;
            &lt;PaxJourneyList&gt;
                &lt;PaxJourney&gt;
                    &lt;Duration&gt;PT1H&lt;/Duration&gt;
                    &lt;PaxJourneyID&gt;JOUR1&lt;/PaxJourneyID&gt;
                    &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                &lt;/PaxJourney&gt;
            &lt;/PaxJourneyList&gt;
            &lt;PaxList&gt;
                &lt;Pax&gt;
                    &lt;PaxID&gt;PAX1&lt;/PaxID&gt;
                    &lt;PTC&gt;ADT&lt;/PTC&gt;
                &lt;/Pax&gt;
            &lt;/PaxList&gt;
            &lt;PaxSegmentList&gt;
                &lt;PaxSegment&gt;
                    &lt;DatedMarketingSegmentRefId&gt;DMS1&lt;/DatedMarketingSegmentRefId&gt;
                    &lt;MarketingCarrierRBD_Code&gt;DX&lt;/MarketingCarrierRBD_Code&gt;
                    &lt;OperatingCarrierRBD_Code&gt;DX&lt;/OperatingCarrierRBD_Code&gt;
                    &lt;PaxSegmentID&gt;SEG1&lt;/PaxSegmentID&gt;
                &lt;/PaxSegment&gt;
            &lt;/PaxSegmentList&gt;
            &lt;PriceClassList&gt;
                &lt;PriceClass&gt;
                    &lt;Name&gt;Economy&lt;/Name&gt;
                    &lt;PriceClassID&gt;PC1&lt;/PriceClassID&gt;
                &lt;/PriceClass&gt;
            &lt;/PriceClassList&gt;
            &lt;ServiceDefinitionList&gt;
                &lt;ServiceDefinition&gt;
                    &lt;Name&gt;Cykler - OddSize&lt;/Name&gt;
                    &lt;ServiceDefinitionID&gt;SD1&lt;/ServiceDefinitionID&gt;
                &lt;/ServiceDefinition&gt;
                &lt;ServiceDefinition&gt;
                    &lt;Name&gt;Skiudstyr - OddSize&lt;/Name&gt;
                    &lt;ServiceDefinitionID&gt;SD2&lt;/ServiceDefinitionID&gt;
                &lt;/ServiceDefinition&gt;
                &lt;ServiceDefinition&gt;
                    &lt;Name&gt;food - Food&lt;/Name&gt;
                    &lt;ServiceDefinitionID&gt;SD4&lt;/ServiceDefinitionID&gt;
                &lt;/ServiceDefinition&gt;
            &lt;/ServiceDefinitionList&gt;
        &lt;/DataLists&gt;
        &lt;ALaCarteOffer&gt;
            &lt;OfferID&gt;30bdde1b-cbc1-41d5-a832-ef8b2a665321&lt;/OfferID&gt;
            &lt;OfferItem&gt;
                &lt;Eligibility&gt;
                    &lt;PaxRefID&gt;PAX1&lt;/PaxRefID&gt;
                    &lt;OfferFlightAssociations&gt;
                        &lt;PaxSegmentReferences&gt;
                            &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                        &lt;/PaxSegmentReferences&gt;
                    &lt;/OfferFlightAssociations&gt;
                &lt;/Eligibility&gt;
                &lt;OfferItemID&gt;37bfec30-d49b-401a-84a7-7249f97cd949&lt;/OfferItemID&gt;
                &lt;Service&gt;
                    &lt;ServiceDefinitionRefID&gt;SD1&lt;/ServiceDefinitionRefID&gt;
                    &lt;ServiceID&gt;SV1&lt;/ServiceID&gt;
                &lt;/Service&gt;
                &lt;UnitPrice&gt;
                    &lt;BaseAmount CurCode=&quot;USD&quot;&gt;6.79&lt;/BaseAmount&gt;
                    &lt;TaxSummary&gt;
                        &lt;TotalTaxAmount CurCode=&quot;USD&quot;&gt;0.0&lt;/TotalTaxAmount&gt;
                    &lt;/TaxSummary&gt;
                    &lt;TotalAmount CurCode=&quot;USD&quot;&gt;6.79&lt;/TotalAmount&gt;
                &lt;/UnitPrice&gt;
            &lt;/OfferItem&gt;
            &lt;OfferItem&gt;
                &lt;Eligibility&gt;
                    &lt;PaxRefID&gt;PAX1&lt;/PaxRefID&gt;
                    &lt;OfferFlightAssociations&gt;
                        &lt;PaxSegmentReferences&gt;
                            &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                        &lt;/PaxSegmentReferences&gt;
                    &lt;/OfferFlightAssociations&gt;
                &lt;/Eligibility&gt;
                &lt;OfferItemID&gt;11e58f1e-37d4-4ac5-8543-e703867f9c5b&lt;/OfferItemID&gt;
                &lt;Service&gt;
                    &lt;ServiceDefinitionRefID&gt;SD2&lt;/ServiceDefinitionRefID&gt;
                    &lt;ServiceID&gt;SV2&lt;/ServiceID&gt;
                &lt;/Service&gt;
                &lt;UnitPrice&gt;
                    &lt;BaseAmount CurCode=&quot;USD&quot;&gt;13.58&lt;/BaseAmount&gt;
                    &lt;TaxSummary&gt;
                        &lt;TotalTaxAmount CurCode=&quot;USD&quot;&gt;0.0&lt;/TotalTaxAmount&gt;
                    &lt;/TaxSummary&gt;
                    &lt;TotalAmount CurCode=&quot;USD&quot;&gt;13.58&lt;/TotalAmount&gt;
                &lt;/UnitPrice&gt;
            &lt;/OfferItem&gt;
            &lt;TotalPrice&gt;
                &lt;BaseAmount CurCode=&quot;USD&quot;&gt;325.44&lt;/BaseAmount&gt;
                &lt;TaxSummary&gt;
                    &lt;TotalTaxAmount CurCode=&quot;USD&quot;&gt;0.0&lt;/TotalTaxAmount&gt;
                &lt;/TaxSummary&gt;
                &lt;TotalAmount CurCode=&quot;USD&quot;&gt;325.44&lt;/TotalAmount&gt;
            &lt;/TotalPrice&gt;
        &lt;/ALaCarteOffer&gt;
    &lt;/ns2:Response&gt;
&lt;/ns2:IATA_ServiceListRS&gt;
</code></pre>

</details>

### Error Responses

#### 400 Bad Request

Invalid request format or missing required fields.

<details>
<summary>Response Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;ErrorResponse&gt;
    &lt;Error&gt;
        &lt;Code&gt;400&lt;/Code&gt;
        &lt;Message&gt;Bad Request - Invalid request format or missing required fields&lt;/Message&gt;
        &lt;Details&gt;Request validation failed: Missing required field 'Request.ServiceListCoreRequest'&lt;/Details&gt;
    &lt;/Error&gt;
&lt;/ErrorResponse&gt;
</code></pre>

</details>

#### Other errors

| Situation | IATA code | HTTP | Notes |
|-----------|-----------|------|-------|
| Your Partner Agreement does not allow services | `915` "No action - cannot support function" | `403` | The text names the capability and may include a reference code such as `PA-ANC-001`. |
| Offer or order not found, expired, not issued to your account, or not eligible | `913` "Item/data not found" | `404`, `410` or `422` | An offer or order that was not issued to you answers `404`. |
| Invalid request | `12` "Invalid value" | `400` | Field details are included where available. |
| Any other failure | `911` | `5xx` (`403` if the partner ID in your access token is not valid) | Retry later; contact support if it persists. |

A `ServiceList` with no services available still returns `913`.


## Code Examples

=== "Curl"

    ```bash
    curl -X POST {NDC_GATEWAY_BASE_URL}/v21.3.5/ServiceList \
      -H "x-api-key: your-api-key-here" \
      -H "Content-Type: application/xml" \
      -d @servicelist-request-offer.xml
    ```

## Notes

1. `ServiceListCoreRequest` must contain either `OfferRequest` or `OrderRequest`; the gateway branches on that choice.
2. Offer-based lookups use `OfferID` plus one or more `OfferItemID` values from the upstream offer context. This request can only be used to get information about the offer.
3. Order-based lookups use `OrderID` and `OrderItemID` values from the existing booking and return a reshop-style ancillary offer.
4. `ResponseParameters` controls output preferences such as currency (`CurCode`) and language (`LangCode`).
