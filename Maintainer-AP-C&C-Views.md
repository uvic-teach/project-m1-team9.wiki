

**User Management Component & Connector Diagram View**

_Primary presentation_

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/UserManagementServiceAssets/UserManage_CC.drawio.png)

_Element catalog_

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

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/NotificationServiceAssets/Notification_CC.png)

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***

**Maps Component & Connector Diagram View**

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/MapServiceAssets/Map_CC.png)

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***

**User Management Activity Diagram View**

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/UserManage_AFD.drawio.png)

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***

**Notifications Activity Diagram View**

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/Notification_AFD.drawio.png)

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***

**Maps Activity Diagram View**

![User Manage CC Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/Maps_AFD.png)

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_


***

**User Management Sequence Diagram View**

![User Manage CC Diagram]()

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***

**Notifications Sequence Diagram View**

![User Manage CC Diagram]()

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***

**Maps Sequence Diagram View**

![User Manage CC Diagram]()

_Primary presentation_

_Element catalog_

_Variability guide_

_Rationale_

_Related Views_

***