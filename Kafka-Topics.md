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
* BankManagerFill  - This is a fill that comes back to Bank Manager
* * Producer
* * * SMGExchange - It will create the fill
* * Consumer
* * * SMGBankManager - These are the fills it gets back from the Exchange
* SMGNewOrder - This is an order will come from the GUI
* * Producer
* * * SMGTestConsole - This is a testing application that can send orders
* * Consumer
* * * SMGBankManager  - This get the order and then sends them on to the exchange.
* SMGFill - This is the fill that will go back to the GUI
* * Producer
* * * SMGBankManager - this will create the fill when it gets one back from the Exchange
* * Consumer
* * * SMGTestConsole - This is just for testing for now.
* SMGNewUser - This is a new user that is added to the system.
* * Producer
* * * SMGTestConsole - For now we just have a test console that is creating the orders.
* * Conumer
* * * SMGUserManager - This is responsible for validating users and creating new users that have been requested.
* UserAddFailed - Issue with adding user
* * Producer
* * * SMGUserManager - It send this if can't be added.
* NewPortfolio - Created a new portfolio for a given user
* * Producer
* * * SMGUserManager - Creates this once it adds a new user.
* NewPosition - This is a position in a given product
* * Producer
* * SMGUserManager - Creates one when a new user is setup.
* SMGPosition - We create one of these or update it if position changes
* * Producer
* * * SMGBankManager - For crypto you are buying and selling two positions.