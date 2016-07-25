# Straas API Documentation

## AccountService

* [Create Token](https://github.com/StraaS/straas-document/wiki/Create-Token)

## AdBanner

* [Get Ad Banners](https://github.com/StraaS/straas-document/wiki/Get-Ad-Banners)
* [Get an Ad Banner](https://github.com/StraaS/straas-document/wiki/Get-an-Ad-Banner)

## Category

* [Get Categories](https://github.com/StraaS/straas-document/wiki/Get-Categories)

## Live

* [Get Live Details](https://github.com/StraaS/straas-document/wiki/Get-Live-Details)
* [Get Lives](https://github.com/StraaS/straas-document/wiki/Get-Lives)

## Member

* [Create New Member](https://github.com/StraaS/straas-document/wiki/Create-New-Member)
* [Get Member Information](https://github.com/StraaS/straas-document/wiki/Get-Member-Information)

## MemberToken

* [Create Member Token](https://github.com/StraaS/straas-document/wiki/Create-Member-Token)

## Order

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

  

* [Get Order](https://github.com/StraaS/straas-document/wiki/Get-Order)
* [Get Orders](https://github.com/StraaS/straas-document/wiki/Get-Orders)

## Playlist

* [Get Playlist Details](https://github.com/StraaS/straas-document/wiki/Get-Playlist-Details)
* [Get Playlist Details for End Users](https://github.com/StraaS/straas-document/wiki/Get-Playlist-Details-for-End-Users)
* [Get Playlists](https://github.com/StraaS/straas-document/wiki/Get-Playlists)

## Video

* [Get Video Details](https://github.com/StraaS/straas-document/wiki/Get-Video-Details)
* [Get Video Details for End Users](https://github.com/StraaS/straas-document/wiki/Get-Video-Details-for-End-Users)
* [Get Videos](https://github.com/StraaS/straas-document/wiki/Get-Videos)