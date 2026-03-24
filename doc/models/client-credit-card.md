
# Client Credit Card

A client credit card.

## Structure

`ClientCreditCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `string \| undefined` | Optional | The billing address for the credit card. |
| `cardHolder` | `string \| undefined` | Optional | The name of the card holder. |
| `cardNumber` | `string \| undefined` | Optional | The credit card number. |
| `cardType` | `string \| undefined` | Optional | The type of credit card, for example Visa or MasterCard. |
| `city` | `string \| undefined` | Optional | The city in which the billing address is located. |
| `expMonth` | `string \| undefined` | Optional | The month in which the credit card expires. |
| `expYear` | `string \| undefined` | Optional | The year in which the credit card expires. |
| `lastFour` | `string \| undefined` | Optional | The last four digits of the credit card number. |
| `postalCode` | `string \| undefined` | Optional | The postal code where the billing address is located. |
| `state` | `string \| undefined` | Optional | The state that the billing address is located in. |

## Example (as JSON)

```json
{
  "Address": "Address6",
  "CardHolder": "CardHolder6",
  "CardNumber": "CardNumber0",
  "CardType": "CardType6",
  "City": "City6"
}
```

