
# Direct Debit Info

## Structure

`DirectDebitInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nameOnAccount` | `string \| undefined` | Optional | The name on the bank account. |
| `routingNumber` | `string \| undefined` | Optional | The routing number for the bank. |
| `accountNumber` | `string \| undefined` | Optional | The last four of the bank account number. |
| `accountType` | `string \| undefined` | Optional | The account type.<br><br>Possible values:<br><br>* Checking<br>* Savings |

## Example (as JSON)

```json
{
  "NameOnAccount": "NameOnAccount2",
  "RoutingNumber": "RoutingNumber8",
  "AccountNumber": "AccountNumber2",
  "AccountType": "AccountType8"
}
```

