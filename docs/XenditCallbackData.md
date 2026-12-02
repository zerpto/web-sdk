
# XenditCallbackData

The `data` object of a Xendit event, such as a refund.

## Properties

Name | Type
------------ | -------------
`id` | string
`invoiceId` | string
`referenceId` | string
`status` | string
`amount` | number
`currency` | string

## Example

```typescript
import type { XenditCallbackData } from '@zerpto/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "invoiceId": null,
  "referenceId": null,
  "status": null,
  "amount": null,
  "currency": null,
} satisfies XenditCallbackData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as XenditCallbackData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


