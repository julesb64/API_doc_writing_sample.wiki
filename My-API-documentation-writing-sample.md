This is a writing sample of API documentation.

# Sample Stripe API documentation

## Introduction
..> What is Stripe

## Connect to the Stripe API
1. Connect to the base URL https://api.stripe.com.
2. Register for an account on acme.com to get full access.

## Authenticate requests to the Stripe API
The Stripe API uses API Keys to authenticate requests.
Go to stripe.com/authentication to get the API key
### Types of supported authentication with an example for each type
Stripe API supports the following authentication types:

## Error codes
200 OK
400 Bad Request

## Requests and Responses

### Functionality
With this API, you can....
* Check the balance on a credit card
* Check transactions
* Create charges
* View disputes

### Balance
Use the Balance request to find out the available amount on the credit card.

`GET `operation is available for this request

Endpoint for this operation is: `{{baseUrl}}/v1/balance`


### Responses

Responses returns standard code.

Response Code: `200 OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "gbp"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "gbp"
            }
        ]
    }
}`

### Parameters
|Parameter|Value|Description|
|---------|-----|-----------|
|expand[0]|string|Specifies which fields in the response should be expanded|
|expand[1]|string|Specifies which fields in the response should be expanded|
