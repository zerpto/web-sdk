
# TenantRef

A tenant named by another record, such as the owner of an extension.

## Properties

Name | Type
------------ | -------------
`id` | string
`key` | string
`name` | string

## Example

```typescript
import type { TenantRef } from '@zerpto/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "key": null,
  "name": null,
} satisfies TenantRef

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantRef
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


