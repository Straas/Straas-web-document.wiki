### Before Create Payment

  Before starting a payment, you must:

  1. Register a payment gateway account such as pay2go.
  2. Enable the monetization module.
  3. Enter the StraaS CMS (Content Management System) and setup the payment gateway information (i.e. __key__ and __secret__).
  4. Setup the monetization for your assets.

  Now the monetization rules are available by [`GET /api/v1/account/monetization_rules`](#monetizationrules-get-monetization-rules).

  
### How to Begin Payment

  The payment procedure is divided into 2 parts.
  The first part is the communication between a client device (denoted as CILENT in the following section), which is your customer from browser or mobile App, and your server (denoted as SERVER in the following section).
  The second part is between SERVER and your StraaS CMS (denoted as CMS in following section).
  
  1. [CLIENT <-> SERVER] CLIENT invokes payment procedure through UI
     * e.g. An User clicks the purchase button in the web page and then send a request to SERVER to create an order.

  2. [SERVER <-> CMS] Create an order
     * After SERVER received CLIENT's request, SERVER creates an order by the [`API POST /api/v1/account/orders`](#order-create-order) with the monetization rule.
     * Note that:
       * The `return_url` should be provided in the API request by SERVER.
       * The `redirect_url` is provided in the API response by CMS.
  3. [CLIENT <-> SERVER] redirect user to the payment page
     * After SERVER received the response from CMS, SERVER MUST redirect CLIENT to `redirect_rul` provided by CMS (Http status 302).
     * All the transaction and data model will be handled in the page of `redirect_url`.
  4. After the transaction is accomplished, CLIENT will be redirected to the `return_url` provided by SERVER, and the whole procedure is accomplished.

  

## Get Orders

### GET /api/v1/account/orders

Get the order list.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| member_id | Your member&#39;s id | true |  |
| includes | The extra resources you&#39;d like to be returned. {line_item, transaction} | false |  |
| page | Page of results to fetch | false |  |
| per_page | Number of results to return per page | false |  |


### Response Fields

Name : id
Description : The unique identifier of this order. It is also treated as an order number for the communication between you and your customor.

Name : customer
Description : 

Name : member_id
Description : 

Name : member_email
Description : 

Name : amount_cent
Description : 

Name : amount_currency
Description : 

Name : line_item
Description : 

Name : id
Description : 

Name : title
Description : 

Name : amount_cent
Description : 

Name : amount_currency
Description : 

Name : media_type
Description : 

Name : media_id
Description : 

Name : valid_duration_day
Description : 

Name : transaction
Description : 

Name : trade_number
Description : 

Name : payment_type
Description : 

Name : processed_at
Description : 

Name : credit_card_number
Description : Only the last 4 digits of the credit card number is displayed.

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUzLCJleHAiOjE0Njg5ODYwODd9.o8jtUBkAfuxqSyyDQ5MWOqQz10VskdnTBXXcYszcKT4
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/orders?member_id=12345&amp;includes=line_item%2Ctransaction</pre>

#### Query Parameters

<pre>member_id: 12345
includes: line_item,transaction</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 469
ETag: W/&quot;14838afb1417ca80f4add46de1107cd2&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 63744edd-2c67-4ba2-a3b2-75b14325e1b0
X-Runtime: 0.004666</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": "ABCD123",
    "amount_cent": 10000,
    "amount_currency": "TWD",
    "customer": {
      "member_id": "cp_member",
      "member_email": "cp_member@gamil.com"
    },
    "line_item": {
      "id": 123,
      "title": "monetizable item title",
      "amount_cent": 10000,
      "amount_currency": "TWD",
      "media_type": "video",
      "media_id": "ABdf123",
      "valid_duration_day": 60
    },
    "transaction": {
      "trade_number": "dsfas12335",
      "payment_type": "credit_card",
      "processed_at": "Thu, 23 Jun 2016 08:56:13 UTC +00:00",
      "credit_card_number": "************1234"
    }
  }
]</pre>
