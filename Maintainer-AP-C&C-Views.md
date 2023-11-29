

**User Management Component & Connector Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/UserManagementServiceAssets/UserManage_CC.drawio.png)

_Element catalogue_

`UserController` controls requests to the entire user management service. The controller will direct requests to the correct handler.

`UserService` is an intermediary between the controller, and the database. This component contains logic related to interacting with the database.

`UserRegistration` is a component that isolates just the user registration related logic.  Seperating this portion of the service will make it easier to modify user-related requirements.

`UserRepository` is an interface to the database access.  This makes it so that the `UserService` does not need any understanding of the particular database being used.  The repository can isolate any changes necesary to support a new database.

`Database access` is a dependancy of the user management service.  This dependancy implies that the service must have access to some means of storing and retrieving data.  Access to the database is abstracted through the `UserRepository` component.

_Variability guide_

__Changing user fields__: If the requirements related to user data are changed:

- Registration related changes are isolated to `UserRegistration`
- Database interaction changes are isolated to the `UserRepository` 

__Changing database__:

- Impliment the interface defined by the `UserRepository` component.  The `UserService` does not need to change when the database changes.

_Rationale_

This service was initially planned to be directly responsible for user authentication. This idea was scrapped in favour of attatching an external ID to each user, to associate it with authentication provided by a different service.

Adhering to the microservice architecture, this service does not directly interact with other services in the system. The service is responsible for its own database, wich is provided to the `UserRepository` component.

A controller-service-repository pattern is employed in this architecture.  This is a variant of a layered architecture in which the controller does not know specifics about the service, and the service does not know about the repository.  Additionally, a `UserRegistration` interface is provided to the `UserService`, to further abstract the registration logic, which is most important to this architectures modifiability, testability, and integrability.

_Related views_

***

**Notifications Component & Connector Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/NotificationServiceAssets/Notification_CC.png)

_Element catalogue_

`email_notification.py` is the python component which handles the logic of polling ED queue posisitions and determining when to send out the notification. It provides an interface for other microservices to enrol users into the notification system, accesses an interface given by the ED Load Microservice to determine the position of users within ED triage queues, as well as accesses an interface given by `send_emails.py` to inform said program an email notification is needed.

`send_emails.py` is the component which handles the actual delivery of email notifications. It provides an interface to allow `email_notification.py` to tell it when email notifications are needed, as well as accesses an external interface provided by Google's GMail API.

`Google Email` is the external component which handles the actual delivery of 

`ED Load Microservice` is a component representing the Microservice which would communicate with multiple EDs and their triage queues. It does not appear in much documentation, as we decided it was out-of-scope for milestones 1-4 and could be assumed to work as expected. Here, it provides the interface `email_notification.py` uses to request information regarding the EDs.

_Variability guide_

- Because the ED Load Microservice is out of scope, our actual code implementation involved mocking our expected behaviour and results of the ED Load Microservice component (seen in [mock_queue.py](https://github.com/uvic-teach/project-m1-team9/blob/dev/ED-Notification/mock_queue.py)). As such, the actual logic of the ED Load Microservice is subject to change pending real implementation.

_Rationale_

Notifications are conceptually simple, and so to keep our code simple, we decided upon only two components, while also relying upon an out-of-scope component to further reduce complexity. Using Google's email service is also simple, requiring only a set of information (such as sender email, recipient email, contents, etc) to function.

_Related Views_

***

**Maps Component & Connector Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/MapServiceAssets/Map_CC.png)

_Element catalogue_

`EDMapData`: A python application that parses the bc.gov public database of ED locations for displaying on MapService.

`EDMapView`: A python component in the Django-based webapp responsible for compiling contextual data (such as the interactive map) to build HTML for the webpage.

`EDMapURLHandler`: Another python component in the Django webapp responsible for mapping URL requests to the map service to the interactive map HTML and Javascript.

`Leaflet Map Library`: An open-source Javascript Library capable of rendering interactive mobile-friendly maps with contextual data such as coordinates, field containers, and groupings.

`BC.gov`: A CSV of the official government of British Columbia's public database of ED locations.

_Variability guide_

- The Django based web app EDMapService depends on the EDMapData to retrieve and provide ED coordinates data.
- EDMapData is in the form of a CSV, that gets parsed by the Django web application during runtime.
- The EDMapView component relies on the JavaScript Library Connector to interact with the Leaflet library for map rendering.
- The EDMapService microservice is configured with appropriate routing and settings to handle incoming HTTP requests and serve rendered map responses.
- The EDMapData module is configured to retrieve data from BC.gov's public spreadsheet of ED coordinates.

_Rationale_

Adhering to the micro service design pattern, this service does not directly interact with any other major components in the whole system. As the maps service is independent, it can easily be changed over time to conform to stakeholder needs. 

The micro service employs a "strategy" design pattern in its own implementation. The service must be able to dynamically generate a map for the user out of the four locations supported. Therefore different algorithms can be implemented to generate coordinate data for each location. `get_context_data()` in the Django view class can then use the appropriate algorithm for the given location, and pass in the correct coordinate data to the HTML for map generation.

_Related Views_

- Maps State Model Diagram (found below).

***

**User Management Activity Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/UserManage_AFD.drawio.png)

_Element catalogue_

`User` is an object that represents an entity in the user database table.  A user has fields:

- `id` a unique key associated with each user.
- `phn` (public health number), an identifier that associates the user with their healthcare data.
- `email` the users email address.
- `name` the users first and last names.
- `birth_date` the users date of birth.
- `joined_date` the date the user was created in the database.
- `auth_token` an identifier that asscotiates the user with an authenticated user in a 3rd party authentication service.

`Request recieved`: A signal that represents a REST API request has been recieved, and the process of responding to the request can begin.

_Context diagram_

_Variability guide_

- Database: The location that users are inserted and retrieved from can be changed by redefining the `Query user` and `Retrieve user` activities.  Programatically this means fulfilling an interface with a different implimentation.  The activity can be run independtantly of what database is used.

- Exceptions: Exceptions can be handled by any configured exception handler.  When an exception is generated, it is automatically passed to the chosen exception handler, which can coordinate a response to the client.

- Redfining `User`: The user can be redefined so long as the implimentation does not create dependencies to particular user fields that may be removed in the future.

_Rationale_

This view describes the flow of the user management system recieving and responding to a request.  Their are two routes for this request: `Query user`, or `Insert user`.  Either route results in a response after having completed the requested action and acquired necessary data.

_Related Views_

***

**Notifications Activity Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/Notification_AFD.drawio.png)

_Element catalogue_

`Notification Request`: A signal that represents that a request for a notification has sent received from triage on behalf of a user/patient.

`Receive Request`: The triage’s request is received by Mr. Ed.

`Poll Designated ED Queue`:

- `Request ED Status`: Send a request to the ED to determine the estimated queue length for that ED.
- `Estimate Time Remaining`: Determine the amount of time it will take for the user/patient to reach the front of the queue.
- Decision Node: If the estimated time remaining is greater than the travel time for the user/patient to arrive at the ED, return to `Request ED Status`.
- `Send Notification`: An email notification is sent to the user/patient notifying them to begin travelling to the ED.

_Variability guide_

__Queue Length and Position__:  The amount of time polling is controlled by the ED's queue.  The amount of time for the activity to be completed is dependent on the size of the queue when the user/patient enters the queue.  Furthermore, the ED may decide to change the user's/patient's queue position if they determine their are other, higher priority patients.

_Rationale_

The outcome of this activity is the user being sent an email telling them to depart for the ED once a request for a notification has been sent by the triage.  To reach this outcome, the user's position in the ED's queue must be polled to determine the appropriate time for the notification to be sent.

_Related Views_

***

**Maps Activity Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/Maps_AFD.png)

_Element catalogue_

- Gather context: The Django view class function `get_context_data()`, where logic can be implemented to gather relevant data to pass into the service's HTML templates for a specific request.
- Generate `location` map: JavaScript implemented in the service's HTML template to generate a map using the library Leaflet, and the `location` coordinates passed into the template from `get_context_data()`.
- Return HTML Response: If no errors occurred, the generated HTML and location map is sent back to the requester with code 200 (success).
- Gather error data: In the event of an error during the HTML GET request (example: an invalid request URL), the Django application gathers detailed error data for an HTML error response to the requester (detailed error responses can be turned off in Django settings).

_Variability guide_

1. `GET Request`: The user submits a GET request from the Mr Ed user interface with their location data in the URL.
2. The Django application parses the request URL to determine which map to generate.
3. `Gather context`: `get_context_data()` retrieves relevant coordinate data and passes it into the HTML template.
4. `Generate map`: JavaScript in the HTML template generates a map with the given coordinates using the Leaflet library.
5. `Return HTML response`: The HTML is compiled and sent back to the requester.

_Rationale_

Following the Strategy Design pattern, the maps micro service as a separate entity will respond with an appropriate map algorithm to each GET request from other services. Each map will be generated within JavaScript and HTML on the user's client, minimizing service overhead.

Being deployed as a web server on Google Cloud, it can handle many concurrent requests with minimal latency. 

_Related Views_

- Maps State Model Diagram (found below).

***

**User Management State Diagram View**

_Primary presentation_

![image](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/UserManage_SM.drawio.png)

_Element catalogue_

`Routing` is a state where the system is determining which the users request is interpreted and directed to the correct route handler.

`Registering` is a state in which the system is entering a users data into the database.  

`Retrieving` is a state in which the system is querying a user, or multiple users based on given criteria.

`Error handling` is a state in which a predetermined error handler is resolving an error.  This includes determining what information will be returned, and potentially what information should be logged for debugging. 

`Responding` is a state in which the system is preparing, and sending an HTTP response to the client.

_Variability guide_

See variability guide for AFD

_Rationale_

See rationale for AFD

_Related Views_


***

**Notification State Diagram View**

_Primary presentation_

![image](https://github.com/uvic-teach/project-m1-team9/blob/cfc8e293b063dd8295d4d2bde133017aa647f617/Assets/M3/Notification_SM.drawio.png)

_Element catalogue_

`Idle`: The state reached when there are no users/patients in the queue for the ED.

`Polling`: The state when there are users/patients in the queue.  In this state, the ED is constantly polled to update the queue positioning and determine if there are any new users/patients to add to the queue.

`Sending Notification`: The state reached when a user reaches a position in the queue when they should be notified to depart for the ED.


_Variability guide_

__Queue Length and Position__:  The amount of time polling is controlled by the ED's queue.  The amount of time for the activity to be completed is dependent on the size of the queue when the user/patient enters the queue.  Furthermore, the ED may decide to change the user's/patient's queue position if they determine their are other, higher priority patients.

_Rationale_

The outcome of this activity is the user being sent an email telling them to depart for the ED once a request for a notification has been sent by the triage.  To reach this outcome, the user's position in the ED's queue must be polled to determine the appropriate time for the notification to be sent.

_Related Views_

***

**Maps State Diagram View**

_Primary presentation_

![image](https://github.com/uvic-teach/project-m1-team9/assets/145617503/7542ff4a-5b11-499a-9139-a1cadae2589a)

_Element catalogue_

Refer to Maps Component & Connector Diagram above.

_Variability guide_

- Starts: The starting state is in a waiting state.
- The next state is the get request sent in by the user to take it out of the idle state.
- Next state is reading the url to boot up the web interface.
- Then from the url state there are two possible states out of it. 
a) Error state where was unable to read url .
b) successfully read url then proceeds into the state for compiling data.
- The compiling data state is where the four cities are available to compile for the map. 
- Then all on of the four cities is chosen after data is compiled.
- Then Render html response for the chosen area.
- When done with html response, return back to idle/waiting state (start).

_Rationale_

Refer to Maps Activity Flow Diagram above.

_Related Views_

- Maps Component & Connector Diagram (found above).
- Maps Activity Flow Diagram (found above).

***