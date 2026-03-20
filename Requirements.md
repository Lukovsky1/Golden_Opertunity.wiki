# **Functional Requirements**

## System:
1. The system must have unique identifiers for each room

2. The system must have the capability to check and determine availabilities.

3. The system must have an accurate count of all guests residing in the hotel

4. The system must allow for all users to sign up and log in to their accounts

5. The system must allow for a fast log in system.

## Guest:
1. A guest must be able to search for a room without logging in.

2. A guest must be able to input different search criteria to view specific types of rooms.

3. A guest must be able to purchase items from the store if they are checked in.

4. A guest must be able to extend their stay/modify their reservation before and after check-in.

## Clerk:
1. A clerk must be able to modify the information of a room (including availabilities, its type, its state, etc.)

2. A clerk must be able to modify their own info.

3. A clerk must have the ability to modify any given reservation at any given time (e.g cancelling a reservation when a guest hasn’t checked in after their check-in time).

## Admin:
1. An admin must be able to change the passwords of any user who has created an account in the system.

2. An admin must have the capability to create new clerks and admins.




# **Non-Functional Requirements**

## System:

## Guest:
1. If guest cancels early, they should be charged the amount of nights they stayed plus 80% of the last night they stayed.

   a. For example, if they booked a 5 night stay at a rate of 00 per night and they checked-out on the 3rd day, they would be charged for the two nights they stayed as well as an additional 80% of the night they did not stay equaling 80.

2. A guest is billed immediately after their check-out time (if their check-out time is 1:00 PM, they are billed at 1:00 PM) unless they check out earlier than their scheduled time.

## Clerk:

## Admin: