## GoGo - Sprint 1 Construction Model
Sprint1 of the GoGo project encompasses adding a login screen to the app and implementing basic login functionality. This will allow us to begin exploring application development using ReactNative and utilizing various development tools. This page presents the Construction Model for the sprint.

* [GoGo - Sprint 1 Elaboration Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration)
  * [Requirements](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#requirements)
    * [Sprint Backlog](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#backlog)
    * [Use Case Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#use-case-model)
    * [Actor Details](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#actor-details)
    * [Login Construction Scenario](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#login-Construction-Scenario)
  * [Design](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#design)
    * [Class Design (Static Structural Design)](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#class-design)
    * [User Interface Design](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#user-interface-design)
    * [Data Design](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#data-design)
    * [Component and Deployment Design (Decomposition)](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#Component-and-Deployment-Design)
  * [Test Planning](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#test-planning)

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
| User |These users have created a GoGo account

#### Abuse Cases
| **Label** | **Abuse Case Story** |
| --- | --- |
| Access Database | As a server attacker, I want to access the database that stores users’ information so that I can access private data through the GoGo application.| 
| Cross-Site Scripting Attack | As an XXS agent, I want to exploit the login fields to inject malicious scripts into the website through user input. | 
| Send Script via a Reflected XXS Attack | As an XXS agent I would like to entice a GoGo user to use the system through a phishing email so that I can get them to execute a script by reflecting the script off the web server for the system. | 


#### Login Construction Scenario
![](https://github.com/DUCS-SE/GoGo/blob/main/Construction_Scenario_Sprint_1_Construction.png)

### Design
#### Class Design 
![](https://github.com/DUCS-SE/GoGo/blob/main/class_design.png)

#### User Interface Design
![](https://github.com/DUCS-SE/GoGo/blob/main/Login.png)
![](https://github.com/DUCS-SE/GoGo/blob/main/Main%20Page.png)

#### Data Design
![](https://github.com/DUCS-SE/GoGo/blob/main/data_design.png)
#### Component and Deployment Design
![](https://github.com/DUCS-SE/GoGo/blob/main/component_and_deployment_design.png)

### Test Planning
Add the following:
  1. Unit Test Plan
  2. Integration Test Plan
  3. Acceptance Test Plan (Update of previous plan)
