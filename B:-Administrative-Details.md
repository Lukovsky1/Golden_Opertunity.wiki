# **Hours Worked**

Aubrey Bedford - 30 hrs

Andrei Kuvshinikov - 30 hrs

Alessandro Diaz - 30 hrs

Habiba El Yousfi - 30 hrs

Griffin Roe - 30 hrs

Lucas Ulibarri - 30 hrs




# **Roles**

Aubrey Bedford - Project Manager

Andrei Kuvshinikov - Quality Assurance Engineer

Alessandro Diaz - Project Librarian

Habiba El Yousfi - Design Engineer 1

Griffin Roe - Requirements Engineer

Lucas Ulibarri - Design Engineer 2





# **Use Cases**

Aubrey Bedford: 

* [Clerk Check In](https://github.com/Lukovsky1/Golden_Opertunity/wiki/F:-Aubrey's-Use-Cases#clerk-check-in)

* [Browsing for a Room](https://github.com/Lukovsky1/Golden_Opertunity/wiki/F:-Aubrey's-Use-Cases#browsing-for-a-room)

* [Clerk Creates Reservation](https://github.com/Lukovsky1/Golden_Opertunity/wiki/F:-Aubrey's-Use-Cases#clerk-creates-reservation)

Andrei Kuvshinikov: 

* [Guest Cancellation After Two Day Deadline](https://github.com/Lukovsky1/Golden_Opertunity/wiki/I:-Andrei's-Use-Cases#guest-cancellation-after-two-day-deadline)

* [Clerk Generate Billing](https://github.com/Lukovsky1/Golden_Opertunity/wiki/I:-Andrei's-Use-Cases#clerk-generate-billing)

* [Clerk Cancels Reservation](https://github.com/Lukovsky1/Golden_Opertunity/wiki/I:-Andrei's-Use-Cases#clerk-cancels-reservation)

Alessandro Diaz: 

* [Guest Browses for Items in the Shop](https://github.com/Lukovsky1/Golden_Opertunity/wiki/E:-Sandro's-Use-Cases#guest-browses-for-items-in-the-shop)

* [Guest Add Items to Cart](https://github.com/Lukovsky1/Golden_Opertunity/wiki/E:-Sandro's-Use-Cases#guest-add-items-to-cart)

* [Valid Store Purchase](https://github.com/Lukovsky1/Golden_Opertunity/wiki/E:-Sandro's-Use-Cases#valid-store-purchase)

Habiba El Yousfi: 

* [Clerk Check Out/Make room available](https://github.com/Lukovsky1/Golden_Opertunity/wiki/J:-Habiba's-Use-Cases#clerk-check-outmake-room-available)

* [Admin User creating a Clerk Account](https://github.com/Lukovsky1/Golden_Opertunity/wiki/J:-Habiba's-Use-Cases#admin-user-creating-a-clerk-account)

* [Clerk Modifying their Information](https://github.com/Lukovsky1/Golden_Opertunity/wiki/J:-Habiba's-Use-Cases#clerk-modifying-their-information)

Griffin Roe: 

* [Book Deluxe Room](https://github.com/Lukovsky1/Golden_Opertunity/wiki/G:-Griffin's-Use-Cases#book-deluxe-room)

* [Clerk Modify Information of Room](https://github.com/Lukovsky1/Golden_Opertunity/wiki/G:-Griffin's-Use-Cases#clerk-modify-information-of-room)

* [Clerk Adds New Room](https://github.com/Lukovsky1/Golden_Opertunity/wiki/G:-Griffin's-Use-Cases#clerk-adds-new-room)

Lucas Ulibarri: 

* [Admin Changing User Password](https://github.com/Lukovsky1/Golden_Opertunity/wiki/H:-Lucas'-Use-Cases#admin-changing-user-password)

* [Guest Modify Reservation Use Case Before Check-In](https://github.com/Lukovsky1/Golden_Opertunity/wiki/H:-Lucas'-Use-Cases#guest-modify-reservation-use-case-before-check-in)

* [User Logging In](https://github.com/Lukovsky1/Golden_Opertunity/wiki/H:-Lucas'-Use-Cases#user-logging-in)





# **Change Log**
## Iteration 1 -> Iteration 2
### Diagrams
* Added more detail to the Design Class Diagram and added more classes created during the implementation phase

* Edited and removed some classes (i.e. Bed) in favor of easier future implementation

* Added more abstractions to the DCD

* Edited the Domain model for improved organization

### Implementation
* Creation of Wiki on GitHub alongside replicating some primary documentation and important information onto the site

* Added Log In Page, Hotel Booking Page, Hotel Home Page, and the Room Details Page. 

* Added SearchController functionality for reserving a room

* Added Room functionality to check its own availability

* Edited User to be an abstract class rather than an interface

* Implemented Criteria class for the SearchRoom use case

* Added new pictures for the different room types and the lobby

* Created a preliminary logo picture

* Added functionality for user logging in and tracking different user sessions

* Added capability to track different date ranges

* Preliminary implementation of a loader object which will be further abstracted to allow for loading of different data types.

* Created preliminary implementation for creating and deleting reservation objects. Will edit to allow reading and writing from database in future sprints
