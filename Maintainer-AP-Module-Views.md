**Mr. ED Module View**

_Primary Presentation_

![Use Case Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M1/UseCaseDiagram.drawio.png)

_Element Catalog_

`Patient` is the main end user/consumer of the Mr. ED service, accessing it through their registered account with a device over the internet. Using the Mr. ED service, they can achieve certain use cases according to the primary presentation.

`Map Service` is a microservice designed to display a map of nearby Emergency Departments based on the user's location. Automatically integrated via workflows and deployed to Google Cloud.

`BC Health Database` is the 3rd party health records database established and maintained by the governing entity of British Columbia. User accounts on Mr. ED are matched against their records for validity.

`GP Clinic` is short for General Practice Clinic. These medical clinics are capable of performing in-person triages, as well as prescribing medication for low-severity patients. Also included in some GP Clinics are Emergency Departments or ED's, which take responsibilty for high risk or severity patients.

`Medical Hotline` represents a possible phone-in service to undergo virtual triages, and/or prescribe medication for low-severity patients to ease the load on GP Clinics.

_Variability Guide_

`BC Health Database` could be identified and parsed or requested from in order to perform verification when a user makes a new account or logs into an existing one.

`View current ED Load` requires the Map Service to repeatedly poll a load value from Emergency Departments. Each participating ED would have to support this by implementing an interface of their own to poll from.

`Locate Nearby Solution` is currently parametarized by four different locations: Victoria, Sydney, Nanaimo, and Vancouver. Dynamic location data could be implemented for more robust user location support.

_Rationale_

Refer to [textual descriptions](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M1/UseCases.md) of the Use Cases.

_Related Views_

- [Maps Activity Flow Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/Maps_AFD.png)

- [User Management Activity Flow Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/UserManage_AFD.drawio.png)

- [Notifications Activity Flow Diagram](https://github.com/uvic-teach/project-m1-team9/blob/cfc8e293b063dd8295d4d2bde133017aa647f617/Assets/M3/Notification_AFD.drawio.png)