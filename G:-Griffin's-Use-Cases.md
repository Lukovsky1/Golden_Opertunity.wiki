# **Book Deluxe Room**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in reserving a specific room to stay at the hotel for a specified time

- Corporation (if corporate): Pays for the employee to stay at the hotel

- Payment Processors: Processes payments for the user/corporation

- Government (Tax Agencies): Wants to receive tax for the purchase of a reservation

**Preconditions:**

The website must be up and running. The user must be able to log in/sign up.

**Success Guarantee/Postconditions:**

The user should have confirmation of the reservation. The hotel system should mark the room as unavailable for the date range specified. Preliminary charges are billed to their account to mark the transaction.

**Main Success Scenario:**

1. The guest goes to the website, looking for rooms without logging in.

1. The guest finds a room they like and checks the price and room specifics.

1. They draft a reservation and are able to specify a start/end date, specific room, and see billing details (address) before making the reservation. User will be prompted to see if they are a corporate entity.

1. They are prompted to either log in or sign up to finalize the reservation.

1. System confirms the user has an account.

1. Reservation is created and logged. 

1. The user is billed for the advance.

1. They are taken to a confirmation screen.

**Extensions:**

4a. User does not have an account (Sign Up):

1. User will be prompted to input: name, password, and email.

1. New information will be checked alongside prior information to ensure uniqueness

    a. If not unique: will prompt to re-enter information

1. User information is logged

4b. User is already logged in:

1. The user will move to step 5

3a. Corporate User: 

1. The user will input the information of their corporation, including billing details

1. The system will bill the corporation.

**Special Requirements:**

Users should be able to save their billing information for future reservations.





# **Clerk Modify Information of Room**
## Use Case
**Main Success Scenario:**

1. Clerk logs into the system and finds a room they want to modify.

1. Clerk selects the room and changes/adds information to that room.

1. Clerk saves his changes and submits them to the system, where they are saved and logged.

1. Any guests viewing this room after the changes will see the modified information.

**Extensions:**

1a. Clerk does not have an account

1. Admin creates a new clerk account for the user.

1. Clerk uses that account to log in to the system.

2a. Clerk wants to modify a Room that is not in the system

1. Clerk will create a new room object in the system

**Special Requirements:**

No room can have the same room number as another room.




# **Clerk Adds New Room**
## Use Case
A clerk wishes to add a new room to the system. The clerk logs into the system and drafts a new room object with required details. The room must have a unique room number and must exist within the hotel. The clerk saves his draft and submits it to the system, where it is saved and logged. Any guests browsing for rooms in the system should now see the new room.