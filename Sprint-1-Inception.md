* [Updated System Inception](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception)
  * [Requirements Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#requirements)
    * [Backlog](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#backlog)
    * [Use Case Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#use-case-model)
    * [Actor Details](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#actor-details)
    * [Abuse Cases](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#abuse-cases)
  * [Technology Plan](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#technology-plan)
  * [Risk Analysis](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#risk-analysis)
  * [Effort Estimate](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#effort-estimate)
  * [Initial Architecture](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#architecture-for-sprint-1)



### Requirements
#### Backlog
| **Label** | **User Story** |
| --- | --- |
| Make an account | As a user, I want to be able to make an account to store my GoGo data.| 
| Login | As a user with an account I want to be able to login to GoGo.| 
| Encrypt Personal Information | As a user with an account I would like the username and password I enter to be encrypted when I create or login to my account so that I can be certain that the integrity of my data is maintained.| 

#### Use Case Model
![](https://github.com/DUCS-SE/GoGo/blob/main/Use_Case_Model_Sprint_1_Inception.png)

#### Actor Details
| **Actor** | **Description** |
| --- | --- |
| User |These users have created a GoGo account| 

#### Abuse Cases
| **Label** | **Abuse Case Story** |
| --- | --- |
| Access Database | As a server attacker, I want to access the database that stores users’ information so that I can access private data through the GoGo application.| 
| Cross-Site Scripting Attack | As an XXS agent, I want to exploit the login fields to inject malicious scripts into the website through user input. | 


### Technology Plan
| **Technology** | **Experience Rating** |
| --- | --- |
**Application and Web Development:**
| Java | Extensive | 
| HTML 5| Moderate| 
| Javascript| Moderate| 
| JQuery| Moderate | 
| BootStrap Framework| Tutorial| 
**Web Server Scripting**
| Node.js| Small scale| 
**Phone App Technologies**
| iOS| Moderate| 
| Android| Small scale| 
| React Native| Small scale| 

Experience Rating Scale
| **Rating Value** | **Description** |
| --- | --- |
| None| No experience using technology.| 
| Tutorial| Have worked through tutorials on the technology or have used the technology in a class.| 
| Small Scale| Have completed a project for a class using the technology or completed a small program on your own to learn the technology.| 
| Moderate| Have used the technology in more than one class or have used in some job.| 
| Extensive| Have used the technology on a job.| 

### Risk Analysis
| **Risk** | **Mitigation** |
| --- | --- |
|Technical Complexity |Make thorough research before developing the software. We will also develop a strategy to ensure that this research is conducted in a cost efficient manner and distributed to all team members so that everyone has the information needed. Furthermore, we will develop a plan for training our employees to work with the complex systems required for the login development. Conduct a comprehensive analysis of the APIs and protocols used by target task management systems to understand their functionalities, limitations, and compatibility requirements upfront.|
|Resource Constraint|Define resource management policies and constraints to enforce resource usage limits and prevent resource exhaustion or contention. Implement adaptive resource allocation strategies to dynamically adjust resource utilization based on workload characteristics, user demand, and system constraints to optimize resource utilization and maximize program efficiency.|
|Data Security and Privacy |Integrate robust security mechanisms, such as authentication, encryption, and access control, into the program's architecture from the outset. Follow industry best practices and compliance standards to mitigate security risks effectively and safeguard user data against unauthorized access or malicious attacks.|
|Security Weakness causes system failure|Deploy Architectural Risk Analysis during each phase and develop a penetration testing plan.|

### Effort Estimate
#### Assumptions

* Productivity (PROD)
           PROD estimate is nominal (13)
           Justification: experience with some technologies and methods in the technology plan
* Little/no code reuse is anticipated so Adjusted Effort = Nominal Effort(NOP) = 51 object points
* Effort Estimate in person months (PM)
           Effort(PM) = 51/13 = 3.92 person months
* Effort in Calendar Schedule
           3 authors @ 12 hours per week
           144 (36x4) hours per month on the project
           4.57 months (140 hours/person month x 3.92 person month)/ 120 hours/month

### Architecture for Sprint 1
![](https://github.com/DUCS-SE/GoGo/blob/main/SE_Initial_Architecture_Sprint1.png)