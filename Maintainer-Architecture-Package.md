# Maintainer Architecture Package

Team 9

Software Architecture Document (SAD)

Content Owners: Brendon Waters, Robbie Thomlinson, Albert Gorenstein, Brendan Wadey, Josh Sheehan, Mac Larsen, Stephen Neale

## Documentation Roadmap and Overview

TODO

## Architecture Background

TODO: Complete sections for skeleton and then fill out details.

## Module Views

TODO

## C&C Views

TODO

### User Management Component View

#### Primary presentation

#### Element catalog

`UserController` controls requests to the entire user management service. The controller will direct requests to the correct handler.

`UserService` is an intermediary between the controller, and the database. This component contains logic related to interacting with the database.

`UserRegistration` is a component that isolates just the user registration related logic.  Seperating this portion of the service will make it easier to modify user-related requirements.

`UserRepository` is an interface to the database access.  This makes it so that the `UserService` does not need any understanding of the particular database being used.  The repository can isolate any changes necesary to support a new database.

`Database access` is a dependancy of the user management service.  This dependancy implies that the service must have access to some means of storing and retrieving data.  Access to the database is abstracted through the `UserRepository` component.

#### Context diagram

#### Variability guide

__Changing user fields__: If the requirements related to user data are changed:

- Registration related changes are isolated to `UserRegistration`
- Database interaction changes are isolated to the `UserRepository` 

__Changing database__:

- Impliment the interface defined by the `UserRepository` component.  The `UserService` does not need to change when the database changes.

#### Rationale

This service was initially planned to be directly responsible for user authentication. This idea was scrapped in favour of attatching an external ID to each user, to associate it with authentication provided by a different service.

Adhering to the microservice architecture, this service does not directly interact with other services in the system. The service is responsible for its own database, wich is provided to the `UserRepository` component.

A controller-service-repository pattern is employed in this architecture.  This is a variant of a layered architecture in which the controller does not know specifics about the service, and the service does not know about the repository.  Additionally, a `UserRegistration` interface is provided to the `UserService`, to further abstract the registration logic, which is most important to this architectures modifiability, testability, and integrability.

#### Related views

## Allocation Views

TODO
### User Management Deployment View
#### Primary presentation

#### Element catalog

__Virtual machine__: The execution environment where the executable of the system will be run.

__SQL Server__: The environment where the database is being hosted.

__GitHub Server__: The hardware (server) on which the database and service are being hosted. This server is provided by GitHub.

#### Context diagram

#### Variability guide

__Change database__: Integrate the database changes through an interface in the service code and deploy. Then deploy the new database to the same address.

__Update service__: Deploy through the CI/CD pipeline integrated with GitHub.

#### Rationale

This is a simplified deployment strategy that hosts both the service and its database on the same server.  There is more optimized deployment strategies to choose that would provide improve quality attributes.  For example using a hot/warm database, and using caches to lessen server loads.

#### Related views

### User Management Activity View

#### Primary presentation

#### Element catalog

`User` is an object that represents an entity in the user database table.  A user has fields:

- `id` a unique key associated with each user.
- `phn` (public health number), an identifier that associates the user with their healthcare data.
- `email` the users email address.
- `name` the users first and last names.
- `birth_date` the users date of birth.
- `joined_date` the date the user was created in the database.
- `auth_token` an identifier that asscotiates the user with an authenticated user in a 3rd party authentication service.

`Request recieved`: A signal that represents a REST API request has been recieved, and the process of responding to the request can begin.

#### Context diagram

#### Variability guide

__Database__: The location that users are inserted and retrieved from can be changed by redefining the `Query user` and `Retrieve user` activities.  Programatically this means fulfilling an interface with a different implimentation.  The activity can be run independtantly of what database is used.

__Exceptions__: Exceptions can be handled by any configured exception handler.  When an exception is generated, it is automatically passed to the chosen exception handler, which can coordinate a response to the client.

__Redfining__ `User`: The user can be redefined so long as the implimentation does not create dependencies to particular user fields that may be removed in the future.

#### Rationale

This view describes the flow of the user management system recieving and responding to a request.  Their are two routes for this request: `Query user`, or `Insert user`.  Either route results in a response after having completed the requested action and acquired necessary data.

#### Related views

### User Management State View

#### Primary presentation

#### Element catalog

`Routing` is a state where the system is determining which the users request is interpreted and directed to the correct route handler.

`Registering` is a state in which the system is entering a users data into the database.  

`Retrieving` is a state in which the system is querying a user, or multiple users based on given criteria.

`Error handling` is a state in which a predetermined error handler is resolving an error.  This includes determining what information will be returned, and potentially what information should be logged for debugging. 

`Responding` is a state in which the system is preparing, and sending an HTTP response to the client.

#### Context diagram

#### Variability guide

See variability guide for AFD

#### Rationale

See rationale for AFD

#### Related views

## Mapping Between Views

TODO

## Glossary and Acronyms

