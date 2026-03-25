# **Guest Browses for Items in the Shop**
## Use Case 18:
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in browsing available items and viewing accurate item details quickly

**Preconditions:**

The website must be up and running.

**Success Guarantee/Postconditions:**

The system returns accurate item listings and details. The user is informed of item availability.

**Main Success Scenario:**

1. The guest accesses the website

1. The guest selects the store option

1. The system returns a list of available items with basic information (name, price, image)

1. The guest selects an item

1. The system returns detailed information about the selected item (description, price, availability)

1. The guest continues browsing or exits shop

**Extensions:**

3a. No items available:

- The system informs the guest that there are no items available

5a. Item no longer available:

- The system informs the guest that the item is not available

**Special Requirements:**

Prices and availability should reflect real-time inventory data




# **Guest Add Items to Cart**
## Use Case 7:
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in adding available items to their cart

**Preconditions:**

The website must be up and running.

**Success Guarantee/Postconditions:**

The item is added to their cart.

**Main Success Scenario:**

1. The guest requests to add a specific item to their cart.

1. The system verifies that the guest is authenticated.

1. The system verifies that the guest has a valid reservation.

1. The system verifies that the item is in stock.

1. The selected item is added to the guest’s cart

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

4a. The item is out of stock:

- The system notifies the guest that the item is out of stock

**Special Requirements:**

The reservation must be valid.




# **Valid Store Purchase**
## Use Case 6:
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

1. The system receives billing information from the Guest

1. The system validates the billing information

1. The system submits the payment request to the Payment Processor

1. The Payment Processor authorizes the transaction

1. The system records the successful Payment transaction

1. The systen returns the receipt

1. The system creates an order and notifies the store staff so that the order can be fulfilled

**Extensions:**

4a. The guest enters invalid billing information:

- The system notifies the guest that the information is invalid and requests them to try again

6b. Payment processing fails:

- The system notifies the guest that payment failed and requests another method.

**Special Requirements:**

Payment processing must be secure.