## GoGo - Sprint 1 Elaboration Model
Sprint 1 of GoGo encompasses the implementation of a login page with the functionality required for a user to login. This functionality will allow us to begin development using ReactNative and create a basic database for storage of GoGo user's usernames and passwords that can be built on in later sprints. This page presents the Elaboration Model for the sprint.

* [GoGo - Sprint 1 Elaboration Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration)
  * [Requirements](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#requirements)
    * [Sprint Backlog](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#backlog)
    * [Use Case Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#use-case-model)
    * [Actor Details](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#actor-details)
  * [Requirements Analysis](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#requirements-analysis)
      * [Login](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#login)
        * [Object Analysis (Login)](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#object-analysis)

      * [Action Diagram (Abuse Cases)](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#abuseCase-analysis)
        * [Access Database](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#access-db)
        * [Cross-Site Scripting Attack](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#xss-agent)
       
  * [Design](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#design)
    * [Elaboration Class Diagram](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#elaboration-class-diagram)
    * [Elaboration Architecture](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#elaboration-architecture)
  * [Sprint 1 Acceptance Plan](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#Sprint-1-Acceptance-Plan)
    * [Functionality Tested](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#functionality-tested)
    * [Testing Methodology](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#testing-methodology)

### Requirements
#### Backlog
| **Label** | **User Story** |
| --- | --- |
| Login | As a user with an account I want to be able to login to GoGo.| 

#### Use Case Model
![](https://github.com/DUCS-SE/GoGo/blob/main/Use_Case_Model_Sprint_1_Elaboration.png)

#### Actor Details
| **Actor** | **Description** |
| --- | --- |
| User |These users have created a GoGo account| 

#### Abuse Cases
| **Label** | **Abuse Case Story** |
| --- | --- |
| Access Database | As a server attacker, I want to access the database that stores users’ information so that I can access private data through the GoGo application.| 
| Cross-Site Scripting Attack | As an XXS agent, I want to exploit the login fields to inject malicious scripts into the website through user input. | 

### Requirements Analysis
#### Login
##### Object Analysis
![](https://github.com/DUCS-SE/GoGo/blob/main/SE_Sprint1_Elaboration_Object_Analysis.png)
#### Abuse Case Analysis
##### Access Database
![](https://github.com/DUCS-SE/GoGo/blob/main/activityDiagram_AccessDB.png)
##### Cross-Site Scripting Attack
![](https://github.com/DUCS-SE/GoGo/blob/main/activityDiagram_XSS.png)

### Design
#### Elaboration Class Diagram
![](https://github.com/DUCS-SE/GoGo/blob/main/Elaboration_Class_Diagram_Updated.png)
#### Elaboration Architecture
![](https://github.com/DUCS-SE/GoGo/blob/main/SE_Initial_Architecture_Sprint1_Elaboration.png)

### Sprint 1 Acceptance Plan

#### Functionality Tested

_Login Use Case_

After the completion of Sprint 1, the following functionality of the Login Use Case will be implemented:

* The Login page will be displayed on GoGo App’s screen.
* The user will be able to enter their username and password.
* The information entered will be authenticated..
* If the username and password are valid, the user will be authorized to use the GoGo App .
If the username and password are invalid, the app will display an error message on the login screen

#### Testing Methodology

The development team will conduct an alpha test on both Android and iOS devices to ensure compatibility and to verify each of the listed login functionalities. Test cases will include verifying that:

* User can navigate to login screen
* User can enter username and password
* Authenticated user is directed to the main app 
* Unauthenticated user views error message on login page

