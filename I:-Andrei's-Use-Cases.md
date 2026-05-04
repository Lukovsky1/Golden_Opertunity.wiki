# **Guest Cancellation After Two Day Deadline**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

* Guest: Tries to cancel their reservation after the two day deadline in which they will be charged

* Corporation (if corporate): Pays for the employees bill for the cancellation

* Payment Processors: Processes payments for the user/corporation

**Preconditions:**

* The website is running

* The user is logged into their account

* They have already made a reservation

* The check-in date is two or less days away

**Success Guarantee/Postconditions:**

* The reservation is cancelled and the bill is sent to the corresponding recipient

* That room’s status is changed to available for the dates that the reservation was under

* The reservation and payment lists are updated.

**Main Success Scenario:**

1. The guest locates their reservation details.

1. The guest proceeds to cancel their reservation.

1. The system checks the date of cancellation with the check-in date, confirming that it was made after the two day deadline before charge.

1. The system cancels the reservation.

1. The system confirms the reservation was cancelled.

1. The system checks the status of the guest and sends a bill for 80% of the cost for a single-nights stay to the corresponding recipient.

1. The system changes the reserved room’s status to available.

1. The system updates the reservation and payment lists (if payment has occurred) for the hotel manager to review if needed.

**Extensions:**

7a. Guest is not a corporate guest:

1. The system checks the status of the guest.

1. The system sends a bill 80% of the cost for a single night's stay directly to them.

1. The rest follows the sequence of events in the main success scenario.

7b. Guest is a corporate guest:

1. The system checks the status of the guest.

1. The system sends a bill 80% of the cost for a single night's stay to their corporation.

1. The rest follows the sequence of events in the main success scenario.

3a. Cancellation Occurs Before Two Day Deadline:

1. The system checks the date of cancellation with the check-in date

1. The system confirms that it was made before the two day deadline before charge.

1. The system does NOT send the guest a bill.

1. The rest follows the sequence of events in the main success scenario.





# **Clerk Generate Billing**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Clerk

**Stakeholders and Interests:**

* Clerk: Responsible for generating the guest’s bill (store and stay) after the guests checks out

* Guest: Charged with the bill that the clerk generates

* Corporation (if corporate): Pays for the employees bill for the stay and store

* Payment Processors: Processes payments for the user/corporation

**Preconditions:**

* The website is running

* The clerk has logged into their account

* The guest has linked their credit card information to their reservation

**Success Guarantee/Postconditions:**

* The clerk generated the bill for the stay and store and has processed payment

**Main Success Scenario:**

1. The clerk searches for the guests reservation by searching for their name or phone number

1. The system returns the guests reservation information

1. The clerk locates the billing information

1. The system adds amount of transactions made during the guests stay, adding it to the amount needed for the stay

1. The system generates a summary of the bill and a total amount

1. The clerk charges the card used under the reservation (company card if the guest is corporate)

1. The system validates the payment

1. The system returns a valid payment

1. The clerk proceeds with the rest of the checkout

**Extensions:**

7a. Invalid Payment:

1. The system detects that the card for the payment was declined

1. The system returns an error that the card was declined

1. The system returns to the bill summary and total

1. The clerk asks the guest if they want to pay with a different card or pay cash

1. If the guest chooses a different card then the previous steps are repeated

1. If the guest chooses cash, then the clerk counts the total

1. The clerk validates the amount needed for the total bill

1. The clerk notifies the system that payment was received

1. The system validates the payment and returns a valid payment

**Special Requirements:**

The system can generate a bill for an early checkout.





# **Clerk Cancels Reservation**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Clerk

**Stakeholders and Interests:**

* Clerk: Interested in canceling the reservation of a guest if they do not show up without communication

* Guest: Their reservation will be cancelled and they will be notified

**Preconditions:**

* The website is running

* The clerk has logged into their account

* The guest has not communicated about not showing up for their check in time

* The guest has communicated that they want their reservation to be cancelled

**Success Guarantee/Postconditions:**

* The clerk cancelled the reservation of the guest

* That room’s status is changed to available for the dates that the reservation was under

* The reservation and payment lists are updated.

**Main Success Scenario:**

1. The clerk searches for the guests reservation by searching for their name or phone number

1. The system returns the guests reservation information

1. The clerk proceeds to cancel the reservation of the guest

1. The system checks if the reservation was cancelled before or after the two day deadline before billing and proceeds with the corresponding steps

1. The system confirms that the reservation was cancelled

1. The system changes the room’s status to available

1. The system updates the reservation and payment lists (if payment has occurred)

**Extensions:**

4a. Reservation Cancelled Before Two Day Deadline:

1. The system checks the date of cancellation with the check-in date

1. The system confirms that it was made before the two day deadline before charge.

1. The system does NOT send the guest a bill.

1. The rest follows the sequence of events in the main success scenario.

4b. Reservation Cancelled After Two Day Deadline:

1. The system checks if the guest was corporate or not

1. The system sends a bill 80% of the single-nights stay to the corresponding recipient

1. The rest follows the sequence of events in the main success scenario.

## Andrei's Use Cases Video
Note: Due to the size of the video I was unable to attach the video to github; however this link contains the video.

Use Cases Video: https://drive.google.com/file/d/1YqKHrPVffq75gbXkIpaCkCsWHDP1ZlvK/view?usp=sharing