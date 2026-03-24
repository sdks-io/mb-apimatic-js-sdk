
# Custom Header Signature



Documentation for accessing and setting credentials for API-Key.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| API-Key | `string` | API Key Authentication | `aPIKey` |



**Note:** Auth credentials can be set using `customHeaderAuthenticationCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'mb-apimatic-sdk';

const client = new Client({
  customHeaderAuthenticationCredentials: {
    'API-Key': 'API-Key'
  },
});
```


