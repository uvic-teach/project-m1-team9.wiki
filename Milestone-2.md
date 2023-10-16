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

### Description:
Below is a textual explanation of the Map microservice, designed to render a map with nearby ED locations given the user's location.

### Components:
- EDMapData: A python application that parses the bc.gov public database of ED locations for displaying on MapService.
- EDMapView: A python component in the Django-based webapp responsible for compiling contextual data (such as the interactive map) to build HTML for the webpage.
- EDMapURLHandler: Another python component in the Django webapp responsible for mapping URL requests to the map service to the interactive map HTML and Javascript.
- Leaflet Map Library: An open-source Javascript Library capable of rendering interactive mobile-friendly maps with contextual data such as coordinates, field containers, and groupings.
- BC.gov: A CSV of the official government of British Columbia's public database of ED locations.

### Connectors:
- HTTP Connector: Facilitates connection between the User Application and the Map Service.
- Parsing Connector: Links the EDMapData parsing script to a given CSV of ED locations.
- JavaScript Library Connector: Connects the Leaflet Map Library to the EDMapView HTML response renderer.

### Ports & Interfaces:
- EDMapService HTTP Port: Exposes an HTTP endpoint for the User Application to embed the service's interactive map, and to provide user location data.
- Map Rendering Javascript: Leaflet Javascript interface for the EDMapView to render and display ED location data on a map.
- Coordinate Parsing Interface: Python integrated interfaces to extract the ED coordinates from the external CSV source.

### Relationships:
1. EDMapData <-> BC.gov : The coordinate parsing interface extracts the ED location data into workable data format for the webpage.
2. EDMapView <-> Leaflet Library : The JavaScript Library connector enables EDMapView to utilize the Leaflet library for map rendering.
3. EDMapView <-> MrED User Application: The EDMapService HTTP Port is visited by the user application for embedded map viewing in the user interface.
4. EDMapURLHandler <-> MrEd User Application : The EDMapService HTTP Port is given contextual data of the user's location for appropriate map rendering.

### Dependencies:
1. The Django based web app EDMapService depends on the EDMapData to retrieve and provide ED coordinates data.
2. The EDMapView component relies on the JavaScript Library Connector to interact with the Leaflet library for map rendering.

### Configuration:
- The EDMapService microservice is configured with appropriate routing and settings to handle incoming HTTP requests and serve rendered map responses.
- The EDMapData module is configured to retrieve data from BC.gov's public spreadsheet of ED coordinates.

### Constraints:
- The service relies on the availability and accessibility of BC.gov's public spreadsheet whenever the CSV file needs to be updated.
- The EDMapService is limited to the constraints and capabilities of the Django web framework.
- The EDMapView component is constrained by the capabilities of the Leaflet Map Library's map rendering limitations.

## User Management Service Detailed View
![User Management Service Detailed View](https://github.com/uvic-teach/project-m1-team9/blob/31febede5c38eb53df9076228ec1b06e17cc1357/Assets/M2/UserManagementServiceAssets/UserManage_CC.drawio.png)

### User Management Component Diagram Description

#### Description

#### Ports

##### ManageUsers
The User Management microservice supplies a ManageUsers interface that gives access to user data, and user registration functionality.  This interface is structured as a REST API.

##### DB Access
The User Management microservice depends on access to a database.  This database is soley accessed by the user management microservice.  This access is abstracted through an interface to lower the dependancy on the particular DB schema being used.

#### Sub Components

##### User Repository
###### Description
This component further abstracts access to the database by providing specific user queries.
###### Provides
- User repository
###### Dependencies
- Access to user database

##### User Service
###### Description
Implements business logic, and provides abstracted functionality needed for REST API endpoint requests.
###### Provides
- User service
###### Dependencies
- User repository
- User registration

##### User Registration
###### Description
A component that is responsible for user registration logic.  This component is necesary to decrease dependancy on some specific registration strategy (what data is required, how auth is handled, etc...).
###### Provides
- User registration logic
###### Dependencies
- None

##### User Controller
###### Description
A component that handles REST API routes. This component will be responsible for responding to requests.
###### Provides
- User controller
###### Dependencies
- User service

## Notification Service Detailed View
![Notification Service Detailed View](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/NotificationServiceAssets/Notification_CC.png)

This CC diagram describes how emails.py accesses ED loads from an external system which it depends on. It's also shown that email_notification.py depends on using Gmail to send emails and messages to the outside world.

# Sequence Diagrams

## SD-3 Virtual Triage

![Virtual Triage Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/e38627063bc98119734fe5f2106759b27a75944f/Assets/M2/VirtualTriage_SD.png)

### Description:
This is a sequence diagram for virtual triage covering the main usecases.

### Participants:
- Patient
  - P : Person seeking treatment.
- MisterEd Virtual Triage
  - VT : Virtual triage service we provide
- Notification System
  - NS : Sends notifications and keeps tract of the ED queue
- Map Service
  - MS : Map microservice that shows the locations of health services
- BC Health Database
  - HDB : Stores patient data and medical history
- Emergency Department
  - ED : Emergency department at the hospital, has a queue
- Non-Emergency Health Options
  - NE : Any external health resource to treat patients (Clinic, OTC medication)

### Messages:
P   ->  VT  : Patients starts virtual triage through MisterED

VT -->> P   : Virtual triage sends the survey questions to the patient

P   ->> VT  : Survey questions answered

VT  ->  HDB : Virtual triage requires medical history to accurately assess patient condition/risk

HDB -->>VT  : Medical history returned by the BC health database to help with triage

VT  ->  VT  : Process information, determines if the ED is required at all, and if so, if the triage is safe to do virtually

alt ED Required Case 1

    alt ED Required: Can be virtually triaged Case 1.1
    
        VT -->> P  : ED recommended to patient
        
        VT -> ED   : ED notified of patient and their triage result
        
    else ED Required: Cannot be virtually triaged Case 1.2
    
        VT -->> P  : In person triage recommended
        
        P ->    ED : Patient visits ED in person
        
        ED -->> P  : Patient is triaged in person
        
    ED ->> NS  : Patient added to queue based on triage result
    
else Can be virtually triaged: Non-Emergency Result Case 2

    VT -->> P  : Non-emergency recommended
    
    P  -> MS   : Checks map for treatment options nearby. This could be many things
    
    MS -->> P  : Non-Emergency health options displayed on map
    
    P  -> NE   : Emergency not required, other options used
    
    NE -> P    : Patient treated. This means that the diagram ends for the patient here in this case, and they stop interacting with our system.
    
NS ->>  P      : Patient told they are on the queue and will be notified

I was thinking of adding that the patient would be asked if they wanted a notification or ot wait but I figured if we're assuming they're using the MisterED system they would want to wait at home instead of at the ED.

loop forever

    ED ->>  NS     : Update queue
    
    if patient is soon in queue
    
        NS ->>  P      : Notification sent
        
        break
        
P   ->  ED     : Patient goes to ED

ED -->> P      : Patient treated

#### Notes:
1. Integration of the maps service is not finalized or thought out too well, as well as viewing current ed loads
2. Didn't display the case where the patient chooses to not deal with the MisterED notification system, misses the notification, or chooses to not receive notifications and just wait at the ED.
3. Could explore in more detail what the triage process would look like but would need to contact health professionals for input.


## SD-4 Sign-in to Mr. ED

![Login Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/Login_SD.png)

#### Description:
The Login Sequence Diagram demonstrates the exchange of messages between the User,
UI, Authentication Server, and Database.

#### Participants:
- **User**: The User is a person that is eligible to recieve medical care in BC that is registered with MSP and has a Personal Health Number (PHN).
- **User Interface (UI)**: Represented the web based interface for the User to access the system.
- **Authentication Server (Auth)**: A 3rd party authentication service hosted by BC Gov that allows the system to authenticate a user for access to the system based on both valid credentials, and medical care eligibility.
- **Database (DB)**: Stores user session data for interaction with the system as provided by the authentication provide and the user.

#### Messages:
1. **User Credentials**: User submitted PHN and passphrase provided in web UI.
2. **Token Exchange**: UI forwards user credentials as OAuth request to 3rd part Authentication server and stores valid response token for session in DB
3. **Valid Reponse Token**: Returned from 3rd party Authentication server, and directed to UI to update user view to Emergency Department (ED) Map view.
4. **Invalid Response Token**: Returned from 3rd party Authentication server, and directed to UI to update user view to have client re-attempt login request.

#### Notes:
- **Authentication Fragment (Messages: Step 2)**: Refer to Registeration Sequence Diagram for a description of the Authentication Fragment


***

## SD-5: Register to Mr ED

![Registration Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/Registration_SD.drawio.png)

#### Description:
The registration sequence diagram represents the process of registering a new users with the Mr ED system.  This includes interaction with a 3rd part authentication provider.

#### Participants:
- User: The Mr ED user who is registering with Mr ED.
- UI: The interface through which the user is interacting with the Mr ED system.
- Auth Provider: A provider of user auth. This provider is being treated as a black box. In practice, this would be some private, or governent related system that verifies user credentials (PHN, name) and manages auth.
- User Management: The Mr ED server responsible for persisting user data. 

#### Messages:
1. User enters their name
2. User enters their personal health number (PHN)
3. User enters their date of birth
4. User enters their password
5. Register with auth provider: the users password, PHN and name is sent to an auth provider.
6. Valid registration
    1. User token: the auth provider returns some unique identifier that can be used to associate the users data with their authentication credentials.
    2. User registration: user token, along with user registration form details are sent to the Mr ED user management service to be persisted.
6. Invalid registration
    1. Notify invalid: The auth provider notifies the UI that the provided registration credentials are invalid
    2. Prompt to try again: The UI displays a message to the user, indicating that they must try entering different credentials

#### Authentication fragment

##### Participants:
- User
- UI
- Auth provider

##### Messages:
1. PHN and Password: The users authentication credentials are sent to the auth provider
2. JWT and User Token: A JWT and user token are returned to the UI - the JWT will manage the users authenticated session, and the user token will be used to determine what details are needed from the Mr ED user management system.
3. User token sent to Mr ED user management: The users token is sent to Mr ED, and any necessary data for the users session is returned.

***

## Notification Sequence

![Notification Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/NotificationServiceAssets/Notification_SD.drawio.png)

## SD-6: Register to Mr ED

### Description:
The notification sequence diagram represents the process of sending a notification once the user has completed virtual triage with the Mr ED system.  This includes interaction with a 3rd party email service.

### Participants:
- Patient: The Mr ED user who has completed virtual triage and is waiting for their turn to travel to travel to an ED.
- Virtual Triage Microservice: The Mr ED microservice responsible for completing the virtual triage with the user and determining their results.
- Notification Microservice: The Mr ED microservice responsible for notifying the user when it is their turn to go to an ED.
- ED Load Microservice: The Mr ED microservice responsible for determining and displaying the queue loads at a given ED. 
- ED: The health care facility the user will be travelling to when it is their turn to receive treatment.
- Google Email Service: The email service which delivers the notifications via email to the user.
 
### Messages:
1. Once virtual triage is completed, user agrees to receive a notification
2. Virtual Triage Microservice requests that a notification be sent to user
3. A loop occurs while there is a queue for the ED
1. Notification Microservice requests the ED load
2. ED Load Microservice requests the ED load
3. ED returns the queue load 
4. ED Load Microservice returns the queue load
5. Notification Microservice requests an email be sent to the user
6. Google Email service sends the email notification to the patient and makes the sent email viewable to the Notification Microservice.


## Real Triage Sequence

![Real Triage SD](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/RealTriage_SD.png)

### Description:
The Real Triage Sequence Diagram demonstrates how a user would be directed to visit an Emergency Department (ED) for an in-person triage.

### Participants:
- **User**: The User is a person that is eligible to receive medical care in BC that is registered with MSP and has a Personal Health Number (PHN).
- **User Interface (UI)**: Represented the Mister ED web based interface for the User to access the system.
- **Emergency Department (ED)**: Emergency Department that receives the user for an in-person triage with intent of assuming responsibility of care for the user afterwards.
- **Database (DB)**: Stores user appointment and ED schedule data to orchestrate when the user is to visit the ED in person.

### Messages:
1. **Take virtual triage**: User accepts a virtual triage on the Mister ED interface.
2. **Make ED appointment**: UI forwards user credentials and virtual triage results to the DB for scheduling a visit to an ED.
3. **Make in-person triage appointment**: UI forwards user credentials and the failed virtual triage results to the DB for an in-person triage appointment with an ED.
4. **Notify of appointment**: DB notifies the Emergency Department that an appointment with a user was successfully scheduled, with details on whether it is for an in-person triage or for post-triage care.
5. **Appointment made**: DB notifies the user interface that an in-person triage or post-triage care appointment has been successfully scheduled, with details on location and time.
6. **Appointment information**: User interface displays to the user that an appointment has been successfully made, with details on the ED location, and time.

## Nearby Solution Sequence

![Nearby Solution Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/NearbySolution_SD.drawio.png)

### Description:
The Nearby ED location sequence Diagram shows the sequence that occurs when a patient wants to use the feature to quickly find a hospital or other form of care nearest them. 

### Participants:
- Patient: The patient is the user that is trying to locate a health service near them.
- MR ED System: The MR ed system is the interface that the patient interacts with.
- Map Service: The map service is an equivalent to google maps that has data on coordinates of health services.
- ED: A Emergency Department that can provide care to patients
- GP clinic: a clinic that provide care to patients

### Messages:
1. Open MR ED System: user opens up the mr ed system so they can interact with the interface
2. Input Desired Locations: User while within The MrED system inputs the desired Health locations that they would like to use.
3. Look for Desired Location: System goes to map service to grab information on the available locations based on user input.
4. Return Suitable Location: map service finds and returns locations that work based on users input.
5. System shows users locations and care options: Interface shows user a list of the options of care and location.
6. Patient Chooses Available care and location option: Pick one of the options that was presented.
7. MR ED Notifies chosen destination: System interacts with the chosen location to update the locations queue, etc.

## View ED Loads (NYI)

![View ED Loads Sequence Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/ViewEDLoads_SD.drawio.png)

TODO: textual description

# Allocation View

UML Deployment Diagram and textual description of chosen deployment technologies (per microservice). Describe and point out evidence that you have successfully deployment skeleton microservice stubs. Team responsibility table showing which team members work on which microservice component

## User Management

![User Management Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/UserManage_DD.png)

#### Description:
This Deployment diagram provides a lower-level view of the deployment architecture for the "User Management" microservice within the Django application. It illustrates how the microservice is hosted on a GitHub deployment server, running on a virtual machine (VM), communicates with an SQLite database, and interacts with other microservices via RESTful APIs.

#### Nodes:
- [GitHub Deployment Server]: The GitHub deployment server responsible for hosting the microservice.
  - **Description:** The server used for hosting and deploying the microservice.
  - **Hardware/Software:** Virtual Machine (VM)
  - **Environment:** GitHub deployment environment

#### Components:
- [User Management Microservice]: The main executable component of the "User Management" microservice.
  - **Description:** The core functionality responsible for managing user-related operations.
  - **Technology/Language:** Compiled Django application
  - **Deployed On:** GitHub Deployment Server

- [Other Microservices]: Represent other microservices that interact with the "User Management" microservice via RESTful APIs.
  - **Description:** External microservices that utilize the "User Management" microservice.
  - **Technology/Language:** Various technologies
  - **Deployed On:** Their respective servers

#### Artifacts:
- [SQLite Database]: The SQLite database used by the "User Management" microservice.
  - **Description:** The database for storing user-related data.
  - **Location:** Local to the GitHub Deployment Server

#### Dependencies:
1. [Deployment Server to User Management Microservice]: Communication between the GitHub Deployment Server and the User Management Microservice.
   - **Description:** This represents the interaction necessary for deploying and running the microservice.
   - **Direction:** Bidirectional

2. [User Management Microservice to SQLite Database]: Communication between the User Management Microservice and the SQLite Database.
   - **Description:** Represents data retrieval and storage operations.
   - **Direction:** Bidirectional

3. [User Management Microservice to Other Microservices]: Communication between the User Management Microservice and other microservices via RESTful APIs.
   - **Description:** RESTful API calls for interactions with other microservices.
   - **Direction:** Bidirectional

#### Communication Paths:
- [HTTP Requests]: Communication path for incoming HTTP requests to the User Management Microservice.
  - **Description:** Represents the interface for external clients to interact with the microservice.
  - **Protocols:** HTTP/HTTPS
  - **Source and Destination:** External clients to User Management Microservice

- [Database Queries]: Communication path for database queries between the User Management Microservice and the SQLite Database.
  - **Description:** Represents the data exchange between the microservice and the database.
  - **Protocols:** SQL queries
  - **Source and Destination:** User Management Microservice to SQLite Database

- [RESTful API Requests]: Communication path for RESTful API requests between the User Management Microservice and other microservices.
  - **Description:** Represents RESTful API calls for interactions with other microservices.
  - **Protocols:** HTTP/HTTPS
  - **Source and Destination:** User Management Microservice to Other Microservices

#### Notes:
- [Note 1]: Ensure that the GitHub Deployment Server is properly configured to host the User Management Microservice.
- [Note 2]: Ensure that the User Management Microservice can establish secure connections with the SQLite Database and other microservices.
- [Note 3]: Monitor and optimize the performance of database queries and RESTful API requests for efficient data retrieval, storage, and inter-microservice communication.

***

## Notifications

![Notifications Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/e38627063bc98119734fe5f2106759b27a75944f/Assets/M2/NotificationServiceAssets/Notifications_DD.drawio.png)

## Deployment Diagram

### Description:
This deployment diagram shows that we're planning on using a docker to host our python scripts and user data.

### Nodes:
- emails.py
  - Links email_notification.py and the User DB together to send emails to the users as they come off of the queue.
- email_notification.py
  - Defines the email notification sent. The text inside and the structure of the email.
- User DB
  - Holds the user objects and the queue that we update as the ED's update their queues.

- [Other Microservices]:
  - Gmail
    - Utilized to send the emails for us through the misterED email account using their platform.

#### Notes:
1. Queue implementation must be closely linked to how it is set up in the ED's.
2. Userdata that is stored must be secured and not tampered with. No excessive data and we must protect user confidentiality where possible.


## Maps Service Deployment

![Maps Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/MapServiceAssets/Map_DD.png)

### Description:
Outlines the MapService Deployment Diagram, which involves deployment of the EDMapService microservice to Google Cloud servers.

### Nodes:
- GitHub CI/CD Machine: A virtual machine managed by GitHub that runs the CI/CD scripts for the Django webapp.
- Google Cloud: A cloud service provider, with built-in management for scaling, APIs, storage, and more.
- EDMap Service App Engine: An environment which the Django application runs on in the Google Cloud servers.

### Components:
- Web Server: The running production version of the EDMapService Django webapp
- User Device: The machine users utilize to connect to the web server via a web browser or the MrED User interface.
- Cloud storage: Storage in the Google Cloud servers that is dedicated for the App Engine's static files, images, Django files, etc.

### Artifacts:
- `app.yaml`: A configuration file used by the Google Cloud App Engine to configure the deployment environment.
- Google Cloud credentials: A secret variable holding the authentification credentials to the accompanying Google Cloud project.

### Dependencies:
1. The Google Cloud CLI depends on `app.yaml` and the Google Cloud credentials variable in order to properly target and set up the desired App Engine.
2. The App Engine depends on Cloud storage for runtime files, and on Google Cloud for resource management and traffic routing.
3. The GitHub CI/CD Machine depends on GitHub management and servers in order to execute the appropriate CLI scripts to activate the Google Cloud deployment.

### Communication Paths:
- GCloud CLI: The GitHub CI/CD Machine utilizes the Google Cloud CLI to invoke an App Engine deployment on their servers of the specified application in the repository.
- HTTPS Request: The user accesses the live web server via secure HTTPS requests on Google Cloud's App Engine. 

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

* **Brendon Waters** - Issue management, explore user management micro-service mock implementation options (Flask, Django), Log-in Sequence Diagram and textual description, scaffold Django user management microservice app, Wiki management.
* **Brendan Wadey** - Notification micro-service C&C, Overall System C&C and its textual description, issues management, update System Description.
* **MacKenzie Larsen** - Implementation of email notification python script and "mock", PatientNotificationSequenceDiagram.drawio.png with textual description.
* **Albert Gorenstein** - Virtual Triage sequence diagram, and description. Notification deployment diagram and description. Notif CC diagram description. Conceptual work in how to properly work with microservices to implement the project.
* **Stephen Neale** - Map Service implementation, Map Service C&C diagram and description, Map Service deployment diagram and description, Real Triage sequence diagram and description.
* **Josh Sheehan** - Map Service implementation. Collection and cleaning of hospital data. Worked in collaboration on the C&C and deployment diagram for EDMapservice, Locate Nearby Solution sequence Diagram. 
* **Robbie Thomlinson** - User Management Component and Sequence Diagrams.