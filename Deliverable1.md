**Deliverable 1: Project definition and Software Requirements Specification**

# 1. Introduction

## 1.1 Purpose

As part of EAFIT University, it is well known that the current reservation process at the university involves very mechanical procedures, which tend to be lengthy and prone to errors. Additionally, it is limited by very specific service hours and outdated, inefficient methods that hinder university members from using these spaces. This project aims to improve the current sports venue reservation process at the university, facilitating and optimizing the entire reservation process, saving users time and avoiding possible mistakes while making any type of reservation.

## 1.2 Scope

This project aims to develop a web application called SportsConnect, a solution that will allow its users to reserve their preferred sports venues at EAFIT University. The system will also enable users to know the occupancy, status, and other relevant data about these spaces. The main objective of this project is to make life easier for those who use these services by allowing them to make reservations from the comfort of their devices, giving them the opportunity to stay updated on these spaces, and avoiding the current slow and tedious processes for booking any sports venue at the university. Overall, the goal is to encourage more members of the EAFIT community to use these spaces, as some currently avoid them due to the lengthy reservation process, thereby fostering a more active community that takes advantage of the opportunities provided by the university.


## 1.3 Product Overview

### 1.3.1 Product Perspective

### 1.3.2 Product Functions

### 1.3.3 User Characteristics

### 1.3.4 Limitations

## 1.4 Definitions


# 2. References

# 3. Specific Requirements

## 3.1 External Interfaces

**1. User Booking Interface**

	•	a) Name of item: User Booking Interface

	•	b) Description of purpose: Allows users to view available facilities, initiate booking requests, and manage their reservations.

	•	c) Source of input or destination of output: Input from registered users via a web application; output includes booking confirmation and updates sent via email.

	•	d) Valid range, accuracy, and/or tolerance: Inputs must include valid user credentials and booking details (e.g., date, time, facility).

	•	e) Units of measure: N/A

	•	f) Timing: Real-time interaction during user session.

	•	g) Relationships to other inputs/outputs: Relies on availability data from the Facility Management System and user authentication data.

	•	h) Screen formats/organization: User-friendly interface with calendar view for availability and forms for booking details.

	•	i) Window formats/organization: Responsive design for desktop and mobile devices.

	•	j) Data formats: 

	•	k) Command formats: 

	•	l) End messages: Success or error messages displayed in-app and sent via email.


**2. Admin Management Interface**

	•	a) Name of item: Admin Management Interface

	•	b) Description of purpose: Enables administrators to manage facility availability, user access, and system configurations.

	•	c) Source of input or destination of output: Input from system administrators; output includes confirmation of updates and system logs.

	•	d) Valid range, accuracy, and/or tolerance: Requires valid admin credentials and precise data entry for facility settings.

	•	e) Units of measure: N/A

	•	f) Timing: Changes take effect immediately or as scheduled by admin.

	•	g) Relationships to other inputs/outputs: Interfaces with the Booking System for real-time availability updates.

	•	h) Screen formats/organization: Dashboard layout with sections for facility management, user access, and system settings.

	•	i) Window formats/organization: Designed for desktop use with navigation panels and detailed views.

	•	j) Data formats: 

	•	k) Command formats: 

	•	l) End messages: Confirmation or error messages logged and displayed to admin.

**3. Payment Gateway Interface**

	•	a) Name of item: Payment Gateway Interface

	•	b) Description of purpose: Processes payments for reservations made by non-members of the EAFIT community.

	•	c) Source of input or destination of output: Inputs from users completing payment transactions; output includes payment confirmation.

	•	d) Valid range, accuracy, and/or tolerance: Transactions must include valid payment information and confirmation of successful payment.

	•	e) Units of measure: Currency (COP).

	•	f) Timing: Instantaneous processing upon payment submission.

	•	g) Relationships to other inputs/outputs: Connects to user booking system and financial records.

	•	h) Screen formats/organization: Secure payment form integrated within the booking process.

	•	i) Window formats/organization: Mobile and desktop compatible with secure input fields.

	•	j) Data formats: 

	•	k) Command formats: 

	•	l) End messages: Payment success or failure notifications sent to user.

## 3.2 Functions

## 3.3 Usability Requirements

UR01 - Email Reminders

	•	The system shall create a reminder for and send it via email to users regarding their upcoming reservations.

UR02 - Facility Availability Notifications

	•	The system could notify users of the availability of facilities of interest via email.

UR03 - Filtering Options

	•	The system must provide the users with the ability to filter the facilities by time and sport to easily find available options that meet their needs.

UR04 - Notification Preferences

	•	The system shall allow users to customize their notification preferences for receiving updates about reservations, cancellations, and facility availability.

UR05 - User-Friendly Interface Design

	•	The system shall have a user-friendly interface with intuitive navigation and clear instructions, ensuring that users can easily complete tasks such as making reservations, managing bookings, and updating their profiles without requiring extensive training or assistance.


## 3.4 Performance Requirements

## 3.5 Logical Database Requirements

## 3.6 Design Constraints

# 4. Video


