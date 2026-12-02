# InboundWebhooksApi

All URIs are relative to *https://api.zerpto.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**receiveXenditWebhook**](InboundWebhooksApi.md#receivexenditwebhook) | **POST** /v1/relay/xendit | Receive Xendit events |



## receiveXenditWebhook

> receiveXenditWebhook(xCALLBACKTOKEN, xenditCallback)

Receive Xendit events

Receives Xendit\&#39;s reports on payment pages and refunds. It is for Xendit only. The &#x60;X-CALLBACK-TOKEN&#x60; header must carry the callback token set up for the platform\&#39;s Xendit account, or the call is refused with 401. A 200 means the call is stored; if it cannot be stored, a 5xx makes Xendit retry.  Xendit reports on the payment pages behind [&#x60;POST /v1/billing/checkout&#x60;](#tag/billing/POST/v1/billing/checkout) and [&#x60;POST /v1/billing/credit/top-ups&#x60;](#tag/billing/POST/v1/billing/credit/top-ups), and on the refunds from [&#x60;POST /v1/billing/credit/refunds&#x60;](#tag/billing/POST/v1/billing/credit/refunds). The outcome is applied in the background, at least once, so it shows a moment later in [&#x60;GET /v1/billing/payments&#x60;](#tag/billing/GET/v1/billing/payments) and [&#x60;GET /v1/billing/credit/refunds&#x60;](#tag/billing/GET/v1/billing/credit/refunds). Handling is idempotent on Xendit\&#39;s ids, so duplicate, late and out-of-order calls are safe. A verified call with an unknown reference, or an event that does not matter here, such as one about a saved payment method, also gets 200 and changes nothing.  Error codes: &#x60;invalid_callback_token&#x60;.  **Response meta** - No response body, so no meta. 

### Example

```ts
import {
  Configuration,
  InboundWebhooksApi,
} from '@zerpto/sdk';
import type { ReceiveXenditWebhookRequest } from '@zerpto/sdk';

async function example() {
  console.log("🚀 Testing @zerpto/sdk SDK...");
  const api = new InboundWebhooksApi();

  const body = {
    // string | Callback token of the platform\'s Xendit account.
    xCALLBACKTOKEN: xCALLBACKTOKEN_example,
    // XenditCallback
    xenditCallback: {"id":"6650f1c2a9b3d4e7f8012a45","external_id":"spy-0192fb40-2a5c-7e91-b4d7-6c3f8a1e0d52","status":"PAID","amount":280000,"currency":"IDR","payment_method":"EWALLET","payment_channel":"OVO","paid_at":"2026-11-24T03:00:00.000Z"},
  } satisfies ReceiveXenditWebhookRequest;

  try {
    const data = await api.receiveXenditWebhook(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **xCALLBACKTOKEN** | `string` | Callback token of the platform\&#39;s Xendit account. | [Defaults to `undefined`] |
| **xenditCallback** | [XenditCallback](XenditCallback.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The call is stored, or needs nothing done. |  -  |
| **400** | Malformed request or invalid parameter. |  -  |
| **401** | Missing, invalid or revoked API key. |  -  |
| **503** | Something the call depends on cannot be reached or refused the request. Try again later. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

