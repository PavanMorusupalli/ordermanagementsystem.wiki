# "Order Management System"

This project is to develop a simple Order State Management System, where we maintain the state of the Order and return the latest state or all the states of the Order, along with Trade event which gets triggered automatically when a new order is successfully created. I have provided a basic REST api for submitting the command and quering the state of the order from the system.

## Domain Overview:
In this OMS, a client can enter a command to create a new Order. On each order, user can amend the order or cancel the order. The state of the Order is determined by the values passed in the input (New, Amend, Cancel) and also Trade event is triggered for new accepted Order and listens to Order events and changes states accordingly. User can query the latest order/trade state by its OrderId and also history of order/trade states.

## High level Architecture Design:

![Architecture diagram](https://github.com/PavanMorusupalli/ordermanagementsystem/blob/master/Diagram.JPG)
![EventStore diagram](https://github.com/PavanMorusupalli/ordermanagementsystem/blob/master/Snippet.JPG)

## Design Choices:
### Event Sourcing and CQRS Pattern -
I used Event Driven paradigm using Event sourcing pattern to not just get the latest state of the order but also sequence of events to reach current state.
Event Sourcing ensures that all changes to application state are stored as a sequence of events. Not just can we query these events, we can also use the event log to reconstruct past states, and as a foundation to automatically adjust the state to cope with retroactive changes.

* The writes/commands are all on the domain model side and processed by aggregates.
* The reads/queries are both in the domain model side and in the read model side -
* * The queries in the domain model side are only allowed when the data we need is a single aggregate itself. The reason being that we can only query the event store by aggregate id and we can actually fulfill those queries by replaying that single aggregate events.
* * For any other kind of query, we don't want to compromise the domain model. Therefore, I create read models to fulfill those queries. They are basically projections, potentially built from different events and aggregates that can be queried by more appropriate fields.

### Ports and Adapter structure -
For the Domain Model, I chose the Ports and Adapters structure because to decouple the application's core logic from the services it uses. This allows different services to be plugged in, and it allows the application to be run without these services.

### Order of events -
I am maintaining event version number for ordering. I used it in two ways,
* In write/command side, I use it for protecting ourselves from race conditions via optimistic locking;
* In the read/query side, I use it for commutative reasons, meaning events can come out of order and we can still handle them properly.

### DDD and Aggregates -
I chose Aggregate design pattern in Domain-Driven Design. A DDD aggregate is used to maintain cluster of Order related domain objects that can be treated as a single unit. Here, Order and its related items amend and cancel, these will be separate objects, but it's useful to treat the order (together with its line items) as a single aggregate.

### REST api -
Client connections (Command/Query) via HTTP RESTful api.

### Event replaying -
When replaying events, we don't want to execute any business logic because we can't change history. We only want to do assignments.
A simple example is with a Order Amend event: instead of adding the amend amount to the quantity when replaying (business logic), we want the updated quantity already available so that we can just assign it. This makes it possible to replay the event multiple times with the same outcome.

### Ordering of events -
In this project, I used explicit event versioning for event ordering.
* In the write/command side, we use it for protecting ourselves from race conditions via optimistic locking;
* In the read/query side, we use it for commutative reasons, meaning events can come out of order and we can still handle them properly.

## Running the application:
### Requirements -
* Java 11
* Maven

### Building the application -
maven clean verify

[Build Log](https://github.com/PavanMorusupalli/ordermanagementsystem/blob/master/Build_log)

### Starting the application -
_java -jar target\order-management-system-1.0-SNAPSHOT.jar server src/environments/development.yml_

### Available Commands -
* **Create a new order**

`POST    /order (com.mdaqtest.ordermanagementsystem.port.incoming.adaptor.resources.order.OrderResource)`

* **Amend a quantity on an existing order**

`POST    /order_amend/{id} (com.mdaqtest.ordermanagementsystem.port.incoming.adaptor.resources.order.amend.AmendResource)`

* **Cancel an existing order**

`POST    /order_cancel/{id} (com.mdaqtest.ordermanagementsystem.port.incoming.adaptor.resources.order.cancel.CancelResource)`

* **Get latest state of a given order**

`GET     /order_state/{id} (com.mdaqtest.ordermanagementsystem.port.incoming.adaptor.resources.order.OrderStateResource)`

* **Get all the states of a given Order**

`GET     /order_states/{id} (com.mdaqtest.ordermanagementsystem.port.incoming.adaptor.resources.order.OrderStatesResource)`

* **Get latest state of Trade**

`GET     /trade_state/{id} (com.mdaqtest.ordermanagementsystem.projection.trade.TradeStateResource)`

* **Get all the states of a Trade**

`GET     /trade_states/{id} (com.mdaqtest.ordermanagementsystem.projection.trade.TradeStatesResource)`

### **Usage examples** -

* **Request - New Order creation, OrderId = 123**

`>>curl http://localhost:8080/order -X POST -H "Content-Type: application/json" -d @"https://github.com/PavanMorusupalli/ordermanagementsystem/blob/master/order.txt"`

* **Get the state of the Order(OrderId=123)**

`>>curl http://localhost:8080/order_state/123`

Output

{"orderId":123,"timestamp":1565959112901,"version":1,"securityId":"ITG","quantity":200,"price":100,"leavesQuantity":200,"direction":"BUY","accountNumber":"ITG","request":"NEW","orderState":"NEW_ACCEPTED","type":"ORDER_CREATE"}

* **Request - Amend of quantity = -100 is sent to OMS for OrderId = 123"**

`>>curl http://localhost:8080/order_amend/123 -X POST -H "Content-Type: application/json" -d @"https://github.com/PavanMorusupalli/ordermanagementsystem/blob/master/order_modify.txt"`

* **Get the latest state of the Order(OrderId=123)**

`>>curl http://localhost:8080/order_state/123`

Output

{"orderId":123,"timestamp":1565959152802,"version":2,"securityId":"ITG","quantity":200,"leavesQuantity":100,"price":100,"direction":"BUY","accountNumber":"ITG","request":"AMEND","orderState":"AMEND_ACCEPTED","type":"ORDER_AMEND"}

* **Get all the available states of the Order(OrderId=123)**

`>>curl http://localhost:8080/order_states/123`

Output

[{"orderId":123,"timestamp":1565959112901,"version":1,"securityId":"ITG","quantity":200,"price":100,"leavesQuantity":200,"direction":"BUY","accountNumber":"ITG","request":"NEW","orderState":"NEW_ACCEPTED","type":"ORDER_CREATE"},{"orderId":123,"timestamp":1565959152802,"version":2,"securityId":"ITG","quantity":200,"leavesQuantity":100,"price":100,"direction":"BUY","accountNumber":"ITG","request":"AMEND","orderState":"AMEND_ACCEPTED","type":"ORDER_AMEND"}]

* **Get the latest state of Trade(OrderId=123)**

`>>curl http://localhost:8080/trade_state/123`

Output

{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":100,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":100,"tradedPrice":100,"timestamp":1565959152802,"version":2,"state":"AMEND"}

* **Get all the states of Trade(OrderId=123)**

`>>curl http://localhost:8080/trade_states/123`

Output

[{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":200,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":0,"tradedPrice":0,"timestamp":1565959112901,"version":1,"state":"NEW"},{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":100,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":100,"tradedPrice":100,"timestamp":1565959152802,"version":2,"state":"AMEND"}]

* **Request - send a cancel order(OrderId=123)**

`>>curl http://localhost:8080/order_cancel/123 -X POST -H "Content-Type: application/json"`

* **Get the latest state of the Order(OrderId=123)**

`>>curl http://localhost:8080/order_state/123`

Output

{"orderId":123,"timestamp":1565959259271,"version":3,"securityId":"ITG","quantity":200,"leavesQuantity":0,"price":100,"direction":"BUY","accountNumber":"ITG","request":"CANCEL","type":"ORDER_CANCEL"}

* **Get all the states of the Order(OrderId=123)**

`>>curl http://localhost:8080/order_states/123`

Output

[{"orderId":123,"timestamp":1565959112901,"version":1,"securityId":"ITG","quantity":200,"price":100,"leavesQuantity":200,"direction":"BUY","accountNumber":"ITG","request":"NEW","orderState":"NEW_ACCEPTED","type":"ORDER_CREATE"},{"orderId":123,"timestamp":1565959152802,"version":2,"securityId":"ITG","quantity":200,"leavesQuantity":100,"price":100,"direction":"BUY","accountNumber":"ITG","request":"AMEND","orderState":"AMEND_ACCEPTED","type":"ORDER_AMEND"},{"orderId":123,"timestamp":1565959259271,"version":3,"securityId":"ITG","quantity":200,"leavesQuantity":0,"price":100,"direction":"BUY","accountNumber":"ITG","request":"CANCEL","type":"ORDER_CANCEL"}]

* **Get the latest state of Trade(OrderId=123)**

`>>curl http://localhost:8080/trade_state/123`

Output

{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":0,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":0,"tradedPrice":0,"timestamp":1565959259271,"version":3,"state":"CANCEL"}

* **Get all the states of Trade(OrderId=123)**

`>>curl http://localhost:8080/trade_states/123`

Output

[{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":200,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":0,"tradedPrice":0,"timestamp":1565959112901,"version":1,"state":"NEW"},{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":100,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":100,"tradedPrice":100,"timestamp":1565959152802,"version":2,"state":"AMEND"},{"orderId":123,"securityId":"ITG","quantity":200,"leavesQuantity":0,"price":100,"direction":"BUY","accountNumber":"ITG","tradeId":1123,"tradedQuantity":0,"tradedPrice":0,"timestamp":1565959259271,"version":3,"state":"CANCEL"}]

## Assumptions -
1. Trade will be automatically triggered, once the order state goes to NEW_ACCEPTED.

2. We can only amend/modify Quantity of the order. No other field changes are accepted as of now.

## What can be done better?
1. To use a better message bus library like "Kafka" or use framework like "Eventuate" for Event Sourcing, which internally uses Kafka and MySQL.

2. To use Cassandra or Redis for in-memory event store(s).

3. More scenario testing along with integration tests.

4. UI for clients for Command/Query.

5. Entitlement service and security.

6. Better Javadoc.