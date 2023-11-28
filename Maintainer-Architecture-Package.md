# Maintainer Architecture Package

Team 9

Software Architecture Document (SAD)

Content Owners: Brendon Waters, Robbie Thomlinson, Albert Gorenstein, Brendan Wadey, Josh Sheehan, Mac Larsen, Stephen Neale

## Documentation Roadmap and Overview

TODO

## Architecture Background

TODO: Complete sections for skeleton and then fill out details.

#### System Overview

TODO: This section describes the general function and purpose for the system or subsystem whose architecture is described in this SAD.  

The mister ED system started as a project topic provided to us by the assignment description of milestone 1. The following is the initial project description provided.  

> **Medical Information System To Enhance Resources for Emergency Departments - Mister Ed**  
*Emergency Departments (EDs) are often crowded and overloaded. The Mister Ed system will be designed to help with this situation. People who feel that they need to visit an ED will be able to use Mister Ed to understand the current load of EDs in their area. They will be able to register virtually and undergo a "virtual triage" to determine whether they really should visit the ER or potentially follow another course of action, like go to a regular primary care clinic (GP), take over the counter medication, or contact the nurse/clinician hotline over the phone or Internet. Patients who can safely be triaged virtually but still need to visit the ED can wait from the comfort of their home and will be notified to come in when it is time to see them. Patients who need to be triaged in person are asked to attend in person but can then return to their home until it is time to see them.*  

[Here](https://github.com/uvic-teach/project-m1-team9/wiki/Milestone-1#system-description) is our system description from Milestone 1, created based on our understanding of the above project description. The following is an expanded and edited version of the Milestone 1 system description to incorportate more details of our system as it has developed conceptually over time.

    Mr. ED (Emergency Department) is a web-based application that lowers friction for eligible citizens to seek medical care and to decrease impact on the medical system by allowing individuals seeking medical care to be triaged virtually, locate ED's and view their current capacity, locate other medical services, and reduce ED waiting room congestion by enabling triaged patients to wait outside of the ED itself and notifying them to arrive as care is availiable.
    
    Users of the system are already registered for medical care in the Province of British Columbia and can log-in with their Personal Health Number in order to undergo virtual triage. Mr. ED utilizes a brief questionnaire, referred to as virtual triage, in order to determine the severity of their medical issue after which the Mr. ED system will recommend different treatment options and information based on the results. The system's provided information include capacity of ED's in their area, locations of recommended treatment options, and contact information of medical services based on identified need. If the user is successfully virtually triaged, the system will be able to put them into a prioity queue implemented by the ED as if they had been triaged in person at the ED, and given the option to receive notifications for when they are ready to be treated by the ED, allowing them to do other things and freeing up the waiting room of the ED.
    
    The system will allow users to update personal information, such as contact information, address, preferred ED to be sent to, etc., as well as verifying that information as services are provided to ensure data integrity and fault prevention.

___

**Context**

TODO: This section describes the goals and major contextual factors for the software architecture. The section includes a description of the role software architecture plays in the life cycle, the relationship to system engineering results and artifacts, and any other relevant factors.  

The goals of the software architecture are to implement the Mr.ED system as described above and to do so in a manner that is cognizant of the fact that this system is dealing with the medical system of British Columbia. The importance of the health care system for the citizens and workers of British Colubia cannot be understated and is integral to the architecture of the system. With an understanding of the importance of implementing the system correctly, and severity of the consequences of failing to do so, it is clear that the software architecture is integral to the development and maintainability of the system. Without clear documentation, clear goals, and maintainability in mind, the system might fail to meet the standards of care of the province, and possibly risk causing harm to people who use our system, or have become dependant on our system to access essential medical services.

___

**Driving Requirements**

TODO: This section lists the functional requirements quality attributes and design constraints. It may point to a separate requirements document.

*Functional Requirements*

**Virtual Triage:** The system must be able to conduct a virtual triage process using a questionnaire to assess the severity of a patient's medical condition.

**ED Capacity Information:** It should provide real-time information about the capacity and waiting times of Emergency Departments in the user's area.

**Virtual Queue Management:** The system needs to manage a virtual waiting queue for patients, allowing them to wait at home until they are called for their turn.

**User Registration and Authentication:** Users must be able to register and authenticate using their Personal Health Number (PHN).

**Treatment Recommendations:** Based on the virtual triage, the system should offer recommendations for appropriate courses of action (e.g., visiting an ED, consulting a GP, etc.).

**Notification System:** There should be a mechanism to notify patients about their queue status and when they should head to the ED.

**Data Privacy and Security:** The system must ensure the confidentiality and integrity of user data, especially because it handles sensitive medical information.

**User Profile Management:** Users must be able to update their personal information like contact details, preferred ED, etc.

*Quality Attributes*

**Reliability:** The system must be reliable, with minimal downtime, as it serves a critical function in emergency healthcare.

**Scalability:** It should be scalable to handle a large number of concurrent users, especially during peak times.

**Performance:** The system must process information rapidly, especially for real-time features like ED capacity updates and virtual queuing.

**Usability:** It should have an intuitive user interface, accessible to people with varying levels of technical proficiency.

**Accessibility:** The system must be accessible to users with disabilities.

**Security:** High-level security measures are necessary to protect sensitive health data.

**Interoperability:** The system should be able to integrate seamlessly with other healthcare systems and databases.

**Maintainability:** The architecture should facilitate easy updates and maintenance.

___

**Architectural Approaches**

TODO: This section provides a rationale for the major design decisions embodied by the software architecture. It describes any design approaches applied to the software architecture, including the use of architectural styles or design patterns, when the scope of those approaches transcends any single architectural view. The section also provides a rationale for the selection of those approaches. It also describes any significant alternatives that were seriously considered and why they were ultimately rejected. The section describes any relevant COTS issues, including any associated trade studies.

*Major Design Decisions*

**Microservices Architecture:**

- **Rationale:** This approach is chosen for its scalability and flexibility. It allows different teams to work independently on various services, speeding up development and facilitating easier updates and maintenance.

- **Alternative Considered:** A traditional component and connector architecture was considered but rejected due to its lack of scalability and difficulty in maintenance as the system grows.

**Cloud-Based Deployment:**

- **Rationale:** Utilizing cloud services for deployment ensures scalability and high availability. It also allows for easier distribution of the infrastructure.

- **Alternative Considered:** On-premises deployment was an option, but it was less favorable due to higher upfront costs and complexity in scaling.

**Design Approaches and Patterns**

**RESTful API Design:**

- **Rationale:** Adopting RESTful principles for the API ensures simplicity, statelessness, and scalability, making the system more robust and easier to integrate with other services.

**Django Development Framework**

- **Rationale:** Chosen primarily for it's familiarity with some developers on the team it also provides several other for architecturally based benefits:

    - Sensible default configuration for quick starting point.
    - Django is proven in the field for a reliable tactic in highly scalable projects.
    - Mature and well established framework with a lot of community resources.
    - Provides database abstraction to allow developers to work with Python objects instead of forming queries.
    - Agnostic with regard to database backend. We chose to use SQLite for our prototype, but we can easily swap to a more robust solution as the system is developed.
    - Django follows the MVC Design Pattern which separates data handling, UI and business logic from one another to make it easier to evolve different aspects of the system separately.

- **Alternative Considered:** The User Management team considered using Flask and Java Spring Boot but we decided to work with Django due to some developers unfamiliarity with the framework.

**Analysis Results**

TODO: This section describes the results of any quantitative or qualitative analyses that have been performed that provide evidence that the software architecture is fit for purpose. If an Architecture Tradeoff Analysis Method evaluation has been performed, it is included in the analysis sections of its final report. This section refers to the results of any other relevant trade studies, quantitative modeling, or other analysis results.

## Mapping Requirements to Architecture

TODO: This section describes the requirements (original or derived) addressed by the software architecture, with a short statement about where in the architecture each requirement is addressed.


## Mapping Between Views

TODO

## Glossary and Acronyms

