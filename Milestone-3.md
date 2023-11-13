# Incremental Construction
Using Github's scrum board found under the Projects tab, we have developed and organized key issues to the development of our service. With Milestone 3 and 4 behaving similarly to sprints, we've split our scrum board between three "views" - one for Maps, User Management, and Notifications, respectively. Each view is configured to only display issue tickets with the corresponding microservice tag.

Generally speaking, Milestone 3 has been dedicated to refinement and proper implementation of features. This has involved mocking required external resources, as well as refining the code to better reflect our goals.

Milestone 4 has been left with issues of overall integration between microservices, the development of mocked microservice "Virtual Triage", and the development of non-essential yet valuable features.

.

**Notifications Incremental Construction**

Planned parts to finish for M3:
- Simple continuous queue implementation.
- User object definition.
- If user has an email we send an email when they pop off the queue.

Planned parts to finish for M4:
- Add additional queues or implement priority queue system.
- Create user objects as needed, based on information from database/User management team (factory design pattern?)

Achievement report for Milestone 3:
- We created a simple continuous queue, in mock_queue.py, using a to be treated list (TBTL) and a queue. The TBTL is for patients who are at the top of the queue and are ready to be treated as they show up to the ED, so that's where we keep patients until they are sent notifications. After a patient is sent a notification, we then "kick" them from the TBTL, freeing up space and allowing us to bring in a new patient from the queue into the TBTL. 
- The user object definition was completed for this milestone. We had an idea of what a user should be, but we didn't get around to actually creating a user class, and instead used a dictionary to define our users. Dictionaries are still powerful tools and will allow us a lot of the functionality we're looking for from a user class. The issue however, is that dictionaries are not as secure, lack defined structure, lack maintainibility, and over all are just not as good of an idea to use long term. For milestone 4 we've now added a user class creation goal to actually define and implement a class object and store those user class objects in our system instead of dictionaries.
- Brendan linked the email_service.py file with mock_queue.py and implemented functionality where the queue would put users into the TBTL list, and the email_service.py component could request information on if a specific name was listed in the TBTL list. If it was it would send a notification. For milestone4, we could have two way communication implemented, however at the moment we just check on the queue over an interval of time for updates. If the user doesn't have an email, the email_service.py throws an error, that we aren't handling yet, which was an oversight we didn't catch until late into our implementation. We will fix that for m4 and potentially add a more modular structure where we decouple our email service from our monitoring functionality.

.

**User Management Incremental Construction**

Planned parts to finish for M3:
- Implement API endpoint to add new user
- Implement API endpoint to update existing user (e.g. nearest/preferred ED)

Planned parts to finish for M4:
- Implement API endpoint authentication with key for each microservice

**Achievement Report M3 & Status Report for M4**

We successfully implemented the new endpoints for adding a new user, and for updating an existing user.

This did not result in any changes to progressing on M4 Goals.

**Maps Incremental Construction**

Planned parts to finish for M3:
- A Django webpage with logic to parse ED coordinate spreadsheets.
- Proof of concept passing coordinate data as a list from Python into HTML/JS.
- A basic interactive map displaying the downtown Victoria area.
- CI tests and CD automation of the webpage to Google Cloud.

Planned parts to finish for M4:
- Using the design strategy of M3, implement logic to change the maps starting location based on the URL-provided data.
- Add markers on the map for each of the parsed ED coordinates.
- Mock a current ED load parameter to be displayed on each of the markers.

BEFORE SUBMISSION: Achievement report for Milestone 3:
- We created a python script to scrape ED location data off of BC.gov into a CSV, which gets parsed by the Django web page for ED coordinate data. 
- Implemented logic to pass the parsed coordinate data into Django's HTML template for printing, as well as the JS scripts for data manipulation and marker placement for the map.
- Utilized the Leaflet library to embed an interactive map over the downtown Victoria area, with a single example marker and message. 
- CI tests were created to ensure basic service stability.
- CD workflows were also implemented to automatically deploy finalized pushes to `main` to a Google Cloud app engine environment.

***

# Architecture Tactics - Availability

**Notifications Architecture Tactics**

*Notification Availiablity Check List:*

- **Allocation of Responsibility**:
- Which units need to be highly availiable?: Sending notifications, notification service. If a patient is supposed to go to the ED, and they are waiting on us to tell them when to go, we must **always** tell them to go if a system failure occurs.
- Who detects/repairs/prevents failures?: email_service.py
- **Coordination Model**:
- Who coordinates work under faulty conditions?: Lost connections: email_service.py
- Who establishes repairs?: email_service.py will try to reconnect to lost ED_queue connections.
- **Data Model**:
- What data needs to be availiable?: Users contact information, queue status/logs.
- What failures might arise from data unavailability/incorrectness?: Unreceived notifications, premature sending of notifications.
- Can faulty data be ignored/cahced/recovered?: No/yes/yes
- **Mapping Among Elements**:
- Which artifacts my produce faults?: System architecture, test plans
- Can we reconfigure artifacts?: Yes
- How quickly?: Quickly, our microservice is pretty flat at the moment, we could reconfigure the architecture without too much effort.
- **Resource Management**:
- What resources need to be available?: Internet, phone services, gmail/google email service.
- Can we predict unavailability: No, unfortunately. Unless the companies providing it tell us ahead of time, no.
- **Binding Time**:
- Does our availability plan work for all future variations to choose from?: I think so.
- **Choice of Technology**:
- Is our choice of programming language potentially adding faults?: I don't believe so. Python has robust memory management and we're likely not going to run into memory leaks or other potential availability issues because of it. Python has tons of librarys and plug-ins that we could use to potentially cover for each other in the case that one becomes faulty or stops being supported, so I believe it's a good choice.

Selected Architecture Tactics
- Exception detection/handling
- Self test
- Monitor

How Chosen Tactics were Manifested in Design
- Exception detection/handling: In multiple areas of the ED_list class in mock_queue.py, we've implemented code to handle exceptions in the case of faulty data, such as an incorrect key, not being handed the correct data, etc.
- Self test: In mock_queue.py, we have a test() function at the bottom featuring code that could be ran and verified to test basic functiontionality which could be ran incrementally on a seperate thread to ensure the system is able to perform all of it's basic functions over time.
- Monitor: We have our two components, mock_queue.py, and email_notification.py communicating with each other where the email_notification.py file pings the mock_queue.py, and we implemented this such that if the communication were to fail, we'd be able to tell immediately.

The Plan to test if your QA objective will be met
- Our QA objective is that we can still send notifications, even if the connection is lost between the ED and our notificaiton microservice. We plan to test this by force closing the mock_queue connection and seeing if our email_service still sends out the notifications.
- Another QA objective would be to be able to shut down or disconnect the mock_queue.py and be able to restore it to a previous state. We would test this by checking the status before shutdown, and then rebooting it, and seeing if the two match.


***

**User Management Architecture Tactics**

This section provides an overview of the architecture tactics applied in the User Management microservice, focusing on high availability, efficient resource management, and seamless integration with other services.

*Tactics and Implementations:*

**Allocation of Responsibility**

- Functionality: Handles user authentication, data persistence, and API interactions.
- Implementation: Clear separation of concerns within the service components.

**Coordination Model**

- Interaction: Coordinates with Maps and Notifications via RESTful APIs.
- Method: Utilizes asynchronous communication for enhanced performance.

**Data Model**

- Structure: Employs a relational database model for structured and efficient data management.
- Integrity: Ensures data integrity and supports efficient query operations.

**Mapping Among Elements**

- API Design: Ensures consistent mapping between service endpoints and database operations.
- User Interface: Provides a consistent and intuitive API for external clients.

**Binding Time Decisions**

- Flexibility: Defers specific details like resource allocation for adaptability.
- Configuration: Supports changes without significant code adjustments.


**How the chosen tactics were manifested in design:**

The architecture tactics chosen for the User Management microservice aim to ensure robustness, efficiency, and adaptability, aligning with our project's high standards. A majority of these architecture tactics are inherent to our development platform - Django.

---

**Maps Architecture Tactics**

Selected Architecture Tactics
- Management of Resources 

How Chosen Tactics were Manifested in Design
- Resource Allocation Policies: The map systems are focused on efficient allocation of the resources needed to run the map service
- Resource monitoring: Monitor the programs resource usage and resource efficientcies 

The Plan to test if your QA objective will be met
- Our QA objection is to have a response Latency of under 5 seconds 
- The plan to test our QA objective is to use the google tool "google cloud App engine Monitoring" to see every the response latencies.  
![image](https://github.com/uvic-teach/project-m1-team9/assets/145617503/80e3abfd-8020-4639-bcd2-e0533ade8e48)
- Image of the Google cloud App Engine Monitoring a response latency and where other metrics will be taken to test  

***

# Design Patterns

**Notifications Design Pattern**

todo: explain pattern, give rationale for choice, and describe implementation.

The pattern implemented in the notification miscroservice is the Factory design pattern.  The idea here is that it is possible that different kinds of notifications could be sent via email in the future, so the parameters of the email, including text body, subject, and recipient are passed into the factory, and the function is created.  This is a simple and useful design pattern which made it a smart choice, especially as it allows for new notification types in the future.

.

**User Management Design Pattern**

*Overview of the Active Record Pattern:*
- **Integration of Data and Behavior**: This pattern merges database operations and business logic into a single entity, simplifying data management.
- **Ease of Data Operations**: It enables us to handle Create, Read, Update, and Delete (CRUD) operations more efficiently, reducing the need for complex SQL queries.
- **Adopted in ORM Frameworks**: This approach is particularly effective in Object-Relational Mapping (ORM) systems like Django, which we are using for our project.

*Application in our CustomUser Model:*
1. **CustomUser Model as a Database Representation**:
   - Our `CustomUser` model in Django represents a table in our database, where each instance corresponds to a user's record.
   - This model includes unique attributes, such as Personal Health Number (PHN), name, date of birth, address, and email.

2. **Retaining User Information from the Provincial Medical System**:
   - We do not validate the PHN or other user information internally. Instead, we rely on the provincial medical system's authentication API.
   - Each time a user accesses our system, we update their information based on the latest data provided by the provincial medical system.

3. **User Data Management via Django ORM**:
   - When a user registers with their PHN through the provincial system, we create and store their data in our system using Django's ORM, which simplifies database interactions.

4. **API Endpoints for User Information**:
   - We have developed API endpoints that allow for the creation of new users and the retrieval of existing user information.
   - These endpoints enable other teams, such as Maps and Notifications, to access required user data like email or location.

5. **Future Goal: Enhanced Session and State Management**:
   - As a potential future enhancement, we aim to improve how our application manages user sessions and states. This would involve keeping track of logged-in users more effectively, potentially allowing for more personalized and secure user experiences.



By using the Active Record Pattern in our Django-based project, we're ensuring efficient and streamlined user data management. This methodology aligns with modern web development best practices and supports our commitment to maintaining a robust and maintainable application infrastructure.

---
**Maps Architecture Tactics**

Selected Architecture Tactics
- Management of Resources 

How Chosen Tactics were Manifested in Design
- Resource Allocation Policies: The map systems are focused on efficient allocation of the resources needed to run the map service
- Resource monitoring: Monitor the programs resource usage and resource efficiencies. 

The Plan to test if your QA objective will be met
- Our QA objective is to have a response latency of under 5 seconds to the micro-service. 
- The plan to test our QA objective is to use the google tool "google cloud App engine Monitoring" to see every request response latency.  
![image](https://github.com/uvic-teach/project-m1-team9/assets/145617503/80e3abfd-8020-4639-bcd2-e0533ade8e48)
- Image of the Google cloud App Engine Monitoring a response latency and where other metrics will also be observed.  

***

# Design Patterns

**Notifications Design Pattern**

The pattern implemented in the notification miscroservice is the Factory design pattern.  The idea here is that it is possible that different kinds of notifications could be sent via email in the future, so the parameters of the email, including text body, subject, and recipient are passed into the factory, and the function is created.  This is a simple and useful design pattern which made it a smart choice, especially as it allows for new notification types in the future.

.

**User Management Design Pattern**

todo: explain pattern, give rationale for choice, and describe implementation.

.

**Maps Design Pattern**

The most appropriate design pattern for the Maps web app would be the Strategy Pattern. The service must be able to dynamically generate a map for the user out of the four locations supported. Therefore I find it appropriate to employ different algorithms to generate coordinate data for each location. `get_context_data()` in the Django view class can then use the appropriate algorithm for the given location, and pass in the correct coordinate data to the HTML for map generation.

Below is our planned approach to incorporating the Strategy Plan in our web app:

1. Define the Strategy Interface:
We can make an abstract interface that declares the method needed for generating coordinate data. This could be something like `LocationStrategy` with a method `generateCoordinates()`.

2. Implement Concrete Strategies:
Then we can implement concrete strategy classes for each of the supported locations (Victoria, Sydney, Vancouver, Nanaimo). Each class will implement the `LocationStrategy` interface and provide its own algorithm for generating coordinate data.

3. Context Class:
In the main view class, we have `get_context_data()` which we can use to determine which location the user has selected.
Inside this, we can make a member variable to hold the current strategy (e.g., `location_strategy`).
Depending on the selected location, set the appropriate concrete strategy (e.g., if the user selects Victoria, set `location_strategy` to an instance of `VictoriaLocationStrategy`).

4. Generate Map:
When the map needs to be generated, we then call the `generateCoordinates()` method on the `location_strategy`, set this in the view context. This will use the algorithm specific to the chosen location to get the coordinate data.

Here is a basic mockup of the strategy in EDMap's `views.py`:

```
# Define the Strategy Interface
class LocationStrategy:
    def generateCoordinates(self):
        pass

# Implement Concrete Strategies
class VictoriaLocationStrategy(LocationStrategy):
    def generateCoordinates(self):
        return (48.4284, -123.3656)

class SydneyLocationStrategy(LocationStrategy):
    def generateCoordinates(self):
        return (-33.8688, 151.2093)

# Context Class (Django View)
class MapView:
    def set_location_strategy(self, location):
        if location == 'Victoria':
            self.location_strategy = VictoriaLocationStrategy()
        elif location == 'Sydney':
            self.location_strategy = SydneyLocationStrategy()

    def get_context_data(self, location):
        self.set_location_strategy(location)
        coordinates = self.location_strategy.generateCoordinates()
        return {'coordinates': coordinates}
```

***

# State Models

**Notifications State Model Diagram**

![image](https://github.com/uvic-teach/project-m1-team9/blob/cfc8e293b063dd8295d4d2bde133017aa647f617/Assets/M3/Notification_SM.drawio.png)

Description:
- The Notifications State Machine is a perpetual one, where once it is deployed exists continually.
- The Idle state is reached whenever the list of patients awaiting a MISTER ED notification is empty. It's only transition is when a user (or multiple users) are added to the notification system.
- The Polling state goes through all patients awaiting a notification. Notably, the self-transition is NOT an internal one, as when a new user is added, it is important to reset polling in order to update the polling list with new users.
- The Sending Notification state is entered when a poll returns a user which needs a notification, i.e. their remaining queue time is less then their transit time + a safety buffer. This state quickly sends out the email notification, then transitions back to Polling.

.

**User Management State Model Diagram**

TODO: Update image path after commit to dev/main

![image](https://github.com/uvic-teach/project-m1-team9/blob/usermanagement/Assets/UserManage_SM.drawio.png)

Description:
- The service is initiated when a request is recieved. Requests are recieved through a REST API.
- Requests are routed into one of two different request handlers: user registration or user information retrieval.
- In either request handler, the service will perform SQL queries to accomplish the requests need.
- If an error is encountered during either proccess, an error handler will complete the proccess and return related information to the requester.
- Upon successful completion, a response is constructed and returned to the requester.

.

**Maps State Model Diagram**

![image](https://github.com/uvic-teach/project-m1-team9/assets/145617503/7542ff4a-5b11-499a-9139-a1cadae2589a)

Description:
- Starts: The starting state is in a waiting state
- The next state is the get request sent in by the user to take it out of the idle state
- Next state is reading the url to boot up the web interface
- Then from the url state there are two possible states out of it. 
a) Error state where was unable to read url 
b) successfully read url then proceeds into the state for compiling data
- The compiling data state is where the four cities are available to compile for the map. 
- then all on of the four cities is chosen after data is compiled.
- Then Render html response for the chosen area
- when done with html response back to idle/waiting state (start)

***

# Activity Model
todo: include the Activity Diagrams. Please add a textual explanation (not just the diagram).

**Notifications Activity Flow Diagram**

![Notifications Activity Flow Diagram](https://github.com/uvic-teach/project-m1-team9/blob/cfc8e293b063dd8295d4d2bde133017aa647f617/Assets/M3/Notification_AFD.drawio.png)

Description:

Actions:
- Notification Request: a signal sent by the Virtual Triage microservice, indicating a new user needs a notification.
- Receive Request: Action related to logic in handling the request signal.
- Poll Designated ED's queue: An encompassing action which polls the ED related to the notification
- Request ED Status: Request signal sent to external ED system.
- Estimate Remaining Time: Depending on implementation, determines how long the user has to wait.
- Send Notification: Via GMail API, sends notification to target patient.

Flow:
1. A signal is sent by Virtual Triage, starting a copy of the AFD for the associated user.
2. The request is Received, information is packaged according to implementation logic.
3. The system sends a request to the associated ED for the status of the patient within their Queue.
4. Based on their response, the Remaining Time is estimated.
5. In the event the remaining wait time is larger then their transit time, the flow loops back to step 3.
6 In the event the remaining time is less than or equal to their transit time, the Send Notification activity runs, sending the notification email.

.

**User Management Activity Flow Diagram**

todo: Update path after merge with dev or main branch

![User Management AFD](https://github.com/uvic-teach/project-m1-team9/blob/usermanagement/Assets/UserManage_AFD.drawio.png)

Description:

Actions:
- Request received: A request received through REST API
- Register user: Register a user object in the database
- Query user: Query user database by given criteria, for requested attributes
- Invalid request: Initialize error handling
- Error handling: Determine the error, formulate an appropriate response for the requester
- Respond: Format the result of the activity as an HTTP response. Return this to the requester.

Flow:
1. The activity is initialized when a request signal is received.  This request is received through a REST API.
2. The request is routed into one of two flows: user registration or user querying.
3. In the case of user registration, a user object is sent to the user registration component.
4. In the case of user querying, the query is sent to the user querying component. Upon a successful query, the user object is passed to the response process.
5. If an error is encountered during either process, the invalid response process begins, and the error is appropriately handled and structured for a response.
6. The process will always end with a response being formatted and sent to the requester.

.

**Maps Activity Flow Diagram**

![Maps AFD](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/Maps_AFD.png)

Description

Actions:

- Gather context: The Django view class function `get_context_data()`, where logic can be implemented to gather relevant data to pass into the service's HTML templates for a specific request.
- Generate `location` map: JavaScript implemented in the service's HTML template to generate a map using the library Leaflet, and the `location` coordinates passed into the template from `get_context_data()`.
- Return HTML Response: If no errors occurred, the generated HTML and location map is sent back to the requester with code 200 (success).
- Gather error data: In the event of an error during the HTML GET request (example: an invalid request URL), the Django application gathers detailed error data for an HTML error response to the requester (detailed error responses can be turned off in Django settings).

Flow:

1. `GET Request`: The user submits a GET request from the Mr Ed user interface with their location data in the URL.
2. The Django application parses the request URL to determine which map to generate.
3. `Gather context`: `get_context_data()` retrieves relevant coordinate data and passes it into the HTML template.
4. `Generate map`: JavaScript in the HTML template generates a map with the given coordinates using the Leaflet library.
5. `Return HTML response`: The HTML is compiled and sent back to the requester.

***

# Contributions

* **Brendon Waters** - Scrum board management, issue management, wiki management, user management dev
* **Brendan Wadey** - Notification AF and SM diagrams & description, Notification dev, scrum board management, wiki management
* **MacKenzie Larsen** - Notification dev, issue management, design patterns
* **Albert Gorenstein** - Notification dev, issue management, wiki (notif availability, inc.const.), mock_queue.py classes and simple main
* **Stephen Neale** - Maps development, maps CI/CD development, scrum board management, maps activity diagram, maps design pattern writeup/implementation
* **Josh Sheehan** - Maps development, Map state model diagram, map architecture tactics 
* **Robbie Thomlinson** - User management dev 