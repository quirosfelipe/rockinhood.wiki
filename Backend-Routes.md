## BackEnd EndPoints
### Users
* POST /users - add user to users table
* GET /users/:id - return specific user from users table
* PUT /users/:id - update specific user from users table
* DELETE /users/:id - delete specific user from users table
​
### Stocks 
* GET /stocks/:stockSymbol - returns data from companies table
​
### Transactions 
* POST /transactions - posts a purchase transaction
* PUT /transactions  - updates a transaction from purchased to sold 
​
​
***

## BackEnd to YahooAPI EndPoints 
​
* GET/stock/get-detail - Get detail information of each stock (historical)
* GET/stock/get-histories - Get stock histories to draw charts
* GET/stock/get-news - Get the latest news related to a symbol, the result may be empty if there is no news in that region
​
​
***

__May be able to utilize the following for chart and movers functionality (TBD)__
* GET/market/get-movers - The live day gainers / losers / actives in specific region
* GET/market/get-charts - Get data to draw charts for a specific symbol and its comparisons
​
