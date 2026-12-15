---
layout: go7
title: Order Change (OrderChange)
---

# Order Change

`POST` `{NDC_GATEWAY_BASE_URL}/v21.3.5/OrderChange`

Obtain your assigned base URL and API key from GO7; see [Base URLs](../NDC_API.md#base-urls).

---

## Description

The Order Change API processes modifications to existing orders. It can be used to:
- Process payment for on-hold (DRAFT status) bookings
- Rebook flights with new offers
- Cancel a whole booking or one or more segments ([Cancel a whole booking or a segment](#orderchange-cancel))
- Add or remove services

The API validates the order status, processes the changes, and returns the updated order details.

**Partner note — refresh `PaxID` before the next process:** after a successful `OrderChange`, `PaxID` values in the response may differ from earlier responses. If the integration continues (another payment, add seat/SSR, reshop, or another change), call **[OrderRetrieve](orderretrieve.md)** first and use the current `PaxList/Pax/PaxID` (and related refs) from that response. Do not reuse `PaxID` from a previous `OrderCreateRS` or `OrderChangeRS`. Multi-step example: `OrderChange` (add SSR) → `OrderRetrieve` → `OrderChange` (payment).

## Workflow (NDC API guide)

**Step 9** ([workflow index](../NDC_API.md#ndc-for-offers--orders-workflow)). `POST …/OrderChange` · settle payment on **`DRAFT`**, or **`ChangeOrderChoice`** + **`PaymentFunctions`** after a quote ([**Rebook with New Offers**](#orderchange-rebook)). After success, call **OrderRetrieve** before the next process. Fragments: **[`#orderchange-payment-on-hold`](#orderchange-payment-on-hold)**, **[`#orderchange-payment-credit`](#orderchange-payment-credit)**, **[`#orderchange-payment-debit-credit-account`](#orderchange-payment-debit-credit-account)**, **[`#orderchange-payment-credit-card`](#orderchange-payment-credit-card)**, **[`#orderchange-rebook`](#orderchange-rebook)**, **[`#orderchange-rebook-seat-with-payment`](#orderchange-rebook-seat-with-payment)**, **[`#orderchange-rebook-ancillary-with-payment`](#orderchange-rebook-ancillary-with-payment)**, **[`#orderchange-cancel`](#orderchange-cancel)**.

See [Authentication](../NDC_API.md#http-headers) for **`x-api-key`** on gateway XML calls.

## Request

### Headers

| Header | Purpose | Format | Required | Example |
|--------|---------|--------|----------|---------|
| `x-api-key` | API key for authenticating the request | String | Yes | `x-api-key: {x-api-key}` |
| `Content-Type` | Request body media type | `application/xml` or `application/xml;charset=UTF-8` | Yes | `Content-Type: application/xml` |

**Note:** The `x-api-key` alone identifies the caller; the gateway resolves the account from it.

## Request Body

The request body must be a valid `IATA_OrderChangeRQ` XML document following IATA NDC v21.3.5 standard.

**Partner keys:** `DistributionChain` must name you: your Partner ID as `ParticipatingOrg/OrgID`, with the `OrgRole` your agreement allows. See [Partner identification (DistributionChain)](../NDC_API.md#partner-identification-distributionchain).

**Message attributes:** send `PayloadAttributes` with a fresh `CorrelationID` on every request — both are required. The gateway echoes the block back unchanged, and your `CorrelationID` comes back as `Error/ErrorID` if the request fails. See [Message attributes (PayloadAttributes)](../NDC_API.md#payload-attributes).

### Process Payment for On-Hold Booking
{: #orderchange-payment-on-hold}
<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;IATA_OrderChangeRQ
        xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot;&gt;
    &lt;DistributionChain&gt;
        &lt;DistributionChainLink xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;Ordinal&gt;1&lt;/Ordinal&gt;
            &lt;OrgRole&gt;Seller&lt;/OrgRole&gt;
            &lt;ParticipatingOrg&gt;
                &lt;Name&gt;Travel Agency XYZ&lt;/Name&gt;
                &lt;OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/OrgID&gt;
            &lt;/ParticipatingOrg&gt;
        &lt;/DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;PayloadAttributes&gt;
        &lt;CorrelationID xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;{{$randomUUID}}&lt;/CorrelationID&gt;
        &lt;Timestamp xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;2025-12-30T11:59:48.784+07:00&lt;/Timestamp&gt;
        &lt;TrxID xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;TRX-123456789&lt;/TrxID&gt;
        &lt;VersionNumber xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;21.3&lt;/VersionNumber&gt;
    &lt;/PayloadAttributes&gt;
    &lt;POS&gt;
        &lt;Country xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;CountryCode&gt;FR&lt;/CountryCode&gt;
        &lt;/Country&gt;
    &lt;/POS&gt;
    &lt;Request&gt;
        &lt;Order xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;OrderID&gt;d14a8d0c-74a6-4c3c-801b-8f9e17cf21c6&lt;/OrderID&gt;
            &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
        &lt;/Order&gt;
        &lt;PaymentFunctions xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;PaymentMethodCriteria&gt;
                &lt;PaymentCriteriaAddlInfo&gt;
                    &lt;PaymentOtherMethodAddlInfo&gt;
                        &lt;Remark&gt;
                            &lt;RemarkText&gt;ACCOUNT_REF:{{debitCreditAccount}}&lt;/RemarkText&gt;
                        &lt;/Remark&gt;
                    &lt;/PaymentOtherMethodAddlInfo&gt;
                &lt;/PaymentCriteriaAddlInfo&gt;
                &lt;PaymentTypeCode&gt;OT&lt;/PaymentTypeCode&gt;
            &lt;/PaymentMethodCriteria&gt;
            &lt;PaymentProcessingDetails&gt;
                &lt;Amount CurCode=&quot;USD&quot;&gt;122.19&lt;/Amount&gt;
                &lt;PaymentMethod&gt;
                    &lt;OfflinePayment&gt;
                        &lt;PaymentTypeCode&gt;OT&lt;/PaymentTypeCode&gt;
                    &lt;/OfflinePayment&gt;
                &lt;/PaymentMethod&gt;
            &lt;/PaymentProcessingDetails&gt;
        &lt;/PaymentFunctions&gt;
    &lt;/Request&gt;
&lt;/IATA_OrderChangeRQ&gt;
</code></pre>

</details>

### Rebook seat with payment
{: #orderchange-rebook-seat-with-payment}

Use this pattern for the **order flow** when accepting a quoted seat offer and paying for the seat in the same `OrderChange` call. The seat coordinates are carried in **`SelectedSeat`** under **`SelectedOfferItem`**.

<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;
&lt;IATA_OrderChangeRQ xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage" xmlns:cns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes" xmlns:ns3="http://www.w3.org/2000/09/xmldsig#"&gt;
    &lt;DistributionChain&gt;
        &lt;cns:DistributionChainLink&gt;
            &lt;cns:Ordinal&gt;1&lt;/cns:Ordinal&gt;
            &lt;cns:OrgRole&gt;Seller&lt;/cns:OrgRole&gt;
            &lt;cns:ParticipatingOrg&gt;
                &lt;cns:Name&gt;Travel Agency XYZ&lt;/cns:Name&gt;
                &lt;cns:OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/cns:OrgID&gt;
            &lt;/cns:ParticipatingOrg&gt;
        &lt;/cns:DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;Request&gt;
        &lt;cns:ChangeOrderChoice&gt;
            &lt;cns:AcceptSelectedQuotedOfferList&gt;
                &lt;cns:SelectedPricedOffer&gt;
                    &lt;cns:OfferRefID&gt;adf092ce-5a43-490d-bd62-d023cb93cbc2&lt;/cns:OfferRefID&gt;
                    &lt;cns:OwnerCode&gt;VS&lt;/cns:OwnerCode&gt;
                    &lt;cns:SelectedOfferItem&gt;
                        &lt;cns:OfferItemRefID&gt;2c51f497-c470-4961-ab0a-aee6c8f4ef6f&lt;/cns:OfferItemRefID&gt;
                        &lt;cns:PaxRefID&gt;PAX1&lt;/cns:PaxRefID&gt;
                        &lt;cns:SelectedSeat&gt;
                            &lt;cns:ColumnID&gt;A&lt;/cns:ColumnID&gt;
                            &lt;cns:SeatRowNumber&gt;3&lt;/cns:SeatRowNumber&gt;
                        &lt;/cns:SelectedSeat&gt;
                    &lt;/cns:SelectedOfferItem&gt;
                &lt;/cns:SelectedPricedOffer&gt;
            &lt;/cns:AcceptSelectedQuotedOfferList&gt;
        &lt;/cns:ChangeOrderChoice&gt;
        &lt;cns:Order&gt;
            &lt;cns:OrderID&gt;4f43a321-8324-4061-bbcf-eba6d541c3a8&lt;/cns:OrderID&gt;
            &lt;cns:OwnerCode&gt;VS&lt;/cns:OwnerCode&gt;
        &lt;/cns:Order&gt;
        &lt;cns:PaymentFunctions&gt;
            &lt;cns:PaymentMethodCriteria&gt;
                &lt;cns:PaymentCriteriaAddlInfo&gt;
                    &lt;cns:PaymentOtherMethodAddlInfo&gt;
                        &lt;cns:Remark&gt;
                            &lt;cns:RemarkText&gt;ACCOUNT_REF:{{debitCreditAccount}}&lt;/cns:RemarkText&gt;
                        &lt;/cns:Remark&gt;
                    &lt;/cns:PaymentOtherMethodAddlInfo&gt;
                &lt;/cns:PaymentCriteriaAddlInfo&gt;
                &lt;cns:PaymentTypeCode&gt;OT&lt;/cns:PaymentTypeCode&gt;
            &lt;/cns:PaymentMethodCriteria&gt;
            &lt;cns:PaymentProcessingDetails&gt;
                &lt;cns:Amount CurCode="USD"&gt;15.0&lt;/cns:Amount&gt;
                &lt;cns:PaymentMethod&gt;
                    &lt;cns:OfflinePayment&gt;
                        &lt;cns:PaymentTypeCode&gt;OT&lt;/cns:PaymentTypeCode&gt;
                    &lt;/cns:OfflinePayment&gt;
                &lt;/cns:PaymentMethod&gt;
            &lt;/cns:PaymentProcessingDetails&gt;
        &lt;/cns:PaymentFunctions&gt;
    &lt;/Request&gt;
&lt;/IATA_OrderChangeRQ&gt;
</code></pre>

</details>

### Rebook ancillary with payment
{: #orderchange-rebook-ancillary-with-payment}

Use this pattern for the **order flow** when accepting a quoted ancillary offer such as bags or other services and paying in the same `OrderChange` call. The ancillary quantity is carried in **`SelectedALaCarteOfferItem`** under **`SelectedOfferItem`**.

<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;
&lt;IATA_OrderChangeRQ xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage" xmlns:cns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes" xmlns:ns3="http://www.w3.org/2000/09/xmldsig#"&gt;
    &lt;DistributionChain&gt;
        &lt;cns:DistributionChainLink&gt;
            &lt;cns:Ordinal&gt;1&lt;/cns:Ordinal&gt;
            &lt;cns:OrgRole&gt;Seller&lt;/cns:OrgRole&gt;
            &lt;cns:ParticipatingOrg&gt;
                &lt;cns:Name&gt;Travel Agency XYZ&lt;/cns:Name&gt;
                &lt;cns:OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/cns:OrgID&gt;
            &lt;/cns:ParticipatingOrg&gt;
        &lt;/cns:DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;Request&gt;
        &lt;cns:ChangeOrderChoice&gt;
            &lt;cns:AcceptSelectedQuotedOfferList&gt;
                &lt;cns:SelectedPricedOffer&gt;
                    &lt;cns:OfferRefID&gt;646f2456-2572-41da-9c1c-0d77faafaf0c&lt;/cns:OfferRefID&gt;
                    &lt;cns:OwnerCode&gt;VS&lt;/cns:OwnerCode&gt;
                    &lt;cns:SelectedOfferItem&gt;
                        &lt;cns:OfferItemRefID&gt;9eebe2da-2c70-4fca-ac7d-eaafe9725414&lt;/cns:OfferItemRefID&gt;
                        &lt;cns:PaxRefID&gt;PAX1&lt;/cns:PaxRefID&gt;
                        &lt;cns:SelectedALaCarteOfferItem&gt;
                            &lt;cns:Qty&gt;1&lt;/cns:Qty&gt;
                        &lt;/cns:SelectedALaCarteOfferItem&gt;
                    &lt;/cns:SelectedOfferItem&gt;
                &lt;/cns:SelectedPricedOffer&gt;
            &lt;/cns:AcceptSelectedQuotedOfferList&gt;
        &lt;/cns:ChangeOrderChoice&gt;
        &lt;cns:Order&gt;
            &lt;cns:OrderID&gt;4f43a321-8324-4061-bbcf-eba6d541c3a8&lt;/cns:OrderID&gt;
            &lt;cns:OwnerCode&gt;VS&lt;/cns:OwnerCode&gt;
        &lt;/cns:Order&gt;
        &lt;cns:PaymentFunctions&gt;
            &lt;cns:PaymentMethodCriteria&gt;
                &lt;cns:PaymentCriteriaAddlInfo&gt;
                    &lt;cns:PaymentOtherMethodAddlInfo&gt;
                        &lt;cns:Remark&gt;
                            &lt;cns:RemarkText&gt;ACCOUNT_REF:{{debitCreditAccount}}&lt;/cns:RemarkText&gt;
                        &lt;/cns:Remark&gt;
                    &lt;/cns:PaymentOtherMethodAddlInfo&gt;
                &lt;/cns:PaymentCriteriaAddlInfo&gt;
                &lt;cns:PaymentTypeCode&gt;OT&lt;/cns:PaymentTypeCode&gt;
            &lt;/cns:PaymentMethodCriteria&gt;
            &lt;cns:PaymentProcessingDetails&gt;
                &lt;cns:Amount CurCode="USD"&gt;6.79&lt;/cns:Amount&gt;
                &lt;cns:PaymentMethod&gt;
                    &lt;cns:OfflinePayment&gt;
                        &lt;cns:PaymentTypeCode&gt;OT&lt;/cns:PaymentTypeCode&gt;
                    &lt;/cns:OfflinePayment&gt;
                &lt;/cns:PaymentMethod&gt;
            &lt;/cns:PaymentProcessingDetails&gt;
        &lt;/cns:PaymentFunctions&gt;
    &lt;/Request&gt;
&lt;/IATA_OrderChangeRQ&gt;
</code></pre>

</details>

Same **`Order`** + **`PaymentFunctions`** envelope as above; only **`PaymentTypeCode`** differs (confirm codes with your airline / PADIS mapping).

### Payment with credit (`OfflinePayment`)
{: #orderchange-payment-credit}

```xml
<OfflinePayment>
    <PaymentTypeCode>CC</PaymentTypeCode>
</OfflinePayment>
```

### Payment with debit/credit account
{: #orderchange-payment-debit-credit-account}

Use this path to pay with a **debit/credit account**. Put the account reference in `RemarkText`, labelled `ACCOUNT_REF:<value>`. Use `PaymentTypeCode` `OT` on both `PaymentMethodCriteria` and `PaymentProcessingDetails` (`OfflinePayment` is the NDC schema container for this payment type).

Value: AeroCRS takes the agency ID (`ACCOUNT_REF:71138`; `ACCOUNT_REF:71138-EUR` selects the EUR sub-account), SMS takes the deposit account name (`ACCOUNT_REF:<deposit account name>`). The prefix is required and matched ignoring letter case; whitespace around the value is trimmed. A bare value without the prefix is rejected with an NDC error. If there are several `Remark` elements, the first one carrying the prefix is used and the others are treated as free text.

**Breaking change (GH-8878):** partners that previously sent a bare account value must add the `ACCOUNT_REF:` prefix.

```xml
<ns2:PaymentFunctions>
    <ns2:PaymentMethodCriteria>
        <ns2:PaymentCriteriaAddlInfo>
            <ns2:PaymentOtherMethodAddlInfo>
                <ns2:Remark>
                    <ns2:RemarkText>ACCOUNT_REF:{{debitCreditAccount}}</ns2:RemarkText>
                </ns2:Remark>
            </ns2:PaymentOtherMethodAddlInfo>
        </ns2:PaymentCriteriaAddlInfo>
        <ns2:PaymentTypeCode>OT</ns2:PaymentTypeCode>
    </ns2:PaymentMethodCriteria>
    <ns2:PaymentProcessingDetails>
        <ns2:Amount CurCode="{{totalCurCode}}">{{totalPrice}}</ns2:Amount>
        <ns2:PaymentMethod>
            <ns2:OfflinePayment>
                <ns2:PaymentTypeCode>OT</ns2:PaymentTypeCode>
            </ns2:OfflinePayment>
        </ns2:PaymentMethod>
    </ns2:PaymentProcessingDetails>
</ns2:PaymentFunctions>
```

**AeroCRS airlines (deposit account).** The account is your agency's deposit. Put the AeroCRS **agency ID** that owns the deposit in `RemarkText` as `ACCOUNT_REF:<agency ID>`, for example `ACCOUNT_REF:71138`. The ID alone pays from the deposit in the booking currency; `ACCOUNT_REF:<agency ID>-<currency code>`, for example `ACCOUNT_REF:71138-EUR`, pays from the agency's deposit in that currency.

AeroCRS accepts the payment only if the order was created with `SalesAgentID`, an agent user of that agency, on your own `DistributionChainLink` in [`OrderCreate`](ordercreate.md#ordercreate-deposit-payment). `SalesAgentID` sent on `OrderChange` is ignored, so it cannot be added to an existing order. The airline must have enabled deposit payment for you; ask the airline or GO7 support. See [Sales agent (SalesAgentID)](../NDC_API.md#partner-sales-agent).

### Payment with credit card (`PaymentCard`) — PCI Proxy
{: #orderchange-payment-credit-card}

Use this path for **online credit card** payment with 3DS. Post `IATA_OrderChangeRQ` to the **PCI Filter Push** URL (not the normal NDC Gateway `…/OrderChange` host). PCI tokenizes card fields and forwards the same request to the gateway.

**Remark:** Online credit card payment **requires a 3DS Authenticate Result**. Include `PaymentCard/SecurePaymentVersion2` (for example `AuthenticationValue`, `ElectronicCommerceInd`, `DirectoryServerTrxID`, `TrxStatusText`) and `PaymentRefID` (PCI `transactionId` from 3DS init). Requests without a successful 3DS authenticate result are not supported.

**Endpoint:** `POST https://{pci-proxy}/v1/push/{uniquePushKey}`  
**Headers:** `pci-proxy-api-key`, `Content-Type: application/xml` (plus `x-api-key` as required by your PCI dashboard forward configuration).

**PCI Filter Push:** tokenize `CardNumber`, `CardSecurityCode`, and `ExpirationDate`. Pass through `SecurePaymentVersion2` and `PaymentRefID` (PCI `transactionId` from 3DS init) unchanged.

**Request payload**

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<IATA_OrderChangeRQ
        xmlns="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage"
        xmlns:ns2="http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes"
        xmlns:ns3="http://www.w3.org/2000/09/xmldsig#">
    <DistributionChain>
        <ns2:DistributionChainLink>
            <ns2:Ordinal>1</ns2:Ordinal>
            <ns2:OrgRole>Seller</ns2:OrgRole>
            <ns2:ParticipatingOrg>
                <ns2:Name>Travel Agency XYZ</ns2:Name>
                <ns2:OrgID>7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b</ns2:OrgID>
            </ns2:ParticipatingOrg>
        </ns2:DistributionChainLink>
    </DistributionChain>
    <PayloadAttributes>
        <ns2:CorrelationID>{{$randomUUID}}</ns2:CorrelationID>
        <ns2:Timestamp>{{today_th}}</ns2:Timestamp>
        <ns2:TrxID>TRX-123456790</ns2:TrxID>
        <ns2:VersionNumber>21.3</ns2:VersionNumber>
    </PayloadAttributes>
    <POS>
        <ns2:Country>
            <ns2:CountryCode>FR</ns2:CountryCode>
        </ns2:Country>
    </POS>
    <Request>
        <ns2:Order>
            <ns2:OrderID>{{orderId}}</ns2:OrderID>
            <ns2:OwnerCode>W2</ns2:OwnerCode>
        </ns2:Order>
        <ns2:PaymentFunctions>
            <ns2:PaymentProcessingDetails>
                <ns2:Amount CurCode="{{totalCurCode}}">{{totalPrice}}</ns2:Amount>
                <ns2:PaymentMethod>
                    <ns2:PaymentCard>
                        <ns2:CardBrandCode>{{visa_brandCode}}</ns2:CardBrandCode>
                        <ns2:CardHolderName>JANE DOE</ns2:CardHolderName>
                        <!-- PCI Filter Push: tokenize these three fields -->
                        <ns2:CardNumber>4242424242424242</ns2:CardNumber>
                        <ns2:CardSecurityCode>123</ns2:CardSecurityCode>
                        <ns2:ExpirationDate>0628</ns2:ExpirationDate>
                        <!-- 3DS result — pass through, do not tokenize -->
                        <ns2:SecurePaymentVersion2>
                            <ns2:AuthenticationValue>{{pci_3d_cavv}}</ns2:AuthenticationValue>
                            <ns2:DirectoryServerTrxID>{{pci_3d_threeDSTransactionId}}</ns2:DirectoryServerTrxID>
                            <ns2:ElectronicCommerceInd>{{pci_3d_eci}}</ns2:ElectronicCommerceInd>
                            <ns2:ProgramProtocolText>2.2.0</ns2:ProgramProtocolText>
                            <ns2:TrxStatusText>Y</ns2:TrxStatusText>
                        </ns2:SecurePaymentVersion2>
                    </ns2:PaymentCard>
                </ns2:PaymentMethod>
                <!-- PCI transactionId from 3DS init — pass through, do not tokenize -->
                <ns2:PaymentRefID>251120183950618353</ns2:PaymentRefID>
            </ns2:PaymentProcessingDetails>
        </ns2:PaymentFunctions>
    </Request>
</IATA_OrderChangeRQ>
```

### Rebook with New Offers
{: #orderchange-rebook}
<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;IATA_OrderChangeRQ
        xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot;&gt;
    &lt;DistributionChain&gt;
        &lt;DistributionChainLink xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;Ordinal&gt;1&lt;/Ordinal&gt;
            &lt;OrgRole&gt;Seller&lt;/OrgRole&gt;
            &lt;ParticipatingOrg&gt;
                &lt;Name&gt;Travel Agency XYZ&lt;/Name&gt;
                &lt;OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/OrgID&gt;
            &lt;/ParticipatingOrg&gt;
        &lt;/DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;PayloadAttributes&gt;
        &lt;CorrelationID xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;{{$randomUUID}}&lt;/CorrelationID&gt;
        &lt;Timestamp xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;2026-05-07T13:35:51.653+07:00&lt;/Timestamp&gt;
        &lt;TrxID xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;TRX-123456790&lt;/TrxID&gt;
        &lt;VersionNumber xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;21.3&lt;/VersionNumber&gt;
    &lt;/PayloadAttributes&gt;
    &lt;POS&gt;
        &lt;Country xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;CountryCode&gt;FR&lt;/CountryCode&gt;
        &lt;/Country&gt;
    &lt;/POS&gt;
    &lt;Request&gt;
        &lt;ChangeOrderChoice xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;AcceptSelectedQuotedOfferList&gt;
                &lt;SelectedPricedOffer&gt;
                    &lt;OfferRefID&gt;351b2a94-83d1-4347-8bbe-8844a4c76cb0&lt;/OfferRefID&gt;
                    &lt;OwnerCode&gt;VS&lt;/OwnerCode&gt;
                    &lt;SelectedOfferItem&gt;
                        &lt;OfferItemRefID&gt;2afd921a-885f-49bb-93ae-5c279660384c&lt;/OfferItemRefID&gt;
                        &lt;PaxRefID&gt;ADT1&lt;/PaxRefID&gt;
                    &lt;/SelectedOfferItem&gt;
                    &lt;SelectedOfferItem&gt;
                        &lt;OfferItemRefID&gt;66b0aad9-048a-4d1e-bee6-124a1bda2baa&lt;/OfferItemRefID&gt;
                        &lt;PaxRefID&gt;CHD1&lt;/PaxRefID&gt;
                    &lt;/SelectedOfferItem&gt;
                    &lt;SelectedOfferItem&gt;
                        &lt;OfferItemRefID&gt;e8469306-5a16-41a0-bc62-aa98b5b03184&lt;/OfferItemRefID&gt;
                        &lt;PaxRefID&gt;INF1&lt;/PaxRefID&gt;
                    &lt;/SelectedOfferItem&gt;
                &lt;/SelectedPricedOffer&gt;
            &lt;/AcceptSelectedQuotedOfferList&gt;
        &lt;/ChangeOrderChoice&gt;
        &lt;Order xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;OrderID&gt;d14a8d0c-74a6-4c3c-801b-8f9e17cf21c6&lt;/OrderID&gt;
            &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
        &lt;/Order&gt;
        &lt;PaymentFunctions xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;PaymentMethodCriteria&gt;
                &lt;PaymentCriteriaAddlInfo&gt;
                    &lt;PaymentOtherMethodAddlInfo&gt;
                        &lt;Remark&gt;
                            &lt;RemarkText&gt;ACCOUNT_REF:{{debitCreditAccount}}&lt;/RemarkText&gt;
                        &lt;/Remark&gt;
                    &lt;/PaymentOtherMethodAddlInfo&gt;
                &lt;/PaymentCriteriaAddlInfo&gt;
                &lt;PaymentTypeCode&gt;OT&lt;/PaymentTypeCode&gt;
            &lt;/PaymentMethodCriteria&gt;
            &lt;PaymentProcessingDetails&gt;
                &lt;Amount CurCode=&quot;USD&quot;&gt;122.19&lt;/Amount&gt;
                &lt;PaymentMethod&gt;
                    &lt;OfflinePayment&gt;
                        &lt;PaymentTypeCode&gt;OT&lt;/PaymentTypeCode&gt;
                    &lt;/OfflinePayment&gt;
                &lt;/PaymentMethod&gt;
            &lt;/PaymentProcessingDetails&gt;
        &lt;/PaymentFunctions&gt;
    &lt;/Request&gt;
&lt;/IATA_OrderChangeRQ&gt;
</code></pre>

</details>

### Cancel a whole booking or a segment
{: #orderchange-cancel}

A cancellation is two calls. First call **[OrderReshop](orderreshop.md)** to get a cancel offer, then call `OrderChange` to accept it. There is no `OrderQuote` step and no `PaymentFunctions`. Any refund is settled by the airline according to the fare conditions.

| You want to cancel | OrderReshop request | OrderChange request |
|---|---|---|
| The whole booking | `UpdateOrder/CancelOrderRef` with the `OrderID` — see [Cancel Order](orderreshop.md#orderreshop-cancel-order) | `ChangeOrderChoice/AcceptCancelledOffer` (below) |
| One or more segments | `UpdateOrder/ReshopOrder/ReshopOrderChoice/ServiceOrder/DeleteOrderItem` for each flight `OrderItemRefID` to remove, with `RespendInd` = `false` — see [Cancel Segments](orderreshop.md#orderreshop-cancel-segment) | `ChangeOrderChoice/AcceptCancelledOffer` (below) — the same request |

Put the cancel offer from the `OrderReshopRS` into `AcceptCancelledOffer`:

| Element | Value |
|---|---|
| `AcceptCancelledOffer/OfferID` | `ReshopResults/ReshopOffers/Offer/OfferID` from the `OrderReshopRS` |
| `AcceptCancelledOffer/OwnerCode` | The airline code of the order |
| `Order/OrderID` | The order being cancelled |

**What can be cancelled**

- Only a **paid, confirmed** order can be cancelled. An order on hold (not yet paid) is refused at `OrderReshop` with `Order is not paid : <OrderID>`. Pay it first or let it expire at its payment time limit.
- Cancel **flights**, not single services. `DeleteOrderItem` accepts flight order items only. A seat or SSR item id is refused with `Some requestOrderItemIds do not match existing OrderFlightItems`. A cancelled flight takes its seats and services with it.
- A segment cancel must cover the whole journey it belongs to. Send every flight item of a connecting journey together.
- **AeroCRS** cancels whole bookings only. A segment cancel is refused at `OrderReshop` with `AeroCRS cancels whole bookings only…`. AeroCRS can also refuse a whole-booking cancel with `Booking modification is not allowed for this booking` when a passenger holds a special service that the airline marked as blocking changes. Handle these bookings outside the NDC API. See [Availability by PSS](../NDC_PARTNER_GUIDE.md#availability-by-pss).
- **Virtual Interline** bookings cannot be cancelled through the NDC API yet. Ask the airline to cancel them.

After a whole-booking cancel the order status is `CLOSED` and no further `OrderChange` is accepted. After a segment cancel the order stays `OPEN` with the remaining flights. Call [OrderRetrieve](orderretrieve.md) to read the result.

<details>
<summary>Request Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;IATA_OrderChangeRQ
        xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot;&gt;
    &lt;DistributionChain&gt;
        &lt;DistributionChainLink xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;Ordinal&gt;1&lt;/Ordinal&gt;
            &lt;OrgRole&gt;Seller&lt;/OrgRole&gt;
            &lt;ParticipatingOrg&gt;
                &lt;Name&gt;Travel Agency XYZ&lt;/Name&gt;
                &lt;OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/OrgID&gt;
            &lt;/ParticipatingOrg&gt;
        &lt;/DistributionChainLink&gt;
    &lt;/DistributionChain&gt;
    &lt;PayloadAttributes&gt;
        &lt;CorrelationID xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;{{$randomUUID}}&lt;/CorrelationID&gt;
        &lt;Timestamp xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;2026-05-07T13:35:51.653+07:00&lt;/Timestamp&gt;
        &lt;TrxID xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;TRX-123456791&lt;/TrxID&gt;
        &lt;VersionNumber xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;21.3&lt;/VersionNumber&gt;
    &lt;/PayloadAttributes&gt;
    &lt;POS&gt;
        &lt;Country xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;CountryCode&gt;FR&lt;/CountryCode&gt;
        &lt;/Country&gt;
    &lt;/POS&gt;
    &lt;Request&gt;
        &lt;ChangeOrderChoice xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;AcceptCancelledOffer&gt;
                &lt;OfferID&gt;67c421d7-3998-4250-825d-f5d05f9b5311&lt;/OfferID&gt;
                &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
            &lt;/AcceptCancelledOffer&gt;
        &lt;/ChangeOrderChoice&gt;
        &lt;Order xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot;&gt;
            &lt;OrderID&gt;d14a8d0c-74a6-4c3c-801b-8f9e17cf21c6&lt;/OrderID&gt;
            &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
        &lt;/Order&gt;
    &lt;/Request&gt;
&lt;/IATA_OrderChangeRQ&gt;
</code></pre>

</details>

## Response

### Success Response (200 OK)

Returns an `IATA_OrderViewRS` XML document with updated order details.

<details>
<summary>Response Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;ns2:IATA_OrderViewRS xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot; xmlns:ns2=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot; xmlns:ns3=&quot;http://www.w3.org/2000/09/xmldsig#&quot;&gt;
    &lt;ns2:Response&gt;
        &lt;DataLists&gt;
            &lt;ContactInfoList&gt;
                &lt;ContactInfo&gt;
                    &lt;EmailAddress&gt;
                        &lt;EmailAddressText&gt;sample@a.com&lt;/EmailAddressText&gt;
                    &lt;/EmailAddress&gt;
                    &lt;Individual&gt;
                        &lt;Birthdate&gt;2026-02-02&lt;/Birthdate&gt;
                        &lt;GivenName&gt;Firstname&lt;/GivenName&gt;
                        &lt;Surname&gt;Surname&lt;/Surname&gt;
                        &lt;TitleName&gt;Mr&lt;/TitleName&gt;
                    &lt;/Individual&gt;
                    &lt;Phone&gt;
                        &lt;CountryDialingCode&gt;66&lt;/CountryDialingCode&gt;
                        &lt;PhoneNumber&gt;12345960&lt;/PhoneNumber&gt;
                    &lt;/Phone&gt;
                    &lt;PostalAddress&gt;
                        &lt;CityName&gt;TEST&lt;/CityName&gt;
                        &lt;CountryCode&gt;TH&lt;/CountryCode&gt;
                        &lt;PostalCode&gt;10210&lt;/PostalCode&gt;
                    &lt;/PostalAddress&gt;
                &lt;/ContactInfo&gt;
            &lt;/ContactInfoList&gt;
            &lt;DatedMarketingSegmentList&gt;
                &lt;DatedMarketingSegment&gt;
                    &lt;Arrival&gt;
                        &lt;AircraftScheduledDateTime&gt;2026-05-27T07:00:00&lt;/AircraftScheduledDateTime&gt;
                        &lt;IATA_LocationCode&gt;CPH&lt;/IATA_LocationCode&gt;
                    &lt;/Arrival&gt;
                    &lt;CarrierDesigCode&gt;W2&lt;/CarrierDesigCode&gt;
                    &lt;DatedMarketingSegmentId&gt;DMS1&lt;/DatedMarketingSegmentId&gt;
                    &lt;DatedOperatingSegmentRefId&gt;DOS1&lt;/DatedOperatingSegmentRefId&gt;
                    &lt;Dep&gt;
                        &lt;AircraftScheduledDateTime&gt;2026-05-27T06:00:00&lt;/AircraftScheduledDateTime&gt;
                        &lt;IATA_LocationCode&gt;KRP&lt;/IATA_LocationCode&gt;
                    &lt;/Dep&gt;
                    &lt;MarketingCarrierFlightNumberText&gt;500&lt;/MarketingCarrierFlightNumberText&gt;
                &lt;/DatedMarketingSegment&gt;
            &lt;/DatedMarketingSegmentList&gt;
            &lt;DatedOperatingSegmentList&gt;
                &lt;DatedOperatingSegment&gt;
                    &lt;CarrierDesigCode&gt;W2&lt;/CarrierDesigCode&gt;
                    &lt;DatedOperatingSegmentId&gt;DOS1&lt;/DatedOperatingSegmentId&gt;
                    &lt;OperatingCarrierFlightNumberText&gt;500&lt;/OperatingCarrierFlightNumberText&gt;
                &lt;/DatedOperatingSegment&gt;
            &lt;/DatedOperatingSegmentList&gt;
            &lt;OriginDestList&gt;
                &lt;OriginDest&gt;
                    &lt;DestCode&gt;CPH&lt;/DestCode&gt;
                    &lt;OriginCode&gt;KRP&lt;/OriginCode&gt;
                    &lt;OriginDestID&gt;OD1&lt;/OriginDestID&gt;
                    &lt;PaxJourneyRefID&gt;JOUR1&lt;/PaxJourneyRefID&gt;
                &lt;/OriginDest&gt;
            &lt;/OriginDestList&gt;
            &lt;PaxJourneyList&gt;
                &lt;PaxJourney&gt;
                    &lt;PaxJourneyID&gt;JOUR1&lt;/PaxJourneyID&gt;
                    &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                &lt;/PaxJourney&gt;
            &lt;/PaxJourneyList&gt;
            &lt;PaxList&gt;
                &lt;Pax&gt;
                    &lt;CitizenshipCountryCode&gt;&lt;/CitizenshipCountryCode&gt;
                    &lt;Individual&gt;
                        &lt;GenderCode&gt;M&lt;/GenderCode&gt;
                        &lt;GivenName&gt;Bruce&lt;/GivenName&gt;
                        &lt;IndividualID&gt;72aa9ff5-e62b-4c20-a0ad-afafa3a160fe&lt;/IndividualID&gt;
                        &lt;Surname&gt;Wayne&lt;/Surname&gt;
                        &lt;TitleName&gt;MR&lt;/TitleName&gt;
                    &lt;/Individual&gt;
                    &lt;PaxID&gt;PAX1&lt;/PaxID&gt;
                    &lt;PaxRefID&gt;PAX2&lt;/PaxRefID&gt;
                    &lt;PTC&gt;ADT&lt;/PTC&gt;
                &lt;/Pax&gt;
                &lt;Pax&gt;
                    &lt;CitizenshipCountryCode&gt;&lt;/CitizenshipCountryCode&gt;
                    &lt;Individual&gt;
                        &lt;GenderCode&gt;M&lt;/GenderCode&gt;
                        &lt;GivenName&gt;Baby&lt;/GivenName&gt;
                        &lt;IndividualID&gt;a8a65d26-7b2a-4d8f-94bf-f769b4358efc&lt;/IndividualID&gt;
                        &lt;Surname&gt;Wayne&lt;/Surname&gt;
                        &lt;TitleName&gt;MR&lt;/TitleName&gt;
                    &lt;/Individual&gt;
                    &lt;PaxID&gt;PAX2&lt;/PaxID&gt;
                    &lt;PTC&gt;INF&lt;/PTC&gt;
                &lt;/Pax&gt;
                &lt;Pax&gt;
                    &lt;CitizenshipCountryCode&gt;&lt;/CitizenshipCountryCode&gt;
                    &lt;Individual&gt;
                        &lt;GenderCode&gt;M&lt;/GenderCode&gt;
                        &lt;GivenName&gt;Child&lt;/GivenName&gt;
                        &lt;IndividualID&gt;0ea6e3bc-7be9-40ac-854b-9a2c0c7b53c1&lt;/IndividualID&gt;
                        &lt;Surname&gt;Wayne&lt;/Surname&gt;
                        &lt;TitleName&gt;MR&lt;/TitleName&gt;
                    &lt;/Individual&gt;
                    &lt;PaxID&gt;PAX3&lt;/PaxID&gt;
                    &lt;PTC&gt;CHD&lt;/PTC&gt;
                &lt;/Pax&gt;
            &lt;/PaxList&gt;
            &lt;PaxSegmentList&gt;
                &lt;PaxSegment&gt;
                    &lt;DatedMarketingSegmentRefId&gt;DMS1&lt;/DatedMarketingSegmentRefId&gt;
                    &lt;MarketingCarrierRBD_Code&gt;W2&lt;/MarketingCarrierRBD_Code&gt;
                    &lt;OperatingCarrierRBD_Code&gt;W2&lt;/OperatingCarrierRBD_Code&gt;
                    &lt;PaxSegmentID&gt;SEG1&lt;/PaxSegmentID&gt;
                &lt;/PaxSegment&gt;
            &lt;/PaxSegmentList&gt;
            &lt;ServiceDefinitionList/&gt;
        &lt;/DataLists&gt;
        &lt;Order&gt;
            &lt;OrderID&gt;d14a8d0c-74a6-4c3c-801b-8f9e17cf21c6&lt;/OrderID&gt;
            &lt;OrderItem&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;VAT_DC&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;VAT_EU&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;DC&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;2.04&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;EU&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;4.07&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;FareRefText&gt;Base Fare&lt;/FareRefText&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;34.62&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;FareRefText&gt;VAT&lt;/FareRefText&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;GrandTotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/GrandTotalAmount&gt;
                &lt;OrderItemID&gt;8064850f-de57-4226-a39b-f71213f400ff&lt;/OrderItemID&gt;
                &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
                &lt;Price&gt;
                    &lt;BaseAmount CurCode=&quot;USD&quot;&gt;34.62&lt;/BaseAmount&gt;
                    &lt;Fee&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;0.0&lt;/Amount&gt;
                    &lt;/Fee&gt;
                    &lt;Fee&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;0.0&lt;/Amount&gt;
                    &lt;/Fee&gt;
                    &lt;TaxSummary&gt;
                        &lt;Tax&gt;
                            &lt;Amount CurCode=&quot;USD&quot;&gt;2.04&lt;/Amount&gt;
                            &lt;TaxCode&gt;DC&lt;/TaxCode&gt;
                        &lt;/Tax&gt;
                        &lt;Tax&gt;
                            &lt;Amount CurCode=&quot;USD&quot;&gt;4.07&lt;/Amount&gt;
                            &lt;TaxCode&gt;EU&lt;/TaxCode&gt;
                        &lt;/Tax&gt;
                    &lt;/TaxSummary&gt;
                    &lt;TotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/TotalAmount&gt;
                &lt;/Price&gt;
                &lt;Service&gt;
                    &lt;BookingRef&gt;
                        &lt;BookingEntity&gt;
                            &lt;Carrier&gt;
                                &lt;AirlineDesigCode&gt;W2&lt;/AirlineDesigCode&gt;
                            &lt;/Carrier&gt;
                        &lt;/BookingEntity&gt;
                        &lt;BookingID&gt;CSHUNH&lt;/BookingID&gt;
                    &lt;/BookingRef&gt;
                    &lt;OrderServiceAssociation&gt;
                        &lt;PaxSegmentRef&gt;
                            &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                        &lt;/PaxSegmentRef&gt;
                    &lt;/OrderServiceAssociation&gt;
                    &lt;PaxRefID&gt;PAX1&lt;/PaxRefID&gt;
                &lt;/Service&gt;
                &lt;StatusCode&gt;ACTIVE&lt;/StatusCode&gt;
            &lt;/OrderItem&gt;
            &lt;OrderItem&gt;
                &lt;FareDetail&gt;
                    &lt;FareRefText&gt;Base Fare&lt;/FareRefText&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;FareRefText&gt;VAT&lt;/FareRefText&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;GrandTotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/GrandTotalAmount&gt;
                &lt;OrderItemID&gt;1be3dfac-d292-4061-84e9-be8ee968bc43&lt;/OrderItemID&gt;
                &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
                &lt;Price&gt;
                    &lt;BaseAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/BaseAmount&gt;
                    &lt;TotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/TotalAmount&gt;
                &lt;/Price&gt;
                &lt;Service&gt;
                    &lt;BookingRef&gt;
                        &lt;BookingEntity&gt;
                            &lt;Carrier&gt;
                                &lt;AirlineDesigCode&gt;W2&lt;/AirlineDesigCode&gt;
                            &lt;/Carrier&gt;
                        &lt;/BookingEntity&gt;
                        &lt;BookingID&gt;CSHUNH&lt;/BookingID&gt;
                    &lt;/BookingRef&gt;
                    &lt;OrderServiceAssociation&gt;
                        &lt;PaxSegmentRef&gt;
                            &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                        &lt;/PaxSegmentRef&gt;
                    &lt;/OrderServiceAssociation&gt;
                    &lt;PaxRefID&gt;PAX2&lt;/PaxRefID&gt;
                &lt;/Service&gt;
                &lt;StatusCode&gt;ACTIVE&lt;/StatusCode&gt;
            &lt;/OrderItem&gt;
            &lt;OrderItem&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;VAT_DC&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;VAT_QQ&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;DC&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0.27&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;AccountCode&gt;QQ&lt;/AccountCode&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0.64&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;FareRefText&gt;Base Fare&lt;/FareRefText&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;39.82&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;FareDetail&gt;
                    &lt;FareRefText&gt;VAT&lt;/FareRefText&gt;
                    &lt;Price&gt;
                        &lt;TotalAmount CurCode=&quot;USD&quot;&gt;0&lt;/TotalAmount&gt;
                    &lt;/Price&gt;
                &lt;/FareDetail&gt;
                &lt;GrandTotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/GrandTotalAmount&gt;
                &lt;OrderItemID&gt;a48f7f60-115e-4faf-baaf-e84a15eb294e&lt;/OrderItemID&gt;
                &lt;OwnerCode&gt;W2&lt;/OwnerCode&gt;
                &lt;Price&gt;
                    &lt;BaseAmount CurCode=&quot;USD&quot;&gt;39.82&lt;/BaseAmount&gt;
                    &lt;Fee&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;0.0&lt;/Amount&gt;
                    &lt;/Fee&gt;
                    &lt;Fee&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;0.0&lt;/Amount&gt;
                    &lt;/Fee&gt;
                    &lt;TaxSummary&gt;
                        &lt;Tax&gt;
                            &lt;Amount CurCode=&quot;USD&quot;&gt;0.27&lt;/Amount&gt;
                            &lt;TaxCode&gt;DC&lt;/TaxCode&gt;
                        &lt;/Tax&gt;
                        &lt;Tax&gt;
                            &lt;Amount CurCode=&quot;USD&quot;&gt;0.64&lt;/Amount&gt;
                            &lt;TaxCode&gt;QQ&lt;/TaxCode&gt;
                        &lt;/Tax&gt;
                    &lt;/TaxSummary&gt;
                    &lt;TotalAmount CurCode=&quot;USD&quot;&gt;40.73&lt;/TotalAmount&gt;
                &lt;/Price&gt;
                &lt;Service&gt;
                    &lt;BookingRef&gt;
                        &lt;BookingEntity&gt;
                            &lt;Carrier&gt;
                                &lt;AirlineDesigCode&gt;W2&lt;/AirlineDesigCode&gt;
                            &lt;/Carrier&gt;
                        &lt;/BookingEntity&gt;
                        &lt;BookingID&gt;CSHUNH&lt;/BookingID&gt;
                    &lt;/BookingRef&gt;
                    &lt;OrderServiceAssociation&gt;
                        &lt;PaxSegmentRef&gt;
                            &lt;PaxSegmentRefID&gt;SEG1&lt;/PaxSegmentRefID&gt;
                        &lt;/PaxSegmentRef&gt;
                    &lt;/OrderServiceAssociation&gt;
                    &lt;PaxRefID&gt;PAX3&lt;/PaxRefID&gt;
                &lt;/Service&gt;
                &lt;StatusCode&gt;ACTIVE&lt;/StatusCode&gt;
            &lt;/OrderItem&gt;
            &lt;StatusCode&gt;OPEN&lt;/StatusCode&gt;
            &lt;TotalPrice&gt;
                &lt;BaseAmount CurCode=&quot;USD&quot;&gt;122.19&lt;/BaseAmount&gt;
                &lt;TaxSummary&gt;
                    &lt;Tax&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;2.31&lt;/Amount&gt;
                        &lt;TaxCode&gt;DC&lt;/TaxCode&gt;
                    &lt;/Tax&gt;
                    &lt;Tax&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;4.07&lt;/Amount&gt;
                        &lt;TaxCode&gt;EU&lt;/TaxCode&gt;
                    &lt;/Tax&gt;
                    &lt;Tax&gt;
                        &lt;Amount CurCode=&quot;USD&quot;&gt;0.64&lt;/Amount&gt;
                        &lt;TaxCode&gt;QQ&lt;/TaxCode&gt;
                    &lt;/Tax&gt;
                    &lt;TotalTaxAmount CurCode=&quot;USD&quot;&gt;7.02&lt;/TotalTaxAmount&gt;
                &lt;/TaxSummary&gt;
                &lt;TotalAmount CurCode=&quot;USD&quot;&gt;122.19&lt;/TotalAmount&gt;
            &lt;/TotalPrice&gt;
        &lt;/Order&gt;
        &lt;TicketDocInfo&gt;
            &lt;BookletQty&gt;1&lt;/BookletQty&gt;
            &lt;OriginDest&gt;
                &lt;DestCode&gt;CPH&lt;/DestCode&gt;
                &lt;OriginCode&gt;KRP&lt;/OriginCode&gt;
                &lt;OriginDestID&gt;OD1&lt;/OriginDestID&gt;
            &lt;/OriginDest&gt;
            &lt;PaxRefID&gt;PAX1&lt;/PaxRefID&gt;
            &lt;Ticket&gt;
                &lt;TicketNumber&gt;2772770026753&lt;/TicketNumber&gt;
            &lt;/Ticket&gt;
        &lt;/TicketDocInfo&gt;
        &lt;TicketDocInfo&gt;
            &lt;BookletQty&gt;1&lt;/BookletQty&gt;
            &lt;OriginDest&gt;
                &lt;DestCode&gt;CPH&lt;/DestCode&gt;
                &lt;OriginCode&gt;KRP&lt;/OriginCode&gt;
                &lt;OriginDestID&gt;OD1&lt;/OriginDestID&gt;
            &lt;/OriginDest&gt;
            &lt;PaxRefID&gt;PAX2&lt;/PaxRefID&gt;
            &lt;Ticket&gt;
                &lt;TicketNumber&gt;2772770026754&lt;/TicketNumber&gt;
            &lt;/Ticket&gt;
        &lt;/TicketDocInfo&gt;
        &lt;TicketDocInfo&gt;
            &lt;BookletQty&gt;1&lt;/BookletQty&gt;
            &lt;OriginDest&gt;
                &lt;DestCode&gt;CPH&lt;/DestCode&gt;
                &lt;OriginCode&gt;KRP&lt;/OriginCode&gt;
                &lt;OriginDestID&gt;OD1&lt;/OriginDestID&gt;
            &lt;/OriginDest&gt;
            &lt;PaxRefID&gt;PAX3&lt;/PaxRefID&gt;
            &lt;Ticket&gt;
                &lt;TicketNumber&gt;2772770026755&lt;/TicketNumber&gt;
            &lt;/Ticket&gt;
        &lt;/TicketDocInfo&gt;
    &lt;/ns2:Response&gt;
    &lt;ns2:DistributionChain&gt;
        &lt;DistributionChainLink&gt;
            &lt;Ordinal&gt;1&lt;/Ordinal&gt;
            &lt;OrgRole&gt;Seller&lt;/OrgRole&gt;
            &lt;ParticipatingOrg&gt;
                &lt;Name&gt;Travel Agency XYZ&lt;/Name&gt;
                &lt;OrgID&gt;7f9c2b1e-3a4d-4e5f-8a6b-1c2d3e4f5a6b&lt;/OrgID&gt;
            &lt;/ParticipatingOrg&gt;
        &lt;/DistributionChainLink&gt;
    &lt;/ns2:DistributionChain&gt;
    &lt;ns2:PayloadAttributes&gt;
        &lt;CorrelationID&gt;858e5019-0050-4415-984f-f3506492fcf3&lt;/CorrelationID&gt;
        &lt;Timestamp&gt;2026-05-07T13:35:51.653+07:00&lt;/Timestamp&gt;
        &lt;TrxID&gt;TRX-123456790&lt;/TrxID&gt;
        &lt;VersionNumber&gt;21.3&lt;/VersionNumber&gt;
    &lt;/ns2:PayloadAttributes&gt;
&lt;/ns2:IATA_OrderViewRS&gt;
</code></pre>

</details>

### Error Responses

#### 400 Bad Request

Invalid request, missing required fields, or order not in DRAFT status.

<details>
<summary>Response Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;ns2:IATA_OrderViewRS xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot; xmlns:ns2=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot; xmlns:ns3=&quot;http://www.w3.org/2000/09/xmldsig#&quot;&gt;
    &lt;ns2:Error&gt;
        &lt;Code&gt;13&lt;/Code&gt;
        &lt;DescText&gt;Reshop offer ID is required for CONFIRM_REBOOK_AND_PAY&lt;/DescText&gt;
        &lt;ErrorID&gt;2acab829-02ed-4007-9694-dcf84b1fc9af&lt;/ErrorID&gt;
        &lt;LangCode&gt;EN&lt;/LangCode&gt;
        &lt;TagText&gt;OrderChangeRQ/Request/ChangeOrderChoice/AcceptSelectedQuotedOfferList/SelectedPricedOffer/OfferRefID&lt;/TagText&gt;
        &lt;TypeCode&gt;Validation&lt;/TypeCode&gt;
    &lt;/ns2:Error&gt;
&lt;/ns2:IATA_OrderViewRS&gt;
</code></pre>

</details>

#### 404 Not Found

Order not found.

<details>
<summary>Response Payload</summary>

<pre><code class="language-xml">
&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot; standalone=&quot;yes&quot;?&gt;
&lt;ns2:IATA_OrderViewRS xmlns=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersCommonTypes&quot; xmlns:ns2=&quot;http://www.iata.org/IATA/2015/EASD/00/IATA_OffersAndOrdersMessage&quot; xmlns:ns3=&quot;http://www.w3.org/2000/09/xmldsig#&quot;&gt;
    &lt;ns2:Error&gt;
        &lt;Code&gt;911&lt;/Code&gt;
        &lt;DescText&gt;Order not found - Order with id 014a8d0c-74a6-4c3c-801b-8f9e17cf21c6 not found&lt;/DescText&gt;
        &lt;ErrorID&gt;64669f43-2d30-4d86-a1a8-05dec018e03b&lt;/ErrorID&gt;
        &lt;LangCode&gt;EN&lt;/LangCode&gt;
        &lt;TypeCode&gt;Business&lt;/TypeCode&gt;
    &lt;/ns2:Error&gt;
&lt;/ns2:IATA_OrderViewRS&gt;
</code></pre>

</details>

## Code Examples

=== "Curl"

    ```bash
    curl -X POST {NDC_GATEWAY_BASE_URL}/v21.3.5/OrderChange \
      -H "x-api-key: your-api-key-here" \
      -H "Content-Type: application/xml" \
      -d @orderchange-request.xml
    ```

## Workflow

### Processing Payment for On-Hold Booking

1. Order must be in `DRAFT` status (created with `OrderCreate` without `PaymentFunctions`)
2. Call `OrderChange` with `OrderID` and `PaymentFunctions` (omit `PaymentFunctions` when the balance due is 0 — it is [autopaid](../NDC_PARTNER_GUIDE.md#zero-amount-autopayment))
3. System processes payment and polls order status until `OPEN`
4. Response returns confirmed order with tickets issued

### Rebooking

1. Get new offers using `AirShopping`
2. Get quote using `OrderQuote` (optional)
3. Call `OrderChange` with `ChangeOrderChoice` and new offers
4. Include `PaymentFunctions` if additional payment is required
5. Use `SelectedSeat` for seat changes in the order flow
6. Use `SelectedALaCarteOfferItem` for ancillary/service changes in the order flow
7. Response returns updated order

### Cancelling

1. Order must be paid and confirmed (`OPEN`)
2. Call `OrderReshop` with `CancelOrderRef` (whole booking) or `DeleteOrderItem` (segments) to get the cancel offer
3. Call `OrderChange` with `AcceptCancelledOffer` and the cancel offer's `OfferID` — no `OrderQuote`, no `PaymentFunctions`
4. Call `OrderRetrieve`: a whole-booking cancel returns `CLOSED`; a segment cancel leaves the remaining flights `OPEN`

## Notes

1. **Order Status**: For payment processing, order must be in `DRAFT` status.
2. **Payment Processing**: The system automatically polls order status until tickets are issued (`OPEN` status).
3. **Rebooking**: Use `ChangeOrderChoice` with new offers to rebook flights.
4. **Payment Methods**: Supported payment types depend on airline configuration. OfflinePayment (`CC` / `OT`) uses the normal gateway `OrderChange` URL; online **PaymentCard** credit-card payment uses the PCI Filter Push URL (see [`#orderchange-payment-credit-card`](#orderchange-payment-credit-card)).
5. **Order ID**: Always use the `OrderID` from the original `OrderCreate` response.
6. **Seat Changes**: Seat-based order changes include `SelectedSeat` with `ColumnID` and `SeatRowNumber`.
7. **Ancillary Changes**: Service-based order changes include `SelectedALaCarteOfferItem` with `Qty`.
8. **Zero amount (Autopayment)**: When the amount due is 0 — for example a free seat or SSR added by order, or an on-hold balance of 0 — send `OrderChange` **without `PaymentFunctions`**. The gateway pays the 0 amount with Autopayment, confirms the seat or SSR, and charges nothing. `PaymentFunctions` sent for a zero amount is ignored. See [Zero-amount orders (Autopayment)](../NDC_PARTNER_GUIDE.md#zero-amount-autopayment).
