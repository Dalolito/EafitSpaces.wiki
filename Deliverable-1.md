# 1. Introduction
## 1.1 Purpose

EAFIT University has an innumerable number of spaces that students, professors and administrative staff can access for different uses such as teaching, tutoring, meetings for student groups, administrative meetings, among many others. However, to use these spaces and reserve them, it must be done through a form or in person for music spaces. Therefore, to solve this problem, we seek to develop a web application that allows the search for spaces available at the time for use and to reserve them.

## 1.2 Scope

EafitSpaces is a web application made for all students, teachers and administrative staff of EAFIT University. This system will allow you to view and reserve all available spaces, from classrooms to auditoriums. Our system will help save time and have greater efficiency and response when reserving an educational space. Our system will also allow administrative staff to add and manage spaces, as well as view statistics.

## 1.3 Product Overview
### 1.3.1 Product Perspective
EasfitSpaces is an application developed as part of the university's ecosystem of tools. It aims to optimize the room booking process by integrating efficiently with existing systems and providing an intuitive interface for users. The system communicates with the academic resource management system to obtain room availability information. This integration allows reservation data to be synchronized and updated in real-time, ensuring a seamless experience for users.

The EafitSpaces user interface is designed to be intuitive, allowing users to select specific rooms, view their availability in real-time, and make reservations through a streamlined process.

The system will be continuously monitored to ensure availability. Weekly preventive maintenance will be performed to ensure optimal performance of the application.

EafitSpaces will need to be adapted to the university's internal network, and the interface will need to be customized with institutional branding. In addition, access settings will need to be adjusted depending on the type of user (student, teacher, administrator), ensuring that each group has access to the appropriate functionalities within the system.

### 1.3.2 Product Functions

Functions for Students and Teachers:
* Space Reservation: Students and teachers will be able to reserve the different spaces that are available.
* Viewing the main characteristics of the spaces: Students and teachers will be able to see the characteristics of all the spaces at any time in order to select the most convenient option
* Filtering the spaces: Students and teachers will be able to filter the required spaces according to their needs
* Canceling or changing a reservation: Students and teachers will be able to cancel or change a reservation at any time after having made it

Functions for Administrative Staff:
* Reservation Management: Administrative staff will be able to not only view spaces and reservations made, but will also be able to delete and/or change reservations made depending on the need
* Viewing Statistics: Administrative staff will be able to view statistics in real time with which they will be able to track reservations, spaces that are most used, among others

### 1.3.3 User Characteristics
For all user groups, the application must ensure intuitive navigation and adequate accessibility. The EafitSpaces interface will be designed to be inclusive and adaptable to the needs of each type of user, ensuring that everyone can use the system effectively and efficiently.
Students and teachers, generally in higher education and with varying levels of training, have basic experience in the use of web and mobile applications. Most are proficient in the use of basic technologies. The design should be intuitive and easy to use.
Administrators have a high level of education and experience in resource administration and system management. They are advanced users who require access to administrative functions of the system, such as reservation management, reporting and system configurations.

### 1.3.4 Limitations
The development and implementation of EafitSpaces is subject to several constraints that may influence the way the project is carried out and the options available to the vendor. 
EafitSpaces needs to integrate with other existing university systems, such as the academic management system and the authentication system. These interfaces need to be carefully designed to ensure smooth integration and avoid conflicts with existing systems.
The system must provide control functions for reservation management, room management and access configuration. These functions must be precise and well-defined to avoid errors and misunderstandings.
The application must meet high-quality standards, including reliability and availability. The system is expected to operate continuously and efficiently, minimizing downtime and errors.
## 1.4 Definitions
DATABASE: a large amount of information stored in a computer system in such a way that it can be easily looked at or changed 
USER: someone who uses a product, machine, or service 
ADMINISTER: to control the operation or arrangement of something 
USER INTERFACE UI: the way in which the information on a computer, phone, etc. and instructions on how to use it are arranged on the screen and shown to the user 
USER EXPERIENCE UE: the experience of someone using a product, system, or service, for example whether he or she finds it enjoyable and easy to use 
RESPONSIVE WEB DESIGN RWD: is a design approach that addresses the range of devices and device sizes, enabling automatic adaption to the screen, whether the content is viewed on a tablet, phone, television, or watch 

# 2. References

![imagen de referencia](https://github.com/Dalolito/EafitSpaces/blob/main/WhatsApp%20Image%202024-08-11%20at%208.48.10%20PM%20(1).jpeg)
![imagen de referencia](https://github.com/Dalolito/EafitSpaces/blob/main/WhatsApp%20Image%202024-08-11%20at%208.48.10%20PM.jpeg)


# 3. Specific Requirements
## 3.1 External Interfaces
no aplica a nuestro proyecto
## 3.2 Functions

* RF1: The system shall allow students and professors to reserve rooms for their activities.
* RF2: The system shall enable students and professors to view the main characteristics of the rooms, such as capacity and available devices.
* RF3: The system shall provide real-time information about room availability to students and professors.
* RF4: The system shall allow the administrative staff to cancel reservations.
* RF5: The system shall enable students, professors, and administrative staff to manually cancel or change reservations.
* RF6: The system shall implement user authentication for students, professors, and administrative staff.
* RF7: The system shall allow the administrative staff to filter rooms based on different criteria.
* RF8: The system shall enable the administrative staff to consult reservations.
* RF9: The system shall allow students and professors to filter reservations according to specific needs.
* RF10: The system shall provide administrative staff with reports of the information collected from reservations.
* RF11: The system shall allow the administrative staff to change the characteristics of a room.
* RF12: The system shall offer an easy and intuitive interface for students, professors, and administrative staff.
* RF13: The system shall enable students and professors to rate the service after using it.
* RF14: The system shall provide instant reservation confirmation to students and professors.
* RF15: The system shall include a chatbot for the administrative staff, providing recommendations and information about room reservations.
* RF16: The system shall offer a chatbot to the administrative staff for recommendations about the administration of university services, such as bathroom cleaning schedules.
* RF17: The system shall present data collected from reservations using statistics and graphics.
* RF18: The system shall maintain a reservation history for administrative staff.
* RF19: The system shall include a guide map feature accessible to students, professors, and administrative staff.
* RF20: The system shall present a heat map of the university blocks for the administrative staff.


## 3.3 Usability Requirements

UR1:Ease of Navigation:
Users should be able to find and use core system functions (such as room search, reservation, and availability display) with no more than three clicks from the home screen. 

UR2:Booking Time:
The average time required to complete a salon reservation from start of the process to confirmation should be less than 5 minutes. This includes selecting the room, entering details, and receiving a confirmation.

UR3:Data Entry Error Rate:
The system should have a minimum data entry error rate. This refers to errors made by users when entering information into the booking forms, such as dates or room details. The system should provide clear validations and error messages to help users correct any incorrect entries.

UR4: Users should be able to filter spaces or reservations and receive results in no more than 5 seconds.

UR5: The system should be able to generate reports for administrators in no more than 1 minute.

UR6: The average user rating for their experience within the application should not be lower than 4 (using a 1 to 5 scale).

## 3.4 Performance Requirements
Number of Concurrent Users:
EafitSpaces must be able to support at least 200 concurrent users without significant performance degradation. This includes users performing searches, making reservations and managing rooms in real time.

Room Search Response Time:
The system should provide room search results in less than 3 seconds for queries with basic filters (such as date and time). 

Transaction Processing Capacity:
The system must be capable of processing up to 50 room reservations per minute during periods of high demand. This includes checking availability, updating room status and generating confirmations.

Information Management:
EafitSpaces must handle up to 1000 salon and reservation records in the database without impacting performance. Information should include details such as room capacity, availability and past bookings.

Home Page Load Time:
The system home page should load in less than 2 seconds under normal loading conditions. During peak demand periods, the load time should not exceed 4 seconds.
## 3.5 Logical Database Requirements 
Types of Information Used by Functions:
The database should store information related to rooms, reservations, and users. This includes room data (such as name, capacity, location, and available equipment), reservation data (such as date, time, duration, and user who made the reservation), and user data (such as identifiers, names, e-mail addresses, and roles).

Frequency of Use:
Reservation and availability information should be updated in real-time. Data on rooms and users are updated frequently, with changes in reservations or profile updates. The database is expected to handle multiple updates per minute during periods of high demand.

Access Capabilities:
The database must allow concurrent access for multiple users and processes. Administrators should have full access to manage and review reservations, while users have limited access to view and make reservations. In addition, appropriate access controls should be implemented to protect sensitive information and ensure data security.

Data Entities and Their Relationships: The model will include entities such as users, spaces, reservations, and resources. Each reservation must have associated space, user, and resources.

Integrity Constraints: Each person must have a unique user account and related data. Information about spaces and reservations can only be modified by administrators, who will not have access to sensitive elements such as user passwords.

Data Retention Requirements: User data will be retained as long as the user remains active. Reservation data will be kept for up to one year after the reservation. Data about spaces will be retained while the spaces remain enabled.

## 3.6 Design Constraints
DC1: The visual design of the application must follow guidelines and color palettes consistent with other university services and systems, as it is intended to be part of those systems.

DC2: The data management system must be scalable to accommodate the potential number of users within the university.

DC3: The application must be able to handle all exceptions in a way that ensures the user understands what might be happening and avoids "error" screens.

# 4. Video

> * [Video About our Project](https://youtu.be/BQVvVDZ6kTM)

# 5. Project Management

> * [Backlog](https://github.com/users/Dalolito/projects/2)
