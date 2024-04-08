* [Updated System Inception](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception)
  * [Requirements Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#requirements)
    * [Backlog](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#backlog)
    * [Use Case Model](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#use-case-model)
    * [Actor Details](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#actor-details)
    * [Abuse Cases](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#abuse-cases)
  * [Technology Plan](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#technology-plan)
  * [Risk Analysis](https://github.com/DUCS-SE/GoGo/wiki/Sprint-1-Inception#risk-analysis)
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
| Send Script via a Reflected XXS Attack | As an XXS agent I would like to entice a GoGo user to use the system through a phishing email so that I can get them to execute a script by reflecting the script off the web server for the system. | 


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


### Architecture for Sprint 1
![](https://github.com/DUCS-SE/GoGo/blob/main/SE-Initial-Architecture-Sprint1.png)