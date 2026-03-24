
# Add Client Direct Debit Info Response

## Structure

`AddClientDirectDebitInfoResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string \| undefined` | Optional | The ID of the client being updated |
| `nameOnAccount` | `string \| undefined` | Optional | The name on the bank account being added |
| `routingNumber` | `string \| undefined` | Optional | The routing number of the bank account being added |
| `accountNumber` | `string \| undefined` | Optional | The bank account number |
| `accountType` | `string \| undefined` | Optional | The account type.<br><br>Possible values:<br><br>* Checking<br>* Savings |

## Example (as JSON)

```json
{
  "ClientId": "ClientId8",
  "NameOnAccount": "NameOnAccount8",
  "RoutingNumber": "RoutingNumber2",
  "AccountNumber": "AccountNumber2",
  "AccountType": "AccountType8"
}
```

