# Welcome to Stock Market Game Wiki!!!
## Overview
This game is to teach you about markets.  It will be more than just a game of trading stocks.  to start out with you will trade crypto currencies.  One of the reasons I chose that is that it is easy to get real-time data and the market moves a lot.  I will add stock shortly after that.
## Current Components
* GDAX Feed Handler - This is responsible for getting real-time data from GDAX.  I am only processing the last trades not all the book messages.  Reason for this is just to get top of book messages.  For most securities there should be enough updates.  If needed I will get book messages and parse them.
* DbWriter - This is responsible for writing the top of book messages to the database.  I might later on have it write many more messages as they get added to the system.  Currently orders and fills are being sent to the database by the processes that create them.
* SMGExchange - This is the exchange that will fill orders.  Order will be sent and it will fill them at the market price.  If the order is a buy it will fill at the offer.  If it is a sell order it will fill at the bid.  I plan to allow for limit prices.  That will come soon.  This process writes the orders it receives to database and also the fills it generates.
* SMGSimulator - I wanted to be able to test the exchange.  I wrote a simulator that round robins a set of crypto currencies and sends them to the SMGExchange on a timer.  This writes the orders created and the fills it receives to the database.
* SMGUserManager - This is responsible for adding new users and making sure to check first if users exist.  Also will be used to validate login.
## Technology
* Kafka - I use Kafka for the message bus.  I don't want a monolithic process.  Instead I want a bunch of small processes communicating with one another.  This helps isolate functionality.  Kafka main two functions is to publish on a topic and to subscribe on a topic.
* MySQL - I store all the data in a MySQL database.  This currently includes top of book, orders, and fill data.  As I add more functionality I will store it in the MySQL database.  I also use this to handle recovery.  I chose this database because it is easy to use, resilient, and performant.
* GitHub - I am storing all my source code in git. I am also using GitHub to manage the project and to do all my documentation.  It is simply the best tool not only for code management but also for managing the project.
