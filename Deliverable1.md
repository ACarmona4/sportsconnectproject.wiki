**Deliverable 1: Project definition and Software Requirements Specification**

# 1. Introduction

## 1.1 Purpose

As part of EAFIT University, it is well known that the current reservation process at the university involves very mechanical procedures, which tend to be lengthy and prone to errors. Additionally, it is limited by very specific service hours and outdated, inefficient methods that hinder university members from using these spaces. This project aims to improve the current sports venue reservation process at the university, facilitating and optimizing the entire reservation process, saving users time and avoiding possible mistakes while making any type of reservation.

## 1.2 Scope

This project aims to develop a web application called SportsConnect, a solution that will allow its users to reserve their preferred sports venues at EAFIT University. The system will also enable users to know the occupancy, status, and other relevant data about these spaces. The main objective of this project is to make life easier for those who use these services by allowing them to make reservations from the comfort of their devices, giving them the opportunity to stay updated on these spaces, and avoiding the current slow and tedious processes for booking any sports venue at the university. Overall, the goal is to encourage more members of the EAFIT community to use these spaces, as some currently avoid them due to the lengthy reservation process, thereby fostering a more active community that takes advantage of the opportunities provided by the university.


## 1.3 Product Overview

### 1.3.1 Product Perspective

SportsConnect is an independent system specifically designed to manage the reservation of sports facilities at the university. The system must allow for efficient reservation of sports facilities, manage charges for visitors, and ensure flexible schedules to reservate the facilities.

The software will need take into account:
* System Interfaces:
* * Protocol: HTTPS to secure communication between the application and external services.
* * Data Format: JSON for data exchange with APIs.
* User Interfaces:
* * Students: Access through the university portal with university credentials authentication.
* * Visitors: Access through registration in the application and online payment system for reservations.
* * Screens: Home page, reservation calendar, reservation form, payment screen.
* Hardware Interfaces:
* *  Servers: University infrastructure or cloud services to run the application and store data.
* *  Devices: Compatible with computers, tablets, and smartphones.
* Software Interfaces:
* * Libraries: Web development frameworks like DJango for the frontend and Python for the backend.
* * APIs: Integration with payment systems like PayPal.
* Communications Interfaces:
* * Methods: HTTPS for secure communication, WebSocket for real-time notifications.
* Memory:
* * RAM and Storage: Depends on the volume of users and transactions, estimated at 2 GB of RAM and 20 GB of storage to start.
* Operations:
* * Processes: Real-time reservation management, payment processing, sending confirmation notifications via email.
* * Scheduled Tasks: Daily verification of space availability, generation of usage reports.
* Site Adaptation Requirements:
* * Configuration: Customization of the reservation system according to university policies, integration with EAFIT's authentication system, and preferred payment systems.

[Block Diagram](https://app.eraser.io/workspace/x7ZUkEoKjh4DEnwOcuL1?origin=share)

### 1.3.2 Product Functions
1. User Registration and Authentication:
* Students:
* * Register using university credentials.
* Visitors:
* * Register by providing personal details.
* * Authenticate using email and password.
2. Reservation Management:
* View Availability:
* * Display available sports facilities and time slots.
* * Create Reservation:
* * Allow users to select a facility, date, and time for reservation.
* * Handle conflicts and notify users of any availability issues.
* Cancel Reservation:
* * Enable users to cancel their reservations and free up the time slot for others.
* * Modify Reservation:
* * Allow users to change the details of their existing reservations.
3.  Payment Processing (for Visitors):
* Payment Gateway Integration:
* *  Integrate with online payment systems (e.g., PayPal, Stripe) to process payments securely.
* Receipt Generation:
* * Generate and email payment receipts to users after successful transactions.
4.  Notification System:
* Confirmation Emails:
* * Send email confirmations for reservations, modifications, and cancellations.
* Reminders:
* * Send reminders via email or SMS before the reservation time.
* Alerts:
* * Notify users of any changes in reservation status or facility availability.
5. User Profile Management:
* View and Edit Profile:
* * Allow users to view and update their personal information.
* View Reservation History:
* * Provide users with a history of their past reservations and payments.
* Change Password:
* * Allow users to change their password for security purposes.
6.  Admin Functions:
* Facility Management:
* * Add, edit, or remove sports facilities and their availability.
* User Management:
* * View and manage user accounts.
* Reservation Oversight:
* * View and manage all reservationsand assist users as needed.
* Reporting:
* * Generate reports on facility usage, user activity, and financial transactions.

### 1.3.3 User Characteristics

The intended users of the sports facilities reservation system encompass a diverse group, including university staff, members (teachers, graduates, and undergraduates), and non-members who interact with the system primarily during payment. University staff of the sport department typically possess a higher level of technical expertise and familiarity with administrative systems, facilitating efficient use of advanced features for facility management. Members, ranging from teachers to students, exhibit varying degrees of technical proficiency and educational levels, necessitating a user-friendly interface with intuitive navigation to accommodate both tech-proficient. individuals and those less familiar with digital systems. Non-members, interacting the same way as members but mainly different cause of the the payment process, requiring a straightforward and accessible interface to complete transactions with minimal complexity. The system must also consider users regardless of their physical or cognitive abilities.

### 1.3.4 Limitations

The reservation system for sports facilities may face several limitations across different domains.
Hardware limitations could affect performance, particularly in environments with limited server capacity or signal timing requirements that impact real-time updates. The system's interfaces to other applications, such as payment gateways or external calendars, could be constrained by compatibility and integration challenges. Parallel operation might be limited by the system’s ability to handle multiple concurrent requests without degrading performance. Quality requirements, including reliability, could be challenged by network instability or software bugs. Finally, physical and mental considerations must ensure the system is accessible to all users, including those with disabilities, without causing undue strain or complexity.


# 2. References
**Input formats**: 
As one of the principal input formats we have the log-in system including the user and the password, a text box where you could search for space, the date and time where the user is expecting to use the space and some buttons to confirm the reservation or to cancel it.

**Output formats**: 
A log-in confirmation, showing facility availability, giving a booking confirmation, displaying date and time availability, notifications about the reservation and other relevant data.

**Descriptions of cost analysis studies**: 
As long as the application starts with its basic functionality, it is expected to decrease long-term costs for the University of EAFIT, as they will not need a worker to spend all day making booking reservations. Additionally, it is expected to generate extra income for the university since it will allow external people to access the facility for a fee, making the booking system more profitable in the long term. Justifying the project costs.

**Results of user surveys**: 
User surveys indicated that 80% of the people think that the reservation system should improve, the 60% affirms that have had an issue with the reservation system and 26.7% said it was related to poor information about the facilities and its availability, other 26.7% said that it was related to lack of schedules, 33.3% said the facility was on use when they came, last didn’t give further information about their problems. 

![Surveys1](https://github.com/user-attachments/assets/3f37b39b-1083-45b8-b509-311f1a0e47cb)

![Surveys2](https://github.com/user-attachments/assets/c361eecd-ed3a-4af1-9a4d-d56f1ef2c53f)

![Surveys3](https://github.com/user-attachments/assets/67fab23f-d824-44b3-9e8b-46e55ad12f18)

**Supporting or background information that can help the readers of the SRS**:  
The system will be developed based on web responsive application so people can access in either their phones or desktop devices, it will use a relational database to give it more scalability and enable it to handle big blocks of data, also it integration with their institutional email will let us give the user remainders and notifications.

**A description of the problems to be solved by the software**: 
The actual way of making reservations in the University is outdated since it requires a human to do it all manually, making it unflexible with the schedules, you may not know if the facility you are looking for is available before going to the university and asking for it, this makes the reservation system error prone, due its human dependency.

**Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. The SRS should explicitly state whether or not these information items are to be considered part of the requirements**: 
The code needs to be packaged and distributed securely, its communication to the client should be encrypted, and the user credentials must always be checked out. The code must comply with software export regulations, including data export laws. The initial loading system needs to load all the initial data about the facilities including it schedule data and all the operations required to give that data, that includes the log-in system, and the data base.





# 3. Specific Requirements

## 3.1 External Interfaces

**1. User Booking Interface**

• a) Name of item: User Booking Interface

• b) Description of purpose: Allows users to view available facilities, start booking requests, and manage their reservations.

• c) Source of input or destination of output: Input from registered users via a web application; output includes booking confirmation and updates sent via email.

• d) Valid range, accuracy, and/or tolerance: Inputs must include valid user credentials and booking details (e.g., date, time, facility).

• e) Units of measure: N/A

• f) Timing: Real-time interaction during user session.

• g) Relationships to other inputs/outputs: Relies on availability data from the Facility Management System and user authentication data.

• h) Screen formats/organization: User-friendly interface with calendar view for availability and forms for booking details.

• i) Window formats/organization: Responsive design for desktop and mobile devices.

• j) Data formats: JSON for data exchange between the client and server, ensuring that user credentials, booking details (date, time, facility), and confirmation updates are structured and transmitted efficiently.

• k) Command formats: HTTP/HTTPS requests for performing actions like viewing availability, initiating bookings, and managing reservations. These requests will follow RESTful conventions.

• l) End messages: Success or error messages displayed in-app and sent via email.


**2. Admin Management Interface**

• a) Name of item: Admin Management Interface

• b) Description of purpose: Enables administrators to manage facility availability, user access, and system configurations.

• c) Source of input or destination of output: Input from system administrators; output includes confirmation of updates and system logs.

• d) Valid range, accuracy, and/or tolerance: Requires valid admin credentials and precise data entry for facility settings.

• e) Units of measure: N/A

• f) Timing: Changes take effect immediately or as scheduled by admin.

• g) Relationships to other inputs/outputs: Interfaces with the Booking System for real-time availability updates.

• h) Screen formats/organization: Dashboard layout with sections for facility management, user access, and system settings.

• i) Window formats/organization: Designed for desktop use with navigation panels and detailed views.

• j) Data formats: JSON for data exchange between the client and server, enabling the management of facility details, user access, and system configurations.

• k) Command formats: HTTP/HTTPS requests for performing actions like updating facility information, restricting access, and configuring system settings, following RESTful conventions.

• l) End messages: Confirmation or error messages logged and displayed to admin.

**3. Payment Gateway Interface**

• a) Name of item: Payment Gateway Interface

• b) Description of purpose: Processes payments for reservations made by non-members of the EAFIT community.

• c) Source of input or destination of output: Inputs from users completing payment transactions; output includes payment confirmation.

• d) Valid range, accuracy, and/or tolerance: Transactions must include valid payment information and confirmation of successful payment.

• e) Units of measure: Currency (COP).

• f) Timing: Instantaneous processing upon payment submission.

• g) Relationships to other inputs/outputs: Connects to user booking system and financial records.

• h) Screen formats/organization: Secure payment form integrated within the booking process.

• i) Window formats/organization: Mobile and desktop compatible with secure input fields.

• j) Data formats: JSON for data exchange between the client and the payment server, ensuring secure transmission of payment details and transaction confirmation.

• k) Command formats: HTTP/HTTPS requests for performing payment transactions, following RESTful conventions and ensuring secure data handling.

• l) End messages: Payment success or failure notifications sent to user.

## 3.2 Functions

**FR01 - Facility Creation**

• The system shall provide admins with the ability to create the facilities for booking

**FR02 - Availability Check**

• If a user initiates a booking request, then the system shall check the current availability of the facilities.

**FR03 - Reservation Confirmation**

• When the availability of a space is confirmed, the system shall provide the user with the ability to make a reservation for the facility selected.

**FR04 - Cancellation Request**

• If a user has an active reservation and requests to cancel it, the system shall provide the user with the ability to cancel the reservation.

**FR05 - Access Restriction**

• The system shall provide admins with the ability to restrict access to a facility if they need to.

**FR06 - Facility Information Update**

• The system shall provide admins with the ability to update the facilities information as needed.

**FR07 - Facility Information Deletion**

• If a user has an active reservation and requests to update it, the system must check the availability of the facility and then provide the user with the ability to do so.

**FR08 - Modify a reservation**

• If a user has an active reservation and requests to update it, the system must check the availability of the facility and notify the user if it is possible to do so.

**FR09 - Date Limit Definition**

• The system shall define date limits to make reservations, up to 7 days in advance.

**FR10 - User Sign-Up**

• If it is a user's first time using the web, the system shall provide the user with the ability to sign up.

**FR11 - Login Functionality**

• Before accessing the system, the system shall provide users and admins with the ability to log in.

**FR12 - User Status Verification**

• If a user completes the sign-up, then the system shall verify the user's status, determining whether they are part of the EAFIT community or not. 

**FR13 - Reservation Limit**

• The system should be able to limit the number of reservations made by a user per week.

**FR14 - Profile Management**

• The system shall provide users with the ability to update their personal information, such as contact details and preferences, within their profile settings.

**FR15 - Reservation History**

• The system shall provide users with the ability to access their reservation history, allowing them to view past and upcoming bookings.

**FR16 - Payment for Non-Members**

• After a user log in, the system shall provide non-members of the EAFIT community with the ability to pay for each reservation they make. 

**FR17 - Data Review**

• The system could provide the admins with the ability to access a weekly review of relevant information.

**FR18 - Email Reminders**

• The system could create a reminder for each reservation and send it via email to users regarding their upcoming reservations.

**FR19 - Waitlist Management**

• The system could provide users with the ability to join a waitlist for facilities that are fully booked.

**FR20 - Payment Receipt Generation**

• If a non-member of  EAFIT completes a payment, the system shall be able to generate a payment receipt towards them and send it via email. 

## 3.3 Usability Requirements

**UR01 - Feedback Submission**

• After a user completes a reservation, the system could provide users with the ability to submit feedback regarding their experience with the facilities and the reservation process.

**UR02 - Facility Availability Notifications**

• The system could notify users about the availability of facilities of interest via email.

**UR03 - Filtering Options**

• The system could provide the users with the ability to filter the facilities by time and sport to easily find available options that meet their needs.

**UR04 - Notification Preferences**

• The system could provide users with the ability to customize their notification preferences for receiving updates about reservations, cancellations, and facilities availability.

**UR05 - User-Friendly Interface Design**

• The system shall have a user-friendly interface with intuitive navigation and clear instructions, ensuring that users can easily complete tasks such as making reservations, managing bookings, and updating their profiles without requiring extensive training or assistance.


## 3.4 Performance Requirements

**PR01 - Response Time**

• The system shall provide a response time of no more than 5 seconds for any user action, such as logging in, making a reservation, or checking facility availability, under normal load conditions.

**PR02 - Concurrent Users**

• The system shall support up to 100 concurrent users without a significant degradation in performance, ensuring that multiple users can access and use the system simultaneously.

**PR03 - Data Retrieval Speed**

• The system shall retrieve user reservation history and facility availability data within 3 seconds to ensure quick access to important information.

**PR04 - Transaction Processing**

• The system shall process payment transactions within 5 seconds to ensure a smooth and efficient payment experience for non-members of the EAFIT community.

**PR05 - System Uptime**

• The system shall maintain an uptime of at least 99% during operational hours, ensuring availability for users to make and manage reservations consistently.

## 3.5 Logical Database Requirements

**DBR01 - User Information Storage**

• The database shall store user information, such as names, emails, roles (student, admin, non-member), and login credentials.
 
**DBR02 - Facility Data Management**

• The database shall store data about sports facilities, including name, location, type, capacity, and available times. 

**DBR03 - Booking Records**

• The database shall record booking information, such as user, facility, date, and time. 

**DBR04 - Payment Transactions**

• The database shall store payment records, including user, amount, payment method, and transaction date.

**DBR05 - Database Access Frequency**

• The database must handle frequent access for user authentication, booking verification, and facility availability checks to ensure efficient operation during peak times.

**DBR06 - Database Access Capabilities**

• The system must allow both users and administrators to access the database for retrieving and managing data, ensuring that users can view and update their reservations, while administrators can manage facilities and user information.

## 3.6 Design Constraints

**CR01 - No Integration with University Authentication System**

• The system shall not integrate with the existing university authentication system, requiring the development of a standalone user authentication and verification process to manage logins and verify user status independently from the university's infrastructure.

**CR02 - Platform Compatibility**

• The system shall be designed to operate on both desktop and mobile web browsers, ensuring that all features are accessible and functional across multiple devices and platforms without requiring additional software installations.

**CR03 - Django Data Storage Structure**

• The system shall use the data storage structure provided by Django, ensuring that its built-in capabilities are taken advantage of to handle databases efficiently.

# 4. Video

Watch the video to get to know the team and all about SportsConnect, from de main need, to the proposed solution to our problem and even our top 12 functional requirements.

[Click here to watch the video](https://youtu.be/qohppk-4hBM)

