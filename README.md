# fulfilio
"Order Fulfilment &amp; Inventory Allocation Service"
The real-world problem

Imagine a quick-commerce app like Blinkit or Zepto. It has warehouses (dark stores) full of products. Thousands of customers place orders every minute.

The backend has to answer questions like:

Is this product actually available right now?
If I promise it to this customer, how do I make sure nobody else gets it?
What if two customers order the last item at the same second?
What if the customer cancels, or never pays? Where does the stock go?
At what stage is each order right now?

If a system gets these wrong, you get overselling (customers pay for items that don't exist), wrong stock counts and angry customers. Getting this right is what your project does.

What your application is

A backend only (no frontend). It exposes REST APIs that a mobile app, a website or Postman could call. Your application keeps track of products, warehouse stock and orders, and enforces the business rules between them.

The key idea: available vs reserved stock

This is the heart of the project. Each product in a warehouse has two numbers:

Available: can still be sold
Reserved: promised to orders that aren't shipped yet

Say a warehouse has 10 packs of milk (available 10, reserved 0).

Customer places an order for 2. Available becomes 8 and reserved becomes 2. The milk is held for this customer.
The order is dispatched. The reserved 2 leave the warehouse for good.
Or the customer cancels. Available goes back to 10 and reserved back to 0.

If the order is placed but never confirmed, the reservation can expire after some time and stock is released automatically (you'll build that in Phase 3).

An order's life

An order moves through fixed stages:

PLACED → CONFIRMED → PACKED → DISPATCHED → DELIVERED
   ↓          ↓
        CANCELLED

The rules matter. You can't dispatch an order that was cancelled. You can't cancel an order that is already delivered. Your code enforces these transitions, which is real business logic and a great interview talking point.

Who does what
User	Actions
Customer	Place an order, cancel it, check its status
Warehouse staff	Add stock, mark orders packed or dispatched
Admin	Add products and warehouses, see reports
A full example flow
Admin creates the product "Amul Milk 500ml" and a warehouse "Bengaluru Dark Store 1".
Warehouse staff add 10 units of stock.
A customer calls POST /orders for 2 packs.
Your service checks the product exists, then checks stock is enough.
If stock is enough, it creates the order and reserves 2 units. Both happen together, and if anything fails, neither happens (this is @Transactional).
If stock is not enough, it returns a clear error such as "Only 1 unit available".
Staff move the order through the stages until it is delivered.
If the customer cancels, the reserved stock is released.
How the code is organised

Think of five small areas, each with controller, service, repository and entities:

Product: what is sold
Warehouse: where it is stored
Stock: how many units of each product are in each warehouse
Order: what the customer asked for and its status
Reservation: the record linking an order to held stock

They interact mainly in one place: when an order is placed, the Order part asks the Inventory part to reserve stock.
