## BackEnd EndPoints
### Users
* POST /users - creates a new user
* POST /users/token - creates token to authenticate and login user
* POST /user/guest - guest user login route

***
### Stocks 
* GET /stocks/newslist - populates the financial news list
* GET /stocks/:stock - returns company information
* GET /stocks/:stockSymbol - returns data from companies table
* GET /stocks/chartinfo/:stockSymbol - returns 30 last days of historical stock prices
* GET /stocks/stockinfo/:stockSymbol - returns most recent stock price

***
### Transactions 
* POST /transactions/:userId - creates a new transaction
* GET /transactions/:userId - returns all transactions for a given user
* PUT /transactions/:stockSymbol - updates a transaction from purchased to sold 
​

***
### Watchlists
* POST /watchlists/:userId - adds a stock to user's watchlist
* GET /watchlists/:userId - returns all the stocks on a users's watchlist
* DELETE /watchlists/:stockId - deletes a stock from a user's watchlist


***
### BackEnd to YahooAPI EndPoints 
* GET /API/get-histories - Get stock histories to draw charts
* GET /API/get-news - Get the latest news related to a symbol, the result may be empty if there is no news in that region
​
​

​
