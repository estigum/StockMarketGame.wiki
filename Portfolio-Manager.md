# Description
This process main responsibility will be calculating the current value of the portfolio and the daily P/L.  Other things this process will do is mark the position at end of day.  The end of day marking will be the value of the portfolio at that given time. We will use that to calculate daily P/L. Other calculations will be /L over lifetime, Year to date P/L, and month to date P/L
## Startup
* Load all user, position, and portfolio
* Load initial prices
* Subscribe to all prices
* Subscribe to user, position, and portfolio updates
* Calculate initial portfolio value. This will also be how we calculate on other updates
* * Portfolio value will be in USD. We need to take position * price and sum them all up.  for USD it will just be what the position is.
* If we trade say BTC-ETH then we will need to be able to convert that to USD.
* Calculate P/L - This will consist of dollars made or lost and the percent change
* * Dollars change = current portfolio value - last snap
* * Percent Change = (current portfolio value - last snap)/last snap
## When to snap Portfolio value and P/L
* Position updates
* Price updates
## Portfolio Manager
* Hold a dictionary of users portfolios
* Hold a dictionary of dictionaries of user positions
* Hold a dictionary of symbols and the users that have positions. Will allow us to know who to recalculate.
* Hold a dictionary of prices for calculating value.  I think we should just use mid.
* Method for updating portfolio based on a price that comes in.
* Method for a position update comes in.
* Method to do initial calculation for all portfolios.
## What this will publish
* Portfolio Update
* * Includes portfolio value, daily P/L, monthly P/L, yearly P/L, life of portfolio P/L, and userId
* Snapped portfolio value
* * Includes date, value, userId
