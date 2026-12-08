# GH-9116 AirShopping currency selection

Partners need to request a display currency and verify the currency of returned offers. A departure from Athens, for example, can still produce USD fares when USD is the airline’s default.

## Approaches

The selected approach is a dedicated **Currency selection** section on the Air Shopping endpoint page. Partners can find the rules and copy the XML in one place. Embedding the override in the one-way example alone makes an optional field easy to miss. A separate guide adds a navigation step for a single request parameter.

## Proposed partner content

In `ndc/endpoints/airshopping.md`, link from **Request Body** beside the cabin filter to **Currency selection** immediately after the round-trip example. Both trip types use the same field.

To request EUR for this search, add the following block inside `IATA_AirShoppingRQ/Request` after `cns:PaxList`. If you already send `cns:ResponseParameters`, add only `cns:CurParameter` inside it. The example uses the `cns` namespace declared in the full requests above.

```xml
<cns:ResponseParameters>
    <cns:CurParameter>
        <cns:CurCode>EUR</cns:CurCode>
    </cns:CurParameter>
</cns:ResponseParameters>
```

For an airline with USD as its default and EUR enabled for your sales channel, check `TotalAmount/@CurCode` on each returned offer. This example uses an illustrative amount.

```xml
<cns:TotalPrice>
    <cns:TotalAmount CurCode="EUR">125.00</cns:TotalAmount>
</cns:TotalPrice>
```

| What you send | What to expect |
| --- | --- |
| EUR | Returned offers are priced in EUR. |
| No currency, even immediately after an EUR search | The airline’s default USD applies, regardless of departure country. |
| A currency disabled for the airline or your sales channel | HTTP 400 with NDC error code 911. |
| An enabled currency for which the airline’s reservation system returns no fares | You may receive HTTP 200 with no offers. |

Proposed guidance for confirming availability: ask your GO7 integration contact which currencies the airline enables for your sales channel.

## Scope and checks

Keep the examples specific to AirShopping. Avoid promising currency conversion or implying that a preference carries into later searches. Verify the rendered link, XML placement and response examples against the existing v21.3.5 requests and [GH-9116 QA results](https://aerocrs.atlassian.net/browse/GH-9116?focusedCommentId=483059). Confirm the partner contact wording during design review.
