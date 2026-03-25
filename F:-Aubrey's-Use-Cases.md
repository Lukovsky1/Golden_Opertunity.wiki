# **Clerk Check In**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Clerk

**Stakeholders and Interests:**

- Clerk: Desires to check the guest in quickly to get them to their room

- Guest: Interested in having a quick check in process to access their room

**Preconditions:**

The website must be up and running. The guest must have a reservation.

**Success Guarantee/Postconditions:**

The system will mark the guest as checked in and their billing will start from that moment on.

**Main Success Scenario:**

1. Guest arrives and meets the clerk

1. Guest gives name and booking details

1. Clerk enters details to check for reservation

1. Details are validated by system

1. Guest is marked as checked in and they begin to be billed. They gain access to the store.

**Extensions:**

5a. Room not available

1. Clerk will be notified by System and ask the guest for another room they would like.

1. Guest will give specifications and clerk will search for a room with those specifications

1. Guest will confirm room choice and clerk will be able to Modify Guest Reservation 

1. Clerk will Modify Info of Room that is unavailable to mark it as unavailable.

5b. Room Change Requested

1. Clerk will check the system for available rooms given guest specifications

1. Guest will confirm choice of room and clerk will be able to change room; see Modify Guest Reservation

**Special Requirements:**

If user wishes to leave after check in, see Clerk Check Out





# **Browsing for a Room**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Guest

**Stakeholders and Interests:**

- Guest: Interested in reserving accurate results quickly.

**Preconditions:**

The website must be up and running.

**Success Guarantee/Postconditions:**

A list of accurate results should appear within a few seconds. If there are no available rooms, this should be made evident. The user will not have had to log in.

**Main Success Scenario:**

1. The guest inputs the option to search for available rooms

1. The system will prompt the user to select criteria (e.g. check-in date, check-out date number of guests)

1. The guest enters their criteria

1. The system validates the input

1. The systems searches for rooms that are available for the specified criteria

1. The system returns a list of available rooms with their types and prices  

**Extensions:**

4a. Invalid criteria

1. System detects invalid input (e.g. check-out date earlier than check-in date).

1. The system returns an error message and requests corrected input

5a. No rooms available

1. The system finds no rooms with the criteria given

1. The system returns a message showing no available rooms

**Special Requirements:**

No user should have to log in to view rooms.





# **Clerk Creates Reservation**
## Use Case
**Scope:** Website

**Level:** User-goal

**Primary Actor:** Clerk

**Stakeholders and Interests:**

- Clerk: Interested in creating a reservation so the guest can access their room in a timely manner

- Guest: Wants to be able to have a room in a timely manner.

**Preconditions:**

The website is running. There has been no prior reservation for the guest or the guests details have been lost or corrupted.

**Success Guarantee/Postconditions:**

A new reservation is made for the guest. All appropriate information (including billing information) is assigned to the guest. The guest can access the store. They are able to be billed starting from the beginning of check-in.

**Main Success Scenario:**

1. The guest contacts or speaks with the clerk.

1. The clerk accesses the website and goes to create a new reservation.

1. The clerk asks for and receives relevant search criteria from the guest (dates, room type, price, etc.)

1. The system returns a list of available rooms matching the criteria

1. The guest gives confirmation for a room

1. The clerk obtains billing information from the guest and inputs it into the system

1. The system validates the information.

1. The system creates a new reservation for the assigned days.

**Extensions:**

3a. Invalid criteria

1. The system finds invalid input

1. The system returns an error message and requests corrected input

4a. No available room

1. The system finds no rooms matching the criteria

1. The system returns an error message indicating no available rooms

1. The clerk notifies the guest.

7a. Invalid Personal Information

1. The system finds the given information to be invalid (e.g. card expired, nonexistent email)

1. The system relays an error message and requests valid information

7b. Information on file

1. Clerk will ask the guest if the given information is good for use

1. Upon affirmation will use the information on file.

**Special Requirements:**