# Model List:
***
* User
* Asset
* Transaction
* Company
* Watchlist

***
### Users Table
|    column            |    type       |    max length    |    default    |      constraints    |
|----------------------|---------------|------------------|---------------|:-------------------:|
|    full_name         |    varchar    |        50        |       no      |    not null         |
|    email             |    varchar    |        50        |       no      |    not null, unique |
|    hashedPassword    |    bytea      |                  |       no      |                     |
|    cashBalance       |    numeric    |                  |       no      |                     |

### Assets Table
|    column           |    type       |    max length    |    default    |                constraints              |
|---------------------|---------------|------------------|---------------|:---------------------------------------:|
|    userId           |    integer    |                  |       no      | not null, references: (users.id) |
|    transactionId    |    integer    |                  |       no      | not null, references: (transactions.id)  |

### Transactions Table
| column    | type    | max length | default | constraints                           |
|-----------|---------|------------|---------|---------------------------------------|
| companyId | integer |            | no      | not null, references:(companies.id) |
| shares    | integer |            | no      | not null                              |
| price     | numeric |            | no      | not null                              |
| buySell   | boolean |            | no      | not null                              |

### Companies Table
|    column               |    type           |    max length    |    default    |     constraints    |
|-------------------------|-------------------|------------------|---------------|:------------------:|
|    name                 |    varchar        | 50               |       no      |      not null      |
|    symbol               |    varchar        | 5                |       no      |      not null      |
|    description          |    text           |                  |       no      |      not null      |
|    ceo                  |    varchar        | 50               |       no      |      not null      |
|    employees            |    integer        |                  |       no      |      not null      |
|    headquarters         |    varchar(50)    | 50               |       no      |      not null      |
|    founded              |    numeric        |                  |       no      |      not null      |
|    marketCap            |    numeric        |                  |       no      |      not null      |
|    priceEarningRatio    |    numeric        |                  |       no      |      not null      |
|    dividendVield        |    numeric        |                  |       no      |      not null      |
|    averageVolume        |    numeric        |                  |       no      |      not null      |

### Watchlist Table
|      column     |      type     | max length | default | constraints                         |
|:---------------:|:-------------:|------------|---------|-------------------------------------|
|    userId       |    integer    |            | no      | not null, references:(users.id)     |
|    companyId    |    integer    |            | no      | not null, references:(companies.id) |
