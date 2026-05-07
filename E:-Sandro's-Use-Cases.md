# **Guest Browses for Items in the Shop**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in browsing available products and viewing accurate product details quickly

**Preconditions:**

The website must be up and running.

**Success Guarantee/Postconditions:**

The system returns accurate product listings and details. The user is informed of product availability.

**Main Success Scenario:**

1. The guest accesses the website

1. The guest selects the store option

1. The system returns a list of available products with basic information (name, price, image)

1. The guest selects a product

1. The system returns detailed information about the selected product, including description and price, and displays the product’s current availability

1. The guest continues browsing or exits shop

**Extensions:**

3a. No products available:

- The system informs the guest that there are no products available

5a. Product no longer available:

- The system informs the guest that the product is not available

**Special Requirements:**

Prices and availability should reflect real-time inventory data

---

## SSD
<img width="412" height="567" alt="image" src="https://github.com/user-attachments/assets/6a624c9e-1893-4196-afa0-38427078a5d6" />

---

## Operation Contracts
**Operation Contract 1:** viewStore

**Operation: viewStore()**

**Cross References:** Use Case: Guest Browses for Items in Shop

**Preconditions:**

1. The website is running

**Postconditions:**

1. A list of available ProductDescription objects is derived and returned

1. No ProductDescription nor ProductInventory object is created, removed, nor modified

 

**Operation Contract 2: viewProductDetails**

**Operation: viewProductDetails(productID)**

**Cross References:** Use Case: Guest Browses for Items in Shop

**Preconditions:**

1. The product identified by productID exists in the store list

**Postconditions:**

1. Detailed information for the ProductDescription(productID) is derived and returned

1. No ProductDescription nor ProductInventory object is created, removed, nor modified

 

**Operation Contract 3: getAvailability**

**Operation: getAvailability(productID)**

**Cross References:** Use Case: Guest Browses for Items in Shop

**Preconditions:**

1. The product identified by productID exists in the store list

**Postconditions:**

1. The current availability status for productID is derived and returned from inventory

1. No ProductDescription, ProductInventory, ShoppingCart, Order, or PaymentDetails object is created, removed, or modified

---

## Sequence Diagrams
<img width="1416" height="692" alt="image" src="https://github.com/user-attachments/assets/e38966df-3c3b-4ebf-9621-86ad7c13aaf7" />
<img width="1010" height="610" alt="image" src="https://github.com/user-attachments/assets/84be2ad8-4d86-4285-906b-25017ea48a6a" />
<img width="1270" height="816" alt="image" src="https://github.com/user-attachments/assets/8f9875f4-9293-4448-a514-c30e2a89245a" />

---

# **Guest Add Items to Cart**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in adding available products to their cart

**Preconditions:**

The website must be up and running.

**Success Guarantee/Postconditions:**

The product is added to their cart.

**Main Success Scenario:**

1. The guest requests to add a specific product to their cart.

1. The system verifies that the guest is authenticated.

1. The system verifies that the guest has a valid reservation.

1. The system verifies that the product exists and enough stock is available

1. The selected product is added to the guest’s cart

1. The guest can continue modifying their cart or checkout

**Extensions:**

2a. The guest is already logged in:

- The system automatically skips to verify their reservation

2b. The guest does not have an account:

- The system notifies the guest that they need to create an account in order to add to the cart

2c. The guest enters the incorrect information:

- The system notifies the guest that they have entered incorrect information and prompts them to try again

3a. The guest does not have a reservation:

- The system notifies the guest that they need to have a reservation in order to add to the cart

4a. The product is out of stock:

- The system notifies the guest that the product is out of stock

**Special Requirements:**

The reservation must be valid.

---

## SSD
<img width="427" height="341" alt="image" src="https://github.com/user-attachments/assets/ac70157c-f7e9-444f-b9e6-ccaed695ad4a" />

---

## Operation Contracts
**Operation Contract 1: addProductToCart**

**Operation: addProductToCart(productID)**

**Cross References:** Use Case: Guest Add Items to Cart

**Preconditions:**

1. The website is running

1. The product identified by productID exists in the store

**Postconditions:**

1. If the guest is authenticated, has a valid reservation, and enough product is in stock:

- An association between ShoppingCart and ProductDescription(productID) is created. ProductDescription(productID) is added to the guest’s ShoppingCart

1. Otherwise:

- The ShoppingCart object is not modified.

- No ProductDescription, ProductInventory, Order, or PaymentDetails object is created, removed, or modified.

---

## Sequence Diagrams

<img width="1516" height="823" alt="image" src="https://github.com/user-attachments/assets/82a776da-dc5e-4485-912f-392595e8fd8f" />

---

# **Valid Store Purchase**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in making a valid store purchase

- Payment Processors: Interested in securely processing payment

- Store Staff: Interested in receiving accurate order information

**Preconditions:**

The website must be up and running. The guest has items in their cart.

**Success Guarantee/Postconditions:**

The payment is successfully processed and an order is created. Store staff are notified to fulfill the order.

**Main Success Scenario:**

1. The Guest submits a request to complete the purchase

1. The system calculates the total cost of the Cart

1. The system receives payment details from the Guest

1. The system validates the payment details 

1. The system submits the payment request to the Payment Processor

1. The Payment Processor authorizes the transaction

1. The system records the successful Payment transaction

1. The system creates an order and notifies the store staff so that the order can be fulfilled

1. The system returns the receipt

**Extensions:**

4a. The guest enters invalid billing information:

- The system notifies the guest that the information is invalid and requests them to try again

6b. Payment processing fails:

- The system notifies the guest that payment failed and requests another method.

**Special Requirements:**

Payment processing must be secure.

---

## SSD
<img width="516" height="357" alt="image" src="https://github.com/user-attachments/assets/1aae0d18-9f0c-4e85-9802-21ab911689ad" />

---

## Operation Contracts

**Operation Contract 1: checkout**

**Operation: checkout(paymentDetails)**

**Cross References:** Use Case: Valid Store Purchase

**Preconditions:**

1. The website is running

1. The guest has items in their cart.

**Postconditions:**

1. If the payment details are valid, enough stock is available, and payment succeeds:

* A new Order is created.

* The Order is associated with the Guest.

* The Order is associated with the items in the ShoppingCart.

* ProductInventory stock is reduced for each purchased item.

* The ShoppingCart is cleared.

* Store staff notification is sent.

1. Otherwise:

* No Order is completed.

* The ShoppingCart remains unchanged.

* ProductInventory stock remains unchanged.

* Store staff are not notified.

---

## Sequence Diagram

<img width="1427" height="823" alt="image" src="https://github.com/user-attachments/assets/e93a69eb-36b6-4990-9f7f-d317859e3a05" />
<img width="1412" height="852" alt="image" src="https://github.com/user-attachments/assets/1140ad4c-661a-40c1-966f-044a16d72615" />

