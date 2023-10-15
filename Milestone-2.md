# System Description

Mr. ED (Emergency Department) is a web-based application that lowers friction for eligible citizens to seek medical care and to decrease impact on the medical system by allowing individuals in need of medical attention to be assessed at home. Mr. ED utilizes a brief questionnaire in order to determine the severity of their medical issue prior to attending their local emergency department. Users of the system are already registered for medical care in the Province of British Columbia and can log-in with their Personal Health Number in order to undergo virtual triage. The system will then route the patient based on the severity and type of medical issue in order to minimize impact on the emergency department by directing patients with low severity or non-emergent conditions toward the appropriate care avenue.

Software architecture has been designed following a microservice paradigm. We have identified and developed three microservices to best satisfy our use cases: Location Service, Notification Service, and User Management Service. There is a fourth and fifth microservice, being the Virtual Triage Service and the ED Load Service, which have been deemed out of scope for implementation. They manage the triage logic and communicating/analyzing ED loads, respectively, and are being treated as "black boxes", and are assumed to function correctly.

# Use Case Diagram

TODO: VER2

# Component and Connector View
UML Component Diagram and textual description of design explaining each microservice.

## Overall System View
![M2 CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/M2%20C%26C%20System%20Diagram.drawio.png)


## Map Service Detailed View
[[todo: embed image when branches are merged]]

[[todo: textual description]]

## User Registration Service Detailed View
[[todo: embed image when branches are merged]]

[[todo: textual description]]

## Notification Service Detailed View
[[todo: embed image when branches are merged]]



# Sequence Diagrams
For each Scenario (each use case) and textual description



# Allocation View

UML Deployment Diagram and textual description of chosen deployment technologies (per microservice). Describe and point out evidence that you have successfully deployment skeleton microservice stubs. Team responsibility table showing which team members work on which microservice component

# Interface Specifications

Documentation for each interface or links to external site like Postman or Swaggerhub

# Contributions

* Brendon Waters - Issues management, explore user management micro-service mock implementation options (Flask, Django), Log-in Sequence Diagram
* Brendan Wadey - Notification microservice C&C, issues management, update System Description
* MacKenzie Larsen - Implementation of email notification python script and "mock", PatinetNotificationSequenceDiagram.drawio.png
* Albert Gorenstein - 
* Stephen Neale - 
* Josh Sheehan - Collection and cleaning of hospital data. Worked in collaboration on the C&C diagram for EDMapservice, Locate Nearby Solution sequence Diagram. 
* Robbie Thomlinson - User Management Component and Sequence Diagrams

