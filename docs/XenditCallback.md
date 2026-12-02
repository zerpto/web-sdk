
# XenditCallback

The body Xendit sends, passed through as sent. Xendit defines it, so every field is optional and others may appear. A payment page report has `external_id` and `status` at the top level. A refund report has `event` and `data`. 

## Properties

Name | Type
------------ | -------------
`id` | string
`externalId` | string
`status` | string
`amount` | number
`currency` | string
`paymentMethod` | string
`paymentChannel` | string
`paidAt` | Date
`event` | string
`created` | Date
`data` | [XenditCallbackData](XenditCallbackData.md)

## Example

```typescript
import type { XenditCallback } from '@zerpto/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "externalId": null,
  "status": null,
  "amount": null,
  "currency": null,
  "paymentMethod": null,
  "paymentChannel": null,
  "paidAt": null,
  "event": null,
  "created": null,
  "data": null,
} satisfies XenditCallback

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as XenditCallback
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


