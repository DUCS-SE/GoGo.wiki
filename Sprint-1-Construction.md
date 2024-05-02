## GoGo - Sprint 1 Construction Model
Sprint1 of the GoGo project encompasses adding a login screen to the app and implementing basic login functionality. This will allow us to begin exploring application development using ReactNative and utilizing various development tools. This page presents the Construction Model for the sprint.

* [GoGo - Sprint 1 Elaboration Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration)
  * [Requirements](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#requirements)
    * [Sprint Backlog](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#backlog)
    * [Use Case Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#use-case-model)
    * [Actor Details](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#actor-details)
    * [Login Construction Scenario](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#login-Construction-Scenario)
  * [Analysis](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#analysis)
    * [Sequence Diagram](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#construction_scenario)
    * [Action Diagram](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#action_diagram)
      * [Access Database](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#access_database)
      * [Cross-Site Scripting Attack](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#xss_agent)
  * [Design](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Elaboration#design)
    * [Class Design (Static Structural Design)](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#class-design)
    * [User Interface Design](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#user-interface-design)
    * [Development Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#development-model)
    * [Database Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#database-model)
    * [Component and Deployment Design (Decomposition)](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#Component-and-Deployment-Design)
  * [Implementation](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#Implementation)
    * [Documentation](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#documentation)
    * [Code Format](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#code-format)
    * [Naming Conventions](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#naming-conventions)
    * [Secure Coding Principles](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#secure-coding-principles)
  * [Test Planning](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#testing)
    * [Sprint 1 Acceptance Plan](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#Sprint-1-Acceptance-Plan)
    * [Unit Testing Guidelines](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#unit-testing-guidelines)
    * [Integration Plan](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#integration-plan)
    * [Security Test Plan](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Construction#Security-test-plan)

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

### Analysis
#### Login Construction Scenario
![](https://github.com/DUCS-SE/GoGo/blob/main/Construction_Scenario_Sprint_1_Construction.png)
#### Action Diagrams
##### Access Database
![](https://github.com/DUCS-SE/GoGo/blob/main/activityDiagram_AccessDB.png)
##### Cross-Site Scripting Diagram
![](https://github.com/DUCS-SE/GoGo/blob/main/activityDiagram_XSS.png)

### Design
#### Class Design 
![](https://github.com/DUCS-SE/GoGo/blob/main/class_design.png)

#### User Interface Design
![](https://github.com/DUCS-SE/GoGo/blob/main/Login.png)
![](https://github.com/DUCS-SE/GoGo/blob/main/Main%20Page.png)

#### Database Model
![](https://github.com/DUCS-SE/GoGo/blob/main/EER.png)

#### Development Model
![](https://github.com/DUCS-SE/GoGo/blob/main/development_model.png)

#### Component and Deployment Design
![](https://github.com/DUCS-SE/GoGo/blob/main/component_and_deployment_design1.png)

### Implementation
#### Documentation


#### Code Format 
* Import statements are done at the top of the code
* Export statements are at the end
* Functions are declared at the top of the class
* StyleSheets are at the bottom above the export statement
* Router posts are done above the declaration of the functions they utilize

#### Naming Conventions
* Searchable: Function names should be easy for clients and developers to find using keywords or terms.
* Consistent: Naming conventions should be consistent across the application
* Avoid encodings: Don't use unnecessary encodings of data-types along with the variable name
* Camelcase: use the camelcasing convention when naming functions for consistensy

#### Secure Coding Principles
* Encrypt passwords stored in the database
* Validate user inputs in login fields to encode and remove any potential malicious scripts injections
* Avoid using global variables when possible
* Conduct regular security assessments to identify and remediate security weaknesses in the database system
* Use parameterized queries or prepared statements when interacting with the database to prevent SQL injection attacks

### Testing
#### Sprint 1 Acceptance Plan

##### Functionality Tested

_Login Use Case_

After the completion of Sprint 1, the following functionality of the Login Use Case will be implemented:

* The Login page will be displayed on GoGo App’s screen.
* The user will be able to enter their username and password.
* The information entered will be authenticated..
* If the username and password are valid, the user will be authorized to use the GoGo App .
If the username and password are invalid, the app will display an error message on the login screen

##### Testing Methodology

The development team will conduct an alpha test on both Android and iOS devices to ensure compatibility and to verify each of the listed login functionalities. Test cases will include verifying that:

* User can navigate to login screen
* User can enter username and password
* Authenticated user is directed to the main app 
* Unauthenticated user views error message on login page

#### Unit Testing Guidelines

1. Write unit tests for each component of the login functionality, including:
* Navigation to the login screen
* Username and password input fields
* Authentication of user inputs
* Authorization of users
* Error message display for unauthorized users

2. Use a unit testing framework- JUnit for Android and XCTest for iOS
3. Ensure each unit test is independent and does not rely on the state of other tests.
4. Mock any dependencies or external services to isolate the unit being tested.
5. Test both positive and negative scenarios.
6. Run unit tests automatically as part of the build process to catch any regressions early.


#### Integration Plan

1. Unit Testing:
* Developers will unit test individual functionality following the unit testing guidelines.

2. Login Screen Integration:
* Test the navigation to the login screen and the display of input fields.
* Verify that the email and password fields accept inputs.

3. Authentication Integration:
* Integrate the authentication logic with the login screen.
* Test the authentication process by entering valid and invalid inputs.
* Ensure that valid inputs lead to successful authentication and invalid inputs display an error message.

4. Authorization Integration:
* Integrate the authorization logic with the authentication logic.
* Test that authenticated users are directed to the main app screen.
* Verify that unauthenticated users receive an error message on the login screen.

5.  End-to-End Testing:
* Test the complete login flow on both Android and iOS devices.


#### Security Test Plan

1. Security Code Review:
* Conduct a thorough code review to ensure that secure coding practices are followed.
* Verify that common security vulnerabilities, such as cross-site scripting (XSS) are properly mitigated.

2. Input Validation:
* Test for SQL injection vulnerabilities by entering malicious SQL statements in the username and password fields.
* Verify that input validation properly sanitizes malicious inputs.

3. Secure Communication:
* Test that all communication between the app and the server is encrypted using secure protocols (e.g., HTTPS).
* Verify that passwords are not transmitted in plain text.


