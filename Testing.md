# SOFTWARE REQUIREMENTS

# SPECIFICATION

# for

# TruckSheba

## Version 1.

## Prepared by :

## 1. Sadat Islam Rahin (2254901010)

## 2. Shafee Ahmed (2254901004)

## 3. Usama Ifaj Nafiue (2254901056)

## 4. Ibnul Labib Akash (2254901062)

## 5. Shadman Shakib Shaan (2254901132)

## Submitted to : Dr. Md Musfique Anwar

## Professor

## Md. Sazzadul Islam Prottasha

## Lecturer

## September 16, 2025


## Contents



- 1 Introduction
   - 1.1 Purpose
   - 1.2 Document Conventions
   - 1.3 Intended Audience and Reading Suggestions
   - 1.4 Product Scope
   - 1.5 References
- 2 Overall Description
   - 2.1 Product Perspective
   - 2.2 Product Functions
   - 2.3 User Classes and Characteristics
   - 2.4 Operating Environment
   - 2.5 Design and Implementation Constraints
   - 2.6 User Documentation
   - 2.7 Assumptions and Dependencies
- 3 External Interface Requirements
   - 3.1 User Interfaces
   - 3.2 Hardware Interfaces
   - 3.3 Software Interfaces
   - 3.4 Communications Interfaces
- 4 System Features
   - 4.1 Registration and Authentication
      - 4.1.1 Description and Priority
      - 4.1.2 Stimulus/Response Sequences
      - 4.1.3 Functional Requirements
   - 4.2 Manage Profiles
      - 4.2.1 Description and Priority
      - 4.2.2 Stimulus/Response Sequences
      - 4.2.3 Functional Requirements
   - 4.3 Real-Time Tracking
      - 4.3.1 Description and Priority
      - 4.3.2 Stimulus/Response Sequences
      - 4.3.3 Functional Requirements
   - 4.4 File Disputes
      - 4.4.1 Description and Priority
   - 4.4.2 Stimulus/Response Sequences
   - 4.4.3 Functional Requirements
- 4.5 Payment System
   - 4.5.1 Description and Priority
   - 4.5.2 Stimulus/Response Sequences
   - 4.5.3 Functional Requirements
- 4.6 In-App Chat & Calling
   - 4.6.1 Description and Priority
   - 4.6.2 Stimulus/Response Sequences
   - 4.6.3 Functional Requirements
- 4.7 Ratings & Reviews
   - 4.7.1 Description and Priority
   - 4.7.2 Stimulus/Response Sequences
   - 4.7.3 Functional Requirements
- 4.8 Route Optimization
   - 4.8.1 Description and Priority
   - 4.8.2 Stimulus/Response Sequences
   - 4.8.3 Functional Requirements
- 4.9 Insurance & Safety
   - 4.9.1 Description and Priority
   - 4.9.2 Stimulus/Response Sequences
   - 4.9.3 Functional Requirements
- 4.10 Document Upload & Compliance
   - 4.10.1 Description and Priority
   - 4.10.2 Stimulus/Response Sequences
   - 4.10.3 Functional Requirements
- 4.11 Vehicle Categories
   - 4.11.1 Description and Priority
   - 4.11.2 Stimulus/Response Sequences
   - 4.11.3 Functional Requirements
- 4.12 Booking and Scheduling
   - 4.12.1 Description and Priority
   - 4.12.2 Stimulus/Response Sequences
   - 4.12.3 Functional Requirements
- 4.13 Fare Estimation
   - 4.13.1 Description and Priority
   - 4.13.2 Stimulus/Response Sequences
   - 4.13.3 Functional Requirements
- 4.14 Admin Dashboard
   - 4.14.1 Description and Priority
   - 4.14.2 Stimulus/Response Sequences
   - 4.14.3 Functional Requirements
- 4.15 Capacity and Load
   - 4.15.1 Description and Priority
      - 4.15.2 Stimulus/Response Sequences
      - 4.15.3 Functional Requirements
- 5 Other Nonfunctional Requirements
   - 5.1 Performance Requirements
   - 5.2 Safety Requirements
   - 5.3 Security Requirements
   - 5.4 Software Quality Attributes
   - 5.5 Business Rules
- 6 Other Requirements
   - 6.1 Database Requirements
   - 6.2 Internationalization Requirements
   - 6.3 Legal Requirements
   - 6.4 Reuse Objectives
   - 6.5 Other Pertinent Requirements
- Appendix A: Glossary
- Appendix B: Analysis Models
- Appendix C: To Be Determined List


## 1 Introduction

### 1.1 Purpose

The purpose of this document is to define the requirements and overall scope of the
TruckSheba system. TruckSheba is a web-based application, inspired by the ride-sharing
model, that connects truck drivers with individuals or companies who need to transport
goods from one location to another. This document aims to clearly specify the func-
tional and non-functional requirements of the system so that developers, testers, and
stakeholders have a mutual understanding of the system’s objectives and functionalities.
The purpose is also to serve as a reference for future maintenance and enhancements of
the application.

### 1.2 Document Conventions

This Software Requirements Specification follows standard IEEE SRS formatting. Head-
ings and subheadings are numbered for easy reference, and important terms such as
actors or system names are written in italics. Bold text is used for emphasis when
describing requirements or definitions.
Each requirement, when listed in later sections, is given a unique identifier (e.g.,
REQ-1, REQ-2) so that it can be easily tracked. Priorities are stated individually
for requirements rather than being assumed from higher-level categories. The overall
writing style uses short sections and clear language to make the document easy to read
and understand.

### 1.3 Intended Audience and Reading Suggestions

This Software Requirements Specification (SRS) is intended for multiple types of readers,
each with specific objectives:

- Developers: To understand the detailed functional and non-functional require-
    ments of TruckSheba in order to design and implement the system using JavaScript
    and Next.js.
- Project Managers: To track project progress, allocate resources, and ensure
    that the final product aligns with the specified requirements.
- Testers: To design appropriate test cases and verify that the system meets both
    functional and non-functional requirements.


- Users (Customers and Drivers): To gain a clear understanding of the services
    offered by the system and the expected features.

```
For effective reading, it is recommended to follow this sequence:
```
1. Overview (Sections 1 and 2): For all readers to gain general understanding of
    the system.
2. Detailed Requirements (Section 3): Primarily for developers and testers.
3. Interface Requirements (Section 4): For developers, testers, and documenta-
    tion writers.

### 1.4 Product Scope

TruckSheba is a web-based platform that connects customers and businesses with truck
drivers for transporting goods. The purpose of the system is to make booking trucks
easier, reduce unnecessary costs and delays, and create a more reliable and transparent
process.
The main aim of TruckSheba is to provide customers with a simple way to request
transport services, while giving drivers the ability to quickly respond to these requests
and manage their trips. It also ensures that users get clear information about fares and
trip details, helping both sides make better decisions.
The system brings several benefits. Customers save time as they no longer need to
manually search for drivers or negotiate prices, and businesses gain more efficiency in
their operations. Trust is also strengthened through the use of ratings, reviews, and
secure accounts.
In the long run, the goal of TruckSheba is to modernize goods transportation by
introducing a digital solution that can grow over time and expand into larger logistics
networks, supporting strategies focused on better customer satisfaction and smoother
transport operations.

### 1.5 References

The following documents, standards, and online resources were referenced in preparing
this Software Requirements Specification (SRS):

- IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Spec-
    ifications, IEEE Computer Society, 1998. Available at: https://ieeexplore.
    ieee.org/document/
- Next.js Documentation, V13.4, Vercel, 2023. Available at: https://nextjs.org/
    docs


- Mozilla Developer Network (MDN), JavaScript Documentation, Mozilla Founda-
    tion, 2023. Available at: https://developer.mozilla.org/en-US/docs/Web/
    JavaScript
- Uber Freight, Conceptual Reference for On-Demand Logistics Platforms, Uber
    Technologies Inc., 2023. Available at: https://www.uberfreight.com
- Project Vision and Scope Document for TruckSheba, Internal Draft Version 1.0,
    Software Testing and Maintenance Lab, 2025.


## 2 Overall Description

### 2.1 Product Perspective

TruckSheba is a new, self-contained software product designed as a web-based logistics
platform. It is not a follow-on member of an existing product family, nor is it a replace-
ment for previous systems. Instead, it introduces a digital solution to the traditional,
manual process of locating and hiring trucks for goods transportation. The system is
designed to operate as a standalone application but may be extended in the future to
integrate with third-party logistics providers and payment gateways. Interfaces between
customers and drivers will be handled through secure web-based forms, real-time request
matching, and notifications.

### 2.2 Product Functions

TruckSheba provides the following core functions to its users:

- Customer Functions
    - Register and log in securely to the system.
    - Search for available trucks based on pickup and destination locations.
    - Book a truck by providing trip details such as date, time, and cargo informa-
       tion.
    - View estimated fare and confirm the booking.
    - Track the trip status in real time.
    - Provide ratings and feedback after the trip.
- Driver Functions
    - Register and log in securely to the system.
    - View and manage incoming transportation requests.
    - Accept or reject bookings in real time.
    - Access trip details such as pickup location, destination, and cargo description.
    - Update trip status (e.g., on the way, in progress, completed).
    - Receive ratings and feedback from customers.
- System Functions


- Match customers with available drivers based on location and availability.
- Manage user profiles, authentication, and authorization.
- Provide secure payment processing (future update).
- Store and retrieve trip history for both customers and drivers.

### 2.3 User Classes and Characteristics

The following user classes are expected to interact with the TruckSheba system.

- Customers
    - Individuals or companies requesting transportation of goods.
    - Frequency of use: Occasional to frequent, depending on transportation needs.
    - Technical expertise: Basic computer or smartphone literacy required.
    - Privilege level: Can create bookings, track trips, and provide feedback.
- Drivers
    - Truck owners or operators providing transportation services.
    - Frequency of use: Frequent, as the system serves as a work platform.
    - Technical expertise: Basic mobile/web application usage skills.
    - Privilege level: Can accept/reject requests, update trip status, and view trip
       history.
- Administrators
    - System managers responsible for overseeing operations.
    - Frequency of use: Continuous or periodic depending on monitoring needs.
    - Technical expertise: Moderate to advanced, with knowledge of user manage-
       ment and system monitoring.
    - Privilege level: Can manage user accounts, oversee bookings, resolve disputes,
       and generate reports.
- Testers and Developers
    - Internal users involved in testing, debugging, and maintaining the platform.
    - Frequency of use: Intensive during development and testing phases.
    - Technical expertise: High, with knowledge of software development, testing
       methodologies, and system architecture.
    - Privilege level: Access to internal logs, debugging tools, and test environ-
       ments.


### 2.4 Operating Environment

The TruckSheba system has the following operating environments:
Hardware Platform: The client side can be accessed from desktop computers, lap-
tops, tablets, and smartphones. On the server side, the system is expected to run on
either cloud-based or on-premises infrastructure with at least 4 CPU cores, 8 GB RAM,
and 100 GB of storage.
Operating System: For clients, the platform supports Windows 10/11, macOS,
Android, and iOS. The server environment is expected to run on Linux distributions,
which provide stability and scalability.
Software Platform: The system backend relies on Node.js with the Next.js frame-
work for web services. Data is managed using MySQL or MongoDB, while the client
side is supported by modern web browsers such as Chrome, Firefox, Edge, and Safari.
Network Environment: A stable internet connection is required for proper client–server
communication. To ensure security, all data transfers use the HTTPS protocol.
Other Software Components: The platform may integrate with third-party ser-
vices, including payment gateways and mapping APIs such as Google Maps, to extend
functionality and improve user experience.

### 2.5 Design and Implementation Constraints

The development of TruckSheba is subject to the following design and implementation
constraints:

- Corporate and Regulatory Policies: The system must comply with relevant
    data privacy regulations to ensure the protection of user information. Secure han-
    dling of personal data and trip details is mandatory.
- Hardware Limitations: Server specifications must be able to support concurrent
    connections from multiple users without performance degradation. Mobile devices
    present varying screen sizes and performance capabilities, which must be considered
    during design.
- Interface Requirements: Web interfaces must remain compatible with major
    browsers and be responsive across different screen sizes. APIs for third-party
    services, such as payment gateways and mapping systems, must strictly follow
    their respective protocols.
- Technologies and Tools: The system will be implemented using JavaScript with
    the Next.js framework. Databases will be managed using MySQL or MongoDB,
    while Git will be used for version control throughout the development lifecycle.
- Security Considerations: Strong authentication and authorization mechanisms
    must be enforced. Sensitive data, including user and trip details, must always be
    encrypted both in storage and during transmission.


- Design Conventions and Standards: Development must follow proper coding
    standards and best practices for JavaScript and Next.js. Consistent error handling,
    structured logging, and modular design patterns will ensure maintainability and
    scalability.

### 2.6 User Documentation

The TruckSheba system will be delivered with a comprehensive set of user documentation
to assist both customers and drivers in using the platform effectively. The documentation
will include a detailed user manual, which provides step-by-step instructions for account
registration, booking a truck, managing trips, and providing feedback.
An online help system will be integrated into the web application to provide context-
sensitive assistance, including tooltips, FAQs, and troubleshooting guides. Additionally,
tutorial videos will be made available to guide first-time users through the primary
functionalities of the system.
All documentation will be accessible in digital format auch as PDF or HTML and
designed to be easily understandable, even for users with minimal technical experience.
Regular updates to the documentation will be provided to reflect changes in features or
interfaces.

### 2.7 Assumptions and Dependencies

The development and operation of TruckSheba rely on several assumptions and external
dependencies. It is assumed that users will have access to a stable internet connection
and compatible devices such as smartphones, tablets, or computers with modern web
browsers. The system also assumes that drivers possess basic technical skills to operate
the application and update trip statuses in real time.
The project depends on third-party services, including mapping APIs such as Google
Maps for route calculation and optional payment gateways for future fare processing. It is
assumed that these services will remain available and maintain their current functionality
during development and deployment. Additionally, the system assumes compliance with
relevant data protection and privacy regulations.
Changes to any of these assumptions, such as interruptions in third-party services or
significant changes in browser compatibility, may affect system performance and func-
tionality. Therefore, careful monitoring and timely updates will be necessary to address
any deviations from these assumptions.


## 3 External Interface Requirements

### 3.1 User Interfaces

The TruckSheba system provides a web-based graphical user interface (GUI) for both
customers and drivers. The design follows standard web application conventions to
ensure usability and accessibility.
Customer Interface: Customers can register, log in, search for trucks, book trips,
track ongoing trips, and provide feedback. Key interface elements include text fields,
dropdowns for location selection, buttons for booking and payment confirmation, and
interactive maps for trip visualization. Error messages are displayed prominently with
clear instructions for correction.
Driver Interface: Drivers have a dashboard displaying incoming trip requests, trip
details, and status update controls. Standard buttons include Accept, Reject, Start
Trip, Complete Trip, and Logout. Notifications are provided for new trip requests and
updates.
GUI Standards: The system follows responsive design principles, ensuring proper
display across desktops, tablets, and mobile devices. Consistent fonts, colors, and button
styles are applied throughout. Keyboard shortcuts are provided for frequent actions (e.g.,
Enter for submission, Esc for cancel).
All detailed screen layouts, sample screens, and component-specific designs are docu-
mented separately in the User Interface Specification document.

### 3.2 Hardware Interfaces

The TruckSheba system interacts with various hardware components, both on the client
and server sides.
Client Devices: Customers and drivers will access the system using desktops, lap-
tops, tablets, or smartphones. The software interfaces with input devices such as key-
boards, mice, and touchscreens, and output devices such as monitors and mobile screens.
Server Hardware: The server hosts the application and database. It interacts with
network interface cards (NICs) for communication with clients and may interact with
external devices like payment terminals or IoT sensors in future expansions.
Data and Control Interactions: The client devices send requests to the server us-
ing HTTP/HTTPS protocols. The server processes these requests and sends responses
back, including trip information, notifications, and confirmation messages. All commu-
nications are designed to be secure and reliable, with proper error handling in case of
network issues.


Supported Devices and Protocols: Any modern device capable of running a
standard web browser is supported. Communication uses TCP/IP over standard internet
connections, with HTTPS for secure data transmission.

### 3.3 Software Interfaces

The TruckSheba system interacts with several software components to ensure proper
operation and integration:
Database: The system uses PostgreSQL or MongoDB for storing user profiles, trip
details, and transaction history. The software communicates with the database using
standard SQL queries (PostgreSQL) or relevant NoSQL commands (MongoDB).
Operating System: The server runs on Linux (Ubuntu 22.04 LTS recommended),
and client devices can use Windows, macOS, Android, or iOS. The system interfaces
with the operating system for file management, network communication, and security
services.
Libraries and Frameworks: The application is built using the Next.js framework
and JavaScript libraries for front-end interactivity. Any additional libraries (e.g., for
maps, notifications, or UI components) are included as dependencies and properly ver-
sioned.
External Services: Integration with third-party APIs such as Google Maps for
routing and optional payment gateways is required. Input and output data are exchanged
in JSON format, and API protocols are followed as per the respective documentation.
Data Sharing: Shared data includes user profiles, trip requests, trip status updates,
and ratings. Data access is controlled, and proper authorization mechanisms ensure that
users and system components access only their relevant data. Any constraints on data
handling or storage are implemented following security standards and best practices.

### 3.4 Communications Interfaces

TruckSheba uses standard web-based communication protocols. Clients and servers com-
municate over HTTPS to ensure secure data transmission. The system relies on TCP/IP
for network connections and supports real-time notifications between drivers and cus-
tomers. Message formats include JSON for API requests and responses. Future in-
tegrations, such as payment gateways or mapping services, will follow their respective
communication standards and encryption requirements to maintain security and data
integrity.


## 4 System Features

### 4.1 Registration and Authentication

#### 4.1.1 Description and Priority

This feature enables secure onboarding and login for customers and drivers. It supports
multiple registration options (email/password, social login, phone/OTP) and ensures
account safety with verification, two-factor authentication (2FA), and account lockouts.
Priority: High

#### 4.1.2 Stimulus/Response Sequences

- User registers with email, social account, or phone then System creates account
    and requests verification.
- User logs in then System authenticates credentials, may trigger 2FA if risky.
- User enters 2FA code then System grants access, with option to trust device.
- Multiple failed logins then System temporarily locks account.
- User resets password then System sends reset link/OTP and invalidates old ses-
    sions.

#### 4.1.3 Functional Requirements

- REQ-RA-1: System shall allow registration via email/password, social login
    (Google/Facebook), and phone/OTP.
- REQ-RA-2: System shall enforce verification of email/phone before full account
    access.
- REQ-RA-3: System shall support secure login with email/phone and password.
- REQ-RA-4: System shall implement 2FA for risky logins with a “trust device”
    option.
- REQ-RA-5: System shall lock accounts after 5 failed login attempts.
- REQ-RA-6: System shall provide password reset via email/OTP.
- REQ-RA-7: System shall invalidate all active sessions after password reset/change.


### 4.2 Manage Profiles

#### 4.2.1 Description and Priority

This feature allows customers and drivers to create, manage, and update their personal,
business, and vehicle profiles. It ensures accurate invoicing, job matching, and driver
availability settings. Priority: High

#### 4.2.2 Stimulus/Response Sequences

- Customer or driver registers then System prompts profile completion.
- Customer adds business profiles then System saves and allows switching at booking.
- Driver adds vehicle details then System validates and enables job eligibility.
- Driver sets zones, work hours, vacation days then System filters job offers accord-
    ingly.
- Driver pauses availability then System stops job notifications.

#### 4.2.3 Functional Requirements

- REQ-MP-1: System shall allow customers to create and manage multiple busi-
    ness profiles.
- REQ-MP-2: System shall allow drivers to create and manage personal and vehicle
    profiles.
- REQ-MP-3: System shall allow drivers to manage multiple vehicles or fleets.
- REQ-MP-4: System shall allow drivers to define preferred working zones on a
    map.
- REQ-MP-5: System shall allow drivers to set working hours by day.
- REQ-MP-6: System shall allow drivers to pause and resume availability with a
    single action.
- REQ-MP-7: System shall allow drivers to block specific dates for unavailability.

### 4.3 Real-Time Tracking

#### 4.3.1 Description and Priority

This feature provides shipment visibility to customers and allows drivers to share live
locations during active jobs. It supports ETA calculation, geofencing alerts, and event
timelines. Priority: High


#### 4.3.2 Stimulus/Response Sequences

- Customer books job then System shows truck’s real-time location.
- Driver progresses then System updates ETA and notifies customer of key mile-
    stones.
- Driver enters and exits geofence then System sends notifications to customer.
- Customer views shipment then System displays timeline of events.
- Driver pauses tracking then System stops location sharing.

#### 4.3.3 Functional Requirements

- REQ-RT-1: System shall provide real-time location tracking for active shipments.
- REQ-RT-2: System shall display ETA with adjustments for live traffic or weather.
- REQ-RT-3: System shall send geofence-based push notifications.
- REQ-RT-4: System shall maintain a timeline of shipment events.
- REQ-RT-5: System shall allow drivers to pause and resume location sharing.

### 4.4 File Disputes

#### 4.4.1 Description and Priority

This feature allows users (customers/drivers) to raise disputes on completed jobs, attach
evidence, and track resolution status. Admins manage cases with playbooks and audit
logs. Priority: Medium-High

### 4.4.2 Stimulus/Response Sequences

- User opens job details then System provides option to file dispute.
- User selects category and adds evidence then System logs dispute and notifies
    admin.
- Dispute meets pre-approved criteria then System issues provisional credit.
- Admin reviews case then System guides resolution and records actions.
- User checks status then System shows current stage
- User or admin communicatesindicates then System stores messages in dispute
    thread.


### 4.4.3 Functional Requirements

- REQ-FD-1: System shall allow disputes to be filed from job details.
- REQ-FD-2: System shall categorize disputes for proper routing.
- REQ-FD-3: System shall allow users to attach evidence (photos, chat logs, notes).
- REQ-FD-4: System shall provide provisional resolutions for pre-approved dis-
    putes.
- REQ-FD-5: System shall display dispute status to users.
- REQ-FD-6: System shall guide admins with standardized resolution playbooks.
- REQ-FD-7: System shall provide a communication thread per dispute.
- REQ-FD-8: System shall maintain an audit log of all dispute actions.

## 4.5 Payment System

### 4.5.1 Description and Priority

This feature manages Cash on Delivery (COD) transactions for customers, drivers, and
admins. It ensures transparency, proper recording of payments, and reconciliation of
COD across all stakeholders. Priority: High

### 4.5.2 Stimulus/Response Sequences

- Customer selects COD then System displays applicable COD fee upfront.
- Customer completes order then System generates receipt with COD details.
- Driver receives payment then Driver records transaction with digital receipt, op-
    tional photos, and notes.
- Driver submits partial payment then System logs entry and flags discrepancies to
    support.
- Admin reviews COD logs daily then System highlights exceptions for reconciliation.
- Admin performs manual adjustment then System requires justification notes and
    reflects them in finance reports.


### 4.5.3 Functional Requirements

- REQ-PS-1: System shall allow customers to select COD if available in their
    region.
- REQ-PS-2: System shall display COD fee upfront during checkout.
- REQ-PS-3: System shall generate a digital receipt after COD completion.
- REQ-PS-4: System shall allow drivers to record received cash with optional
    photos and notes.
- REQ-PS-5: System shall support partial payment entry and flag discrepancies
    for support review.
- REQ-PS-6: System shall reconcile COD transactions daily and flag unconfirmed
    payments.
- REQ-PS-7: System shall require notes for manual adjustments and log them in
    finance reports.

## 4.6 In-App Chat & Calling

### 4.6.1 Description and Priority

This feature enables real-time communication between customers, drivers, and admins.
It supports in-app messaging, photo sharing, and calling while ensuring privacy and
dispute management. Priority: High

### 4.6.2 Stimulus/Response Sequences

- Customer or driver sends a message in job thread then System displays message
    with read receipts.
- Customer or driver shares location pin, photo, or instructions then System attaches
    content to chat thread.
- Driver taps call button then System initiates a masked call.
- Driver selects quick reply then System sends pre-set message instantly.
- Call ends then System allows driver to tag outcome
- Admin accesses chat logs during dispute then System exports logs with privacy
    controls and retention rules.


### 4.6.3 Functional Requirements

- REQ-CC-1: System shall allow customers and drivers to send messages within
    the job thread.
- REQ-CC-2: System shall support sharing of location pins, photos, and pinned
    instructions.
- REQ-CC-3: System shall provide read receipts for all messages.
- REQ-CC-4: System shall enable masked phone calls between customers and
    drivers.
- REQ-CC-5: System shall provide drivers with quick reply options for common
    statuses.
- REQ-CC-6: System shall allow tagging of call outcomes for records.
- REQ-CC-7: System shall store chat logs with privacy restrictions and allow
    export for disputes.

## 4.7 Ratings & Reviews

### 4.7.1 Description and Priority

This feature provides a feedback system for customers and drivers, ensuring service
quality and accountability. Admins monitor feedback and apply remediation actions
when needed. Priority: Medium-High

### 4.7.2 Stimulus/Response Sequences

- Customer completes trip then System prompts for rating of professionalism, time-
    liness, and vehicle condition.
- Customer submits comments and photos then System attaches feedback to rating.
- Driver completes trip then System prompts for rating of customer readiness, load-
    ing time, and communication.
- System captures dwell time readiness then Auto-tags trip feedback.
- Admin reviews ratings then System triggers remediation workflows if thresholds
    are crossed.


### 4.7.3 Functional Requirements

- REQ-RR-1: System shall allow customers to rate professionalism, timeliness, and
    vehicle condition.
- REQ-RR-2: System shall allow customers to provide optional comments and
    upload photos for issues.
- REQ-RR-3: System shall allow drivers to rate customer readiness, loading time,
    and communication.
- REQ-RR-4: System shall auto-capture dwell time and apply late-readiness tags
    to driver feedback.
- REQ-RR-5: System shall enable admins to configure remediation actions for
    poor ratings.
- REQ-RR-6: System shall log all remediation actions (education, warnings, sus-
    pensions) for compliance tracking.

## 4.8 Route Optimization

### 4.8.1 Description and Priority

This feature ensures efficient routing for drivers, accurate ETA visibility for customers,
and operational analytics for admins. It accounts for truck-specific constraints and real-
time disruptions. Priority: High

### 4.8.2 Stimulus/Response Sequences

- Driver starts trip then System provides optimized route considering truck restric-
    tions
- Driver encounters traffic or closure then System dynamically reroutes with optional
    avoid-toll toggle.
- Customer tracks shipment then System displays ETA with confidence bands and
    disruption alerts.
- Severe incident occurs then System revises delivery window and sends notifications.
- Admin reviews performance then System generates analytics on route efficiency,
    dwell times, and service KPIs.


### 4.8.3 Functional Requirements

- REQ-RO-1: System shall provide truck-aware routing considering height, weight,
    and road restrictions.
- REQ-RO-2: System shall allow drivers to toggle avoid-toll options when rerout-
    ing.
- REQ-RO-3: System shall dynamically reroute drivers in response to traffic or
    closures.
- REQ-RO-4: System shall display ETA confidence bands and disruption notices
    to customers.
- REQ-RO-5: System shall send severe delay alerts with revised delivery windows.
- REQ-RO-6: System shall generate route efficiency analytics, including dwell
    times and service KPIs for admins.

## 4.9 Insurance & Safety

### 4.9.1 Description and Priority

This feature provides customers with insurance options, drivers with condition capture
workflows, and admins with claim management to ensure transparency and shipment
protection. Priority: Medium-High

### 4.9.2 Stimulus/Response Sequences

- Customer requests a quote then System displays coverage tiers based on goods
    class.
- Customer selects insurance then System attaches proof of coverage to job details.
- Driver performs pickup/drop then System prompts condition checklist, requiring
    extra steps for fragile shipments.
- Driver submits damage notes/photos then System attaches evidence to job record.
- Admin reviews incident report then System initiates claims process, tracks SLA,
    and updates status in real time.

### 4.9.3 Functional Requirements

- REQ-IS-1: System shall present insurance coverage tiers during quote process
    based on goods class.
- REQ-IS-2: System shall include proof of insurance and exclusions in job details.


- REQ-IS-3: System shall require drivers to complete pickup/drop condition photo
    checklists.
- REQ-IS-4: System shall enforce extra condition capture for fragile shipments.
- REQ-IS-5: System shall allow admins to initiate, track, and update claims with
    attached evidence.
- REQ-IS-6: System shall display SLA tracking and real-time claim status to ad-
    mins.

## 4.10 Document Upload & Compliance

### 4.10.1 Description and Priority

This feature enables drivers to upload compliance documents with smart capture, while
admins manage approval workflows and inspection checks to ensure regulatory compli-
ance. Priority: High

### 4.10.2 Stimulus/Response Sequences

- Driver scans license/permit then System uses OCR to auto-fill fields and detect
    expiry.
- System detects expiring document then System prompts driver to re-upload up-
    dated version.
- Admin reviews document then System allows approve/reject with reasons, blocking
    dispatch if expired.
- Admin applies partial approval then System records exceptions and allows appeals.
- Driver performs pre/post-trip check then System logs defects with severity tags
    and prevents dispatch for critical issues.

### 4.10.3 Functional Requirements

- REQ-DUC-1: System shall support OCR-based scanning of licenses, permits,
    and vehicle documents.
- REQ-DUC-2: System shall detect expiry dates and notify drivers to re-upload
    documents.
- REQ-DUC-3: System shall allow admins to approve/reject documents with rea-
    sons.
- REQ-DUC-4: System shall block dispatch for expired or unapproved documents.


- REQ-DUC-5: System shall allow partial approvals and appeals where appropri-
    ate.
- REQ-DUC-6: System shall enable drivers to perform pre/post-trip inspections
    with defect logging.
- REQ-DUC-7: System shall enforce severity tagging and prevent dispatch for
    critical defects until resolved.

## 4.11 Vehicle Categories

### 4.11.1 Description and Priority

This feature enables customers to select the appropriate truck size (small, medium,
or large) with suggested capacity ranges and example loads. It also provides capacity
warnings to ensure safe and efficient deliveries. Priority: High

### 4.11.2 Stimulus/Response Sequences

- Customer selects truck size then System displays capacity range and example loads.
- Customer enters load details then System checks against capacity.
- Load is near/exceeds limit then System shows warning and suggests larger vehicle.

### 4.11.3 Functional Requirements

- REQ-VC-1: System shall provide truck size options (small, medium, large).
- REQ-VC-2: System shall display suggested capacity ranges and example loads
    for each truck size.
- REQ-VC-3: System shall validate customer’s load details against chosen truck
    capacity.
- REQ-VC-4: System shall warn customers if the load is near or exceeds truck
    capacity and suggest an upgrade.

## 4.12 Booking and Scheduling

### 4.12.1 Description and Priority

This feature allows customers to schedule deliveries immediately or for later, set recurring
pickups, and view driver arrival times before payment. It also enables drivers to define
working hours to ensure efficient booking allocation. Priority: High


### 4.12.2 Stimulus/Response Sequences

- Customer books truck for now/later then System schedules delivery.
- Customer sets recurring pickups then System saves schedule for automation.
- Driver sets working hours then System assigns bookings within availability.
- Customer requests booking then System displays driver’s estimated arrival time
    before payment.

### 4.12.3 Functional Requirements

- REQ-BS-1: System shall allow customers to book trucks immediately or for later.
- REQ-BS-2: System shall allow customers to schedule recurring pickups.
- REQ-BS-3: System shall allow drivers to set and update their working hours.
- REQ-BS-4: System shall provide customers with estimated driver arrival time
    before confirming payment.

## 4.13 Fare Estimation

### 4.13.1 Description and Priority

This feature provides transparent fare calculation for customers and earnings visibility
for drivers. It updates fare estimates when booking details change and allows customers
to propose revised fares after dispatch. Priority: Medium

### 4.13.2 Stimulus/Response Sequences

- Customer enters booking details then System calculates and displays fare break-
    down.
- Driver views assigned trip then System shows net earnings after deductions.
- Customer changes booking details then System recalculates and updates fare.
- Customer requests revised fare after dispatch then System allows adjustment re-
    quest.

### 4.13.3 Functional Requirements

- REQ-FE-1: System shall provide customers with fare breakdown before booking.
- REQ-FE-2: System shall display drivers’ net earnings per trip.
- REQ-FE-3: System shall recalculate fare if booking details change.


- REQ-FE-4: System shall allow customers to propose revised fare after dispatch
    for unexpected changes.

## 4.14 Admin Dashboard

### 4.14.1 Description and Priority

This feature provides tools which will help admin to monitor and manage task in real
time, judge policies and prevent risks and fraud. It will provide a log file which will
contain exceptions, pricing information and promotions. Priority: High

### 4.14.2 Stimulus/Response Sequences

- Admin views live log console then System will return information regarding excep-
    tions, real time statuses and more.
- Admin reassigns driver for a trip then System will update all the affected user.
- Admin force-completes a trip then System will update all the affected user as well
    a mark that admin-provided.
- Admin updates pricing rules then System will notify all the user about all the
    necessary information regarding pricing.
- Admin imports/exports pricing rules then System will generate log files.
- Admin reviews risk alerts then System will generate flags based on that risk and
    will suggest step by step solution.

### 4.14.3 Functional Requirements

- REQ-AD-1: System will provide log files which will contain real time information.
- REQ-AD-2: System will allow admins to reassign drivers to trips and notify all
    the users.
- REQ-AD-3: System will enable admins to force-complete trips with mandatory
    notes for special cases.
- REQ-AD-4: System will allow admins to change base rates, promotions, and
    surcharges by region, time, or cargo category.
- REQ-AD-5: System will detect anomalies and assign flags as well as suggest
    solutions.


## 4.15 Capacity and Load

### 4.15.1 Description and Priority

This feature will help customers to specify detailed load requirements and which will
make sure drivers are matched with compatible trips. Customers can give necessary
information regarding load, while drivers receive automatic eligibility checks for trips.
Priority: High

#### 4.15.2 Stimulus/Response Sequences

- Customer inputs load details then System will judge and give them some flags ;
    flags impossible entries.
- Customer selects special handling template then System will load details based on
    predefined templates.
- Driver views job offer then System will performs eligibility checks and as well as
    shows warnings for near-capacity jobs.
- Driver accepts job then System will confirms compatibility and give the job to the
    driver.

#### 4.15.3 Functional Requirements

- REQ-CL-1: System will allow customers to input load details, including necessary
    parameters which will help filtering job.
- REQ-CL-2: System will validate load entries and warn impossible dimensions or
    configurations.
- REQ-CL-3: System will give predefined templates for common loads with special
    handling requirements.
- REQ-CL-4: System will perform auto eligibility checks for drivers based on pa-
    rameters.
- REQ-CL-5: System will display warnings to drivers for available jobs.
- REQ-CL-6: System will confirm job compatibility before giving jobs to drivers.


## 5 Other Nonfunctional Requirements

### 5.1 Performance Requirements

The TruckSheba system must meet specific performance requirements to ensure smooth
operation under various conditions. Booking requests and confirmations should be pro-
cessed within 2 seconds under normal load. Real-time notifications for trip requests and
updates must be delivered within 1–2 seconds. Database queries, such as retrieving trip
histories, must return results within 3 seconds. The server must support at least 500
concurrent users initially, with scalability options for future growth.

### 5.2 Safety Requirements

The system is designed to minimize possible loss, damage, or harm to users and data.
All user personal information and trip details must be securely stored and encrypted.
System failures or crashes should not result in loss of bookings or trip data, and regular
backups must be maintained. Safety mechanisms include proper validation of trip details
to prevent drivers or customers from receiving incorrect or misleading information. The
system will comply with relevant local and international safety regulations concerning
data handling and online services.

### 5.3 Security Requirements

TruckSheba enforces strict security and privacy standards. All users must authenticate
with secure credentials, and passwords must be stored using industry-standard encryp-
tion. All client-server communications must use HTTPS. Access control ensures that
users cannot access unauthorized data or perform restricted actions. Sensitive events
are logged for auditing purposes. The system follows relevant security policies and stan-
dards to protect user data and maintain privacy, ensuring compliance with applicable
regulations.

### 5.4 Software Quality Attributes

The software emphasizes several key quality attributes: The system must be reliable,
providing continuous service with minimal downtime and recovering gracefully from
failures. Usability is prioritized, ensuring an intuitive interface for both customers and
drivers, with responsive design across devices. Maintainability is achieved through
modular code, standardized coding practices, and proper documentation, facilitating


future updates. Portability allows the system to operate on various operating systems
and devices, while scalability ensures smooth operation as the number of users grows.
Efficiency is maintained by optimizing database queries and minimizing response times
for real-time interactions. When trade-offs are necessary, usability and reliability are
given higher priority than advanced feature complexity.

### 5.5 Business Rules

Several business rules govern the operation of TruckSheba:

- Only registered customers can book trips, and only registered drivers can accept
    bookings.
- Drivers must update trip status in real time; failure to do so may restrict their
    future access.
- Admins can manage user accounts and resolve disputes but cannot perform book-
    ings or deliveries.
- Trip cancellations and refunds follow defined policies to protect both customers
    and drivers.
- Users are responsible for providing accurate cargo information; the system validates
    entries to enforce this rule.

These rules do not define functional requirements themselves but imply certain func-
tional and validation features that the system must implement.


## 6 Other Requirements

### 6.1 Database Requirements

The system requires a robust database to store user profiles, trip details, bookings,
driver information, and transaction history. MySQL or MongoDB is recommended. The
database must support concurrent read/write operations, provide data integrity, and
include regular backup and recovery mechanisms.

### 6.2 Internationalization Requirements

While the initial deployment will focus on Bangladesh, the system must be designed to
support multiple languages and regional formats in the future. This includes date, time,
and currency formats, as well as text localization for the user interface.

### 6.3 Legal Requirements

The system must comply with local and international regulations concerning online
services, data privacy, and transportation. This includes secure storage of personal
information, encrypted communications, and adherence to contracts between customers
and drivers.

### 6.4 Reuse Objectives

The software architecture should be modular to facilitate future reuse of components,
such as the booking module, notification system, and user management module, in other
logistics or transport applications. Standard APIs and libraries should be used to enable
integration with third-party services and expansion to mobile platforms.

### 6.5 Other Pertinent Requirements

TruckSheba must be compatible with future updates of web browsers and operating
systems, and must be designed for scalability to handle increased numbers of users and
trips. The system should also support integration with payment gateways and mapping
services as optional enhancements in subsequent releases.


## Appendix A: Glossary

This glossary defines terms, acronyms, and abbreviations used in the TruckSheba SRS
to ensure clarity and consistency.

- SRS: Software Requirements Specification.
- API: Application Programming Interface, a set of functions that allow interaction
    between software components.
- GUI: Graphical User Interface.
- TBD: To Be Determined, indicates items pending specification.
- Customer: An individual or company that books transportation services via
    TruckSheba.
- Driver: An individual who owns or operates a truck and accepts transportation
    requests.
- Admin: A user with privileges to manage accounts, monitor the system, and
    resolve disputes.
- MySQL/MongoDB: Database management systems used for storing system
    data.
- COD: Cash on Delivery, a payment method where the customer pays for the
    shipment at the time of delivery.
- Geofence: A virtual perimeter set on a map; triggers notifications or actions when
    a vehicle enters or exits the area.
- OTP: One-Time Password, a temporary code used for secure authentication.
- Push Notification: A message sent from the TruckSheba system to a user’s
    device to provide updates or alerts.
- ETA: Estimated Time of Arrival, the predicted time a vehicle will reach its des-
    tination.
- Booking: A confirmed request by a customer for a truck to transport goods from
    a source to a destination.
- Trip: The complete journey of a vehicle from pickup to drop-off as part of a
    booking.


- Deadhead Miles: Distance traveled by a truck without carrying any cargo, typ-
    ically from the previous drop-off to the next pickup.
- Availability Status: Indicates whether a driver or vehicle is ready to accept new
    jobs (e.g., available, on break, off-duty).
- Audit Log: A secure record of all system actions, including bookings, disputes,
    status changes, and communications, used for tracking and accountability.
- Dispute: A formal complaint filed by a customer or driver related to a booking,
    such as overcharges, damages, or service issues.
- Provisional Credit: A temporary resolution (refund or adjustment) issued to a
    customer before the full dispute is resolved.
- Fleet: A collection of vehicles managed by a driver or company, which can be
    individually tracked and assigned jobs.
- Zones: Geographical areas defined by a driver for preferred job assignments or
    operational limits.
- Notification Thread: A dedicated communication channel within the system for
    discussions related to a dispute or booking.
- Session: A user’s active interaction period with the system, which can be invali-
    dated for security reasons.


## Appendix B: Analysis Models

In this section, we will include diagrams and models that help analyze and design the
TruckSheba system.

- Use Case Diagram: Illustrates the interactions between users (customers, drivers,
    admins) and the system.
- Class Diagram: Shows the main classes such as User, Trip, Vehicle, Booking,
    and their relationships.


## Appendix C: To Be Determined List

The following items remain TBD and will be tracked to closure:

1. Integration details for future payment gateways.
2. Support for additional international languages and localization standards.
3. Detailed performance benchmarks under heavy load conditions.
4. Final design of notification and alert systems for drivers and customers.
5. Specific third-party API contracts for routing and mapping services.


