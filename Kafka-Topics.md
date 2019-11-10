Topics
* GDAXFeed - This publishes out Crypto prices for GDAX.
* * Producer
* * * GDAXFeedHandler
* * Consumer
* * * DbWriter - This writes the Crypto Top of Book messages to database
* * * SMGExchange - Uses these to get prices to execute the order at.
* SMGExchangeOrder - This is an exchange order.
* * Producer
* * * SMGOrderSimulator - This generates test trades on a timer
* * * SMGBankManager - This generates if someone wants to buy
* * Consumers
* * * SMGExchange - In subscribes and fills these orders.
* SimulatorFill - This is  a fill that an exchange will send back
* * Producer
* * * SMGExchange - This will publish these for orders coming from the simulator
* * Consumer
* * * SMGOrderSimulator - This updates the Order that got sent once the exchange fills it.
* BankManagerFill
* * Producer
* * * SMGExchange - It will create the fill
* * Consumer
* * * BankManager - These are the fills it gets back from the Exchange