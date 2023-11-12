# Incremental Construction
Using Github's scrum board found under the Projects tab, we have developed and organized key issues to the development of our service. With Milestone 3 and 4 behaving similarly to sprints, we've split our scrum board between three "views" - one for Maps, User Management, and Notifications, respectively. Each view is configured to only display issue tickets with the corresponding microservice tag.

Generally speaking, Milestone 3 has been dedicated to refinement and proper implementation of features. This has involved mocking required external resources, as well as refining the code to better reflect our goals.

Milestone 4 has been left with issues of overall integration between microservices, the development of mocked microservice "Virtual Triage", and the development of non-essential yet valuable features.

todo: Before submission, report what was achieved in terms of the Milestone 3 goals and which adjustments you had to make to Milestone 4 goals (if any). Be prepared to demo your Milestone 3 result in the lab.

.

**Notifications Incremental Construction**

Planned parts to finish for M3:
- Simple continuous queue implementation.
- User object definition.
- If user has an email we send an email when they pop off the queue.
- (Implement "factory" design pattern)
- (Create mock ED Queue to gives a patients queue position at from the ED's queue)
- (Send patient a notification when they reach the front of the ED's queue)

Planned parts to finish for M4:
- Add additional queues or implement priority queue system.
- Create user objects as needed, based on information from database/User management team
- (Add handling for different priority queues from ED based on triage)

BEFORE SUBMISSION: Achievement report for Milestone 3:
- todo: Report what was achieved in terms of the milestone 3 goals and which adjustments you had to make to milestone 4 goals (if any)
- (Implemented mock ED Queue as stated above.  We had intended to create the queues and run them ourselves, but we instead decided to use the position of the user int he ED's queue)
- (Implemented "factory design pattern)
- (Implemented email service based on patient's position in ED Queue)
- (Instead of implementing different priority queues in our microservice, the queues would belong to the ED and therefore must be mocked instead of implemented)

.

**User Management Incremental Construction**

Planned parts to finish for M3:
- Implement API endpoint to add new user
- Implement API endpoint to update existing user (e.g. nearest/preferred ED)

Planned parts to finish for M4:
- Implement API endpoint authentication with key for each microservice

BEFORE SUBMISSION: Achievement report for Milestone 3:
- todo: Report what was achieved in terms of the milestone 3 goals and which adjustments you had to make to milestone 4 goals (if any)

.

**Maps Incremental Construction**

Planned parts to finish for M3:
- todo

Planned parts to finish for M4:
- todo

BEFORE SUBMISSION: Achievement report for Milestone 3:
- todo: Report what was achieved in terms of the milestone 3 goals and which adjustments you had to make to milestone 4 goals (if any)

***

# Architecture Tactics - Availability

todo: (1) include your check list, (2) the architecture tactic you selected, (3) how this tactic is manifested in your design, and (4) and how you plan to test whether your quality attribute objective will be met.

**Notifications Architecture Tactics**

**User Management Architecture Tactics**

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

todo: link image

Description:
- todo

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

todo: Update path after merge with dev or main branch

Description: todo

Actions:
- todo

Flow:
- todo

.

**User Management Activity Flow Diagram**

todo: Update path after merge with dev or main branch

![User Management AFD](https://github.com/uvic-teach/project-m1-team9/blob/usermanagement/Assets/UserManage_AFD.drawio.png)

Description:

Actions:
- Request recieved: A request recieved through REST API
- Register user: Register a user object in the database
- Query user: Query user database by given criteria, for requested attributes
- Invalid request: Initialize error handling
- Error handling: Determine the error, formulate an appropriate response for the requester
- Respond: Format the result of the activity as an HTTP response. Return this to the requester.

Flow:
1. The activity is initialized when a request signal is recieved.  This request is recieved through a REST API.
2. The request is routed into one of two flows: user registration or user querying.
3. In the case of user registration, a user object is sent to the user registration component.
4. In the case of user querying, the query is sent to the user querying componenent. Upon a succssfuly query, the user object is passed to the response proccess.
5. If an error is encountered during either proccess, the invalid response proccess begins, and the error is appropriately handled and structured for a response.
6. The proccess will always end with a response being formatted and sent to the requester.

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
* **Brendan Wadey** - Notification AF and SM diagrams, scrum board management, wiki management
* **MacKenzie Larsen** - Notification dev lead, issue management
* **Albert Gorenstein** - Notification dev, issue management
* **Stephen Neale** - Maps development, maps CI/CD development, scrum board management, maps activity diagram, maps design pattern writeup/implementation
* **Josh Sheehan** - Maps development, Map state model diagram, map architecture tactics 
* **Robbie Thomlinson** - User management dev 