# System Description

Mr. ED (Emergency Department) is a web-based application that lowers friction for eligible citizens to seek medical care and to decrease impact on the medical system by allowing individuals in need of medical attention to be assessed at home. Mr. ED utilizes a brief questionnaire in order to determine the severity of their medical issue prior to attending their local emergency department. Users of the system are already registered for medical care in the Province of British Columbia and can log-in with their Personal Health Number in order to undergo virtual triage. The system will then route the patient based on the severity and type of medical issue in order to minimize impact on the emergency department by directing patients with low severity or non-emergent conditions toward the appropriate care avenue.

Software architecture has been designed following a microservice paradigm. We have identified and developed three microservices to best satisfy our use cases: Maps Service, Notification Service, and User Management Service. There is a fourth and fifth microservice, being the Virtual Triage Service and the ED Load Service, which have been deemed out of scope for implementation at this time. They manage the triage logic and communicating/analyzing ED loads, respectively, and are being treated as "black boxes", and are assumed to function correctly.

# Use Case Diagram

![Use Case Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M1/UseCaseDiagram.drawio.png)

Use Case Textual Descriptions can be found on their wiki page: [Use Case Descriptions](UseCases)

# Component and Connector View

UML Component Diagram and textual description of design explaining each microservice.

![Component & Connector View Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/OverallSystem_CC.drawio.png)

## Overall System View
![M2 CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/M2%20C%26C%20System%20Diagram.drawio.png)

Our system utilizes five major components, identified as Microservices, to function.
1. User Management System - A component which accesses the database, sorts and organizes it, and provides user information to the components which require such information. As of now, only the Triage System requires an interface, in order to compare past user history with a current active triage process.
2. Triage System - An out-of-scope component, identified by its black component symbol. Assumed to behave correctly, and requests info from the User Management System's interface, as well as contacts the Notification System through their interface.
3. Notification System - A component which handles sending messages to users of the ED system who have opted in at the end of the triage process. Provides a interface to the Triage System, for it to pass info to the Notification system and begin the notification process. Accesses the interface given by the ED Load System to query current status of EDs, to inform when to send the notification.
4. ED Load System - Another out-of-scope component, similarly identified by a black component symbol. Assumed to behave correctly, and provides interfaces to both the Maps System and the Notification System, through which info of current ED loads are accessed.
5. Maps System - A component which displays a local map with nearby EDs, as well as their current load. Accesses the interface given by the ED Load System to represent the location and current status of EDs within a certain area.

Each component given a label of <\<Microservice>>, with the exception of the ED Load System and Triage System, are expanded upon in their own C&C diagram, as seen below.

## Map Service Detailed View
![Map Service Detailed View](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/MapServiceAssets/Map_CC.png)

TODO: textual description

## User Management Service Detailed View
![User Management Service Detailed View](https://github.com/uvic-teach/project-m1-team9/blob/31febede5c38eb53df9076228ec1b06e17cc1357/Assets/M2/UserManagementServiceAssets/UserManage_CC.drawio.png)

TODO: textual description

## Notification Service Detailed View
![Notification Service Detailed View](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/NotificationServiceAssets/Notification_CC.png)

TODO: textual description

# Sequence Diagrams

## User Management

![Login Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/Login_SD.png)

TODO: textual description

![Registration Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/Registration_SD.drawio.png)

TODO: textual description

## Notifications

![Notification Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/NotificationServiceAssets/Notification_SD.drawio.png)

TODO: textual description

## Maps

![Nearby Solution Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/MapServiceAssets/NearbySolution_SD.drawio.png)

TODO: textual description

## View ED Loads (NYI)

![View ED Loads Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/ViewEDLoads_SD.drawio.png)

TODO: textual description

## Virtual/Real Triage (NYI)

![Real Triage Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/MapServiceAssets/RealTriage_SD.png)

TODO: textual description

# Allocation View

UML Deployment Diagram and textual description of chosen deployment technologies (per microservice). Describe and point out evidence that you have successfully deployment skeleton microservice stubs. Team responsibility table showing which team members work on which microservice component

## User Management

![User Management Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/UserManage_DD.png)

TODO: textual description

## Notifications

TBD

TODO: textual description

## Maps

![Maps Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/MapServiceAssets/Map_DD.png)

TODO: textual description

## Microservice Contribution Table

|   Microservice  | Team Members         |
|:---------------:|----------------------|
| User Management | Robbie, Brendon      |
| Notifications   | Albert, Brendan, Mac |
| Maps            | Stephen, Josh        |

# Interface Specifications

Interface Specification for the UserManagement microservice can be found here:
[https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/UserManage_REST.md](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/UserManage_REST.md)

# Contributions

* **Brendon Waters** - Issue management, explore user management micro-service mock implementation options (Flask, Django), Log-in Sequence Diagram and textual description, scaffold Django user management microservice app, 
* **Brendan Wadey** - Notification micro-service C&C, Overall System C&C and its textual description, issues management, update System Description
* **MacKenzie Larsen** - Implementation of email notification python script and "mock", PatientNotificationSequenceDiagram.drawio.png
* **Albert Gorenstein** - Virtual Triage sequence diagram
* **Stephen Neale** - Map Service implementation, Map Service C&C diagram and description, Map Service deployment diagram and description, Real Triage sequence diagram and description.
* **Josh Sheehan** - Map Service implementation. Collection and cleaning of hospital data. Worked in collaboration on the C&C and deployment diagram for EDMapservice, Locate Nearby Solution sequence Diagram. 
* **Robbie Thomlinson** - User Management Component and Sequence Diagrams

