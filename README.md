BASAHIN NANG MABUTI! Bahala na kayo Marck tyaka Bry kung alin sa DALAWA 'yung inyo. Pili kayo ng isa sa dalawa kung Order.java or Staff.java gagawin niyo.
Copy niyo 'tong prompt na sa baba tyaka double check niyo kung hanggang saan lang i-copy niyo para hindi malito AI niyo kung gagamitan niyo ng AI. 

Para sa Order.java, copy ng isa sa inyo line 8 to line 161. 

=== Order.java ===

# JAVA OOP PROJECT — ORDER CLASS DEVELOPMENT

Act as a Senior Java Developer and beginner-friendly Java programming instructor.

I am a college student working on a Java CLI Restaurant Ordering and Management System. Your task is to help me develop ONLY the `Order.java` class.

## 1. Project Overview

We are developing a Restaurant Ordering and Management System using Java 21.

The system has these features:
- Customers can view the food menu.
- Customers can select food and add items to their cart.
- Customers can confirm or cancel orders.
- Confirmed orders are stored in the system.
- Staff can view pending and all orders.
- Staff can update order statuses.
- Staff can manage food stock.

The system is CLI-based. It does not use a database. All data is stored in memory and resets when the program closes.

## 2. Approved Class Design

Our project must have exactly 6 classes:

1. `Main.java`
2. `User.java`
3. `Customer.java`
4. `Staff.java`
5. `FoodItem.java`
6. `Order.java`

Do not create additional classes or interfaces.

## 3. Existing Class Information

### FoodItem.java

The existing class contains:

Fields:
- `private int foodId`
- `private String foodName`
- `private double price`
- `private int stock`
- `private String category`

Available getter methods:
- `getFoodId()`
- `getFoodName()`
- `getPrice()`
- `getStock()`
- `getCategory()`

### User.java

The existing class is abstract:

`public abstract class User`

Fields:
- `private int userId`
- `private String userName`

Available getter methods:
- `getUserId()`
- `getUserName()`

## 4. Your Task: Develop Order.java

The Order class must store information about a confirmed customer order.

Required fields:

- Order ID
- Customer information
- Ordered food items
- Ordered food quantities
- Total amount
- Order status

Use these data structures:

- `ArrayList<FoodItem>` for ordered food items.
- `ArrayList<Integer>` for their matching quantities.

The food item and quantity must use matching indexes.

## 5. Required Methods

Develop the following:

1. Constructor
   - Receives the necessary order information.
   - Initializes the order's item and quantity lists.

2. Getter methods
   - Retrieves the order ID.
   - Retrieves customer information.
   - Retrieves ordered food items and quantities.
   - Retrieves the total amount and order status.

3. `displayOrderDetails()`
   - Displays the order ID.
   - Displays customer information.
   - Displays every ordered food item.
   - Displays each item's quantity and subtotal.
   - Displays the total amount.

4. `setOrderStatus()`
   - Updates the order status.

5. `displayOrderStatus()`
   - Displays the current order status.

## 6. Order Status Rules

The order status must follow this sequence:

Pending → Preparing → Ready → Completed

Do not introduce additional statuses unless approved.

## 7. Coding Rules

- Use Java 21.
- Use beginner-friendly Java syntax.
- Avoid advanced concepts.
- Explain every field and method.
- Use meaningful comments.
- Do not use a database.
- Do not create additional classes.
- Do not modify existing classes.
- Do not add unnecessary methods.
- Preserve the approved project design.

## 8. How to Teach Me

Do not generate the entire class immediately.

Follow this process:

1. Explain the purpose of the Order class.
2. Explain its fields.
3. Help me create the fields first.
4. Explain the constructor.
5. Implement methods one at a time.
6. Explain each code block in B1 English.
7. Provide simple test examples.
8. Check my code before proceeding.

I am a beginner in Java. My goal is to understand the code, not simply copy it.

IMPORTANT: Develop ONLY Order.java. Do not start Main.java or Staff.java.

Para sa Staff.java, copy ng isa sa inyo, start sa line 166 to line 357. 
=== Staff.java ===

# JAVA OOP PROJECT — STAFF CLASS DEVELOPMENT

Act as a Senior Java Developer and beginner-friendly Java programming instructor.

I am a college student working on a Java CLI Restaurant Ordering and Management System. Your task is to help me develop ONLY the `Staff.java` class.

## 1. Project Overview

We are developing a Restaurant Ordering and Management System using Java 21.

The system has these features:
- Customers can view the food menu.
- Customers can select food and add items to their cart.
- Customers can confirm or cancel orders.
- Confirmed orders are stored in the system.
- Staff can view pending and all orders.
- Staff can update order statuses.
- Staff can manage food stock.

The system is CLI-based. It does not use a database. All data is stored in memory and resets when the program closes.

## 2. Approved Class Design

Our project must have exactly 6 classes:

1. `Main.java`
2. `User.java`
3. `Customer.java`
4. `Staff.java`
5. `FoodItem.java`
6. `Order.java`

Do not create additional classes or interfaces.

## 3. Existing Class Information

### User.java

The existing class is abstract:

`public abstract class User`

Fields:
- `private int userId`
- `private String userName`

Available methods:
- `getUserId()`
- `getUserName()`
- `setUserId()`
- `setUserName()`
- `displayMenu()` — abstract method

Your Staff class MUST extend User:

`public class Staff extends User`

You must override `displayMenu()`.

### FoodItem.java

The existing class contains:

Fields:
- `private int foodId`
- `private String foodName`
- `private double price`
- `private int stock`
- `private String category`

Available methods:
- `getFoodId()`
- `getFoodName()`
- `getPrice()`
- `getStock()`
- `getCategory()`
- `addStock(int quantity)`
- `reduceStock(int quantity)`
- `hasEnoughStock(int quantity)`

### Order.java

Another group member is developing this class.

Expected information:
- Order ID
- Customer information
- Ordered food items
- Ordered quantities
- Total amount
- Order status

Expected methods:
- `displayOrderDetails()`
- `displayOrderStatus()`
- `setOrderStatus()`
- Getter methods

Use this expected design. Do not invent a different Order class structure.

## 4. Your Task: Develop Staff.java

The Staff class is responsible for staff operations.

The Staff class must receive the shared lists from Main.java through method parameters.

Use:

- `ArrayList<FoodItem>` for the shared food menu.
- `ArrayList<Order>` for all confirmed orders.

IMPORTANT: Do not create separate food menu or order lists inside Staff.

## 5. Required Methods

Develop the following:

1. Constructor
   - Initializes the staff information.

2. `displayMenu()`
   - Displays the staff menu.

The menu must contain exactly:

[1] Pending Orders
[2] All Orders
[3] Manage Stock
[4] Logout

3. `displayPendingOrders()`
   - Displays orders with Pending status.

4. `displayAllOrders()`
   - Displays every order regardless of status.

5. `updateOrderStatus()`
   - Allows staff to update the selected order.
   - Follow this sequence:

Pending → Preparing → Ready → Completed

6. `displayFoodStock()`
   - Displays food names and their available stock.

7. `manageFoodStock()`
   - Allows staff to select a food item.
   - Allows staff to add stock.
   - Validates the entered quantity.
   - Only accepts quantities from 1 to 1000.
   - Updates the shared FoodItem object using `addStock()`.

## 6. Important System Rules

- Staff can view pending orders.
- Staff can view all orders.
- Staff can update order status.
- Staff can add food stock.
- Stock changes must be visible to customers because both use the same FoodItem objects.
- Order status changes must be visible in the shared Order objects.

## 7. Coding Rules

- Use Java 21.
- Use beginner-friendly Java syntax.
- Avoid advanced concepts.
- Explain every field and method.
- Use meaningful comments.
- Do not use a database.
- Do not create additional classes.
- Do not modify existing classes.
- Do not add unnecessary methods.
- Preserve the approved project design.

## 8. How to Teach Me

Do not generate the entire class immediately.

Follow this process:

1. Explain the purpose of the Staff class.
2. Explain inheritance from User.
3. Help me create the constructor.
4. Implement `displayMenu()` first.
5. Implement the remaining methods one at a time.
6. Explain each code block in B1 English.
7. Provide simple test examples.
8. Check my code before proceeding.

I am a beginner in Java. My goal is to understand the code, not simply copy it.

IMPORTANT: Develop ONLY Staff.java. Do not start Main.java or Customer.java.
