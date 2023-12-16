**Mr. ED Allocation View**

**User Management Deployment Diagram**

_Primary Presentation_

![User Management Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/UserManagementServiceAssets/UserManage_DD.png)

_Element Catalog_

`Virtual machine`: The execution environment where the executable of the system will be run.

`SQL Server`: The environment where the database is being hosted.

`GitHub Server`: The hardware (server) on which the database and service are being hosted. This server is provided by GitHub.

_Variability Guide_

- Change database: Integrate the database changes through an interface in the service code and deploy. Then deploy the new database to the same address.

- Update service: Deploy through the CI/CD pipeline integrated with GitHub.

_Rationale_

This is a simplified deployment strategy that hosts both the service and its database on the same server.  There is more optimized deployment strategies to choose that would provide improve quality attributes.  For example using a hot/warm database, and using caches to lessen server loads.

_Related Views_

**Notifications Deployment Diagram**

_Primary Presentation_

![Notifications Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M2/NotificationServiceAssets/Notifications_DD.drawio.png)

_Element Catalog_

`Web Host Service`: The service which will provided dedicated hosting for our web-based solution.

`Docker`: The base tool which will be used to deploy and run our solution.

`User DB`: The users actively waiting for notifications will be kept within a small database.

`email_notification.py`: The python program which handles the logic of polling ED queue posisitions and determining when to send out the notification.

`send_emails.py`: The python program which handles the actual delivery of email notifications.

_Variability Guide_

- The emails.py program relies on a given "sender" Google email address to send out the email notifications; the exact sender email address is variable.
- email_notification.py assumes a contract with the serviced ED's, such as the logic of their ED queues and the interface used to poll them. These methods are variable due to future scalability to EDs with non-standard queues.

_Rationale_
The Notifications microservice requires little complexity to achieve it's function and satisfy user requirements. As such, it is simply deployed using a web host service with docker, with only two internal programs running it.

_Related Views_


**Maps Service Deployment Diagram**

_Primary Presentation_

![Maps Deployment Diagram](https://github.com/uvic-teach/project-m1-team9/blob/main/Assets/M2/MapServiceAssets/Map_DD.png)

_Element Catalog_

`GitHub CI/CD Machine`: A virtual machine managed by GitHub that runs the CI/CD scripts for the Django webapp.

`Google Cloud`: A cloud service provider, with built-in management for scaling, APIs, storage, and more.

`EDMap Service App Engine`: An environment which the Django application runs on in the Google Cloud servers.

`Web Server`: The running production version of the EDMapService Django webapp

`User Device`: The machine users utilize to connect to the web server via a web browser or the MrED User interface.

`Cloud storage`: Storage in the Google Cloud servers that is dedicated for the App Engine's static files, images, Django files, etc.

`app.yaml`: A configuration file used by the Google Cloud App Engine to configure the deployment environment.

`Google Cloud credentials`: A secret variable holding the authentification credentials to the accompanying Google Cloud project.

_Variability Guide_

- The Google Cloud CLI depends on `app.yaml` and the Google Cloud credentials variable in order to properly target and set up the desired App Engine.
- The App Engine depends on Cloud storage for runtime files, and on Google Cloud for resource management and traffic routing.
- The GitHub CI/CD Machine depends on GitHub management and servers in order to execute the appropriate CLI scripts to activate the Google Cloud deployment.
- The microservice must be configured to have the deployment machine as an allowed host in the Django project settings.

_Rationale_

The maps service is lightweight, and must be easily maintained and updated. The Django web framework was most suited for this purpose, and the Google Cloud deployment service provides many powerful analytics and availability tools to measure service performance and uptime.

_Related Views_

- [User Management State Model Diagram](https://github.com/uvic-teach/project-m1-team9/blob/dev/Assets/M3/UserManage_SM.drawio.png)

- [Notifications State Model Diagram](https://github.com/uvic-teach/project-m1-team9/blob/cfc8e293b063dd8295d4d2bde133017aa647f617/Assets/M3/Notification_SM.drawio.png)

- [Maps State Model Diagram](https://github.com/uvic-teach/project-m1-team9/assets/145617503/7542ff4a-5b11-499a-9139-a1cadae2589a)