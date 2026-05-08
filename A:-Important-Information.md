# **Important Links**
Github Repository: [GitHub - Lukovsky1/Golden_Opertunity: Group Project ](https://github.com/Lukovsky1/Golden_Opertunity)

Trello Board and Management: [The Golden Opportunity ](https://trello.com/invite/b/697116d657e6adc6a3a60c47/ATTI676e285f0ba9b8abcc760dc31cbccf163922F35C/the-golden-opportunity)

Wireframe Access:  [New board 1 in Golden Opportunity Hotel ](https://balsamiq.cloud/swebpi5/p6q0riz/rA310)

# **Project Vision**
We desire to create a website reminiscent of those like the Mariott-Bonvoy and that could be perceived as one that anyone would see in the search for a hotel. Our primary goal with this project is have seamless cohesion between the user interface and the backend systems allowing for a clean, quick, and efficient experience for all parties using and requiring our website. We plan to implement many of the basic systems of a hotel website (e.g the ability to make a reservation) while also looking at adding more adjunct functionality with the inclusion of shop system populated with multiple items that guests can purchase during their stay. By the end of this project, we hope to have created not only a visually pleasing website, but further, a efficient and easy to use environment which will allow all users to achieve their individual goals with little overhead or struggle.

# **Project Overview**
The Stay & Shop Reservation System is a digital platform designed to automate and streamline operations for a hybrid hotel–retail establishment. The system supports three primary user groups: hotel guests, hotel clerks, and administrators; each with distinct capabilities. From an external perspective, the system enables room reservations, guest account management, shopping and billing, room management, and administrative control of user accounts. It integrates hotel and retail operations into a single cohesive experience, ensuring that guests can seamlessly book rooms, shop on-site, and receive combined billing; while staff can efficiently manage reservations, room data, and guest check‑ins/outs.

The Stay & Shop Reservation System functions as a standalone application that operates within a larger business environment consisting of hotel operations, retail operations, and administrative oversight. Although the system is self-contained, it interacts with several external components that define its operational context:

User Interface Layer  
* The system provides graphical user interfaces (GUIs) for guests, clerks, and administrators. Each interface exposes only the features relevant to that user type, such as reservation tools for guests or room‑management tools for clerks.

Database Layer  
A centralized database stores all persistent information, including:
* Room inventory and room attributes
* Guest accounts and profiles
* Reservations
* Shopping cart contents
* Clerk and admin user accounts

Hotel Operations Environment  
* The system interacts conceptually with real-world hotel processes such as check‑in, check‑out, room assignment, and billing. These processes are represented digitally but correspond to physical hotel operations.

Retail Store Environment  
* The system supports browsing, selecting, and purchasing products from the on‑site store. It integrates these purchases into the guest’s overall billing.

External Interactions
Guests interact with the system to:
* Create accounts and log in
* Search for available rooms
* Make, modify, or cancel reservations
* Shop for products and manage a shopping cart
* Pay for both hotel stays and store purchases in a combined bill

Hotel Clerks interact with the system to:
* Manage room data
* Process check‑ins and check‑outs
* Modify or create reservations on behalf of guests
* Generate billing summaries

Administrators interact with the system to:
* Create clerk accounts
* Reset user passwords

**Assumptions and Dependencies**

Technical Assumptions
* The system relies on a relational database (MySQL) to store all persistent data.
* All users (guests, clerks, admins) access the system through a GUI application or web interface that communicates with backend services.
* The system assumes a stable network connection for all operations involving authentication, reservation updates, and billing.
* User authentication is handled through a username/password mechanism; no biometric or multi-factor authentication is assumed.
* The system assumes that credit card processing is handled by an external or simulated payment module rather than implementing real payment gateways.

Business and Operational Assumptions
* The hotel has exactly three floors, each with predefined themes and room types.
* Room quality levels (executive, business, comfort, economy) have fixed maximum daily rates stored in the system.
* Guests must have an active reservation and be checked in to make store purchases that are added to their combined bill.
* Cancellation penalties follow: No charge if canceled within 2 days of reservation creation and 80% of one night’s rate if canceled after 2 days
* Corporate guests are billed through their corporation, not individually.
* A guest cannot check in without a valid reservation.
* A guest cannot shop after checking out unless a new reservation is active.

Simplifications
The system does not account for:
* Overbooking scenarios
* Partial-day reservations
* Complex corporate billing workflows
* Real-world payment gateway integration

The system assumes that all data entered by clerks and admins is valid unless explicitly validated.

# **Iteration 2 Deliverables**

See main Code page to access the current release version's source code.

Iteration 2 PDF File: [TGO_Iteration_2_Deliverable11.pdf](https://github.com/user-attachments/files/26451045/TGO_Iteration_2_Deliverable11.pdf)

Iteration 2 Demo: https://drive.google.com/drive/folders/1eupROeOKOXOCaSOVmaM27FA2wjD9bXAP

Extra Credit AI Conversation: [AI Conversation PDF Link](https://drive.google.com/file/d/1vPXcYZmr5vsoxOCKwp3uptyyJWcEloSD/view?usp=drive_link)