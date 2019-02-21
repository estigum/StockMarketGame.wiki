# How the Stock Market Game will support Crypto Currency
## Overview
To start off with we are going to be trading crypto currency.  This is different from trading stock.  It is very similar to currency trading.  You will own positions in a given currency.  Say you want to buy BTC-USD.  You will be buying BTC and selling USD. So we need to have position accounts for every currency.
## Design
* To start off with you will have only USD in your account.  Because of this you will only be able to buy things that trade against USD to start with, but once say you buy BTC.  Then you can trade BTC-ETH.
* As you buy another currency you will create a new position in that currency.  We will then deduct the dollars from the USD account.
* When you sell the currency we will just deduct from the account.  To start off with you will not be able to short a currency.  I might allow that later.  Have to think more on how that would work.
* These position accounts should work fine when we move to other instruments.
## Example
Buy 100 BTC-USD.  So you are buying 100 BTC.  Currently 1 BTC = $3,600 say.  You will create a position for BTC for 100 and then for USD account you will deduct $360,000.