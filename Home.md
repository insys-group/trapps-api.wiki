#Background
INSYS Pivotal Practice is responsible for finding opportunities, creating client engagements, hiring, training and placements. All of these activities are being carried out using excel/word documents shared between practice leaders. The idea of this proposed system is to automate the process and provide practice leaders a way to perform these activities more efficiently and manage the process in a better way.

Following are some of the high level requirements collected by the team in a conference call from the business users (David and Brad).

1.Ability to manage opportunity  
* Create client with related information e.g. name, description, location(s), MSA (with dates), 
* Create opportunity with related information e.g. client, start/end dates, vendor information etc.
* Create engagement if opportunity becomes a relationship with information about client, vendor(s), roles, # of positions, skill set and start/end dates.
* Manage engagement as project executes, e.g. add contracts and other project related facts.

2.Ability to manage contract
* Find resource with matching skills and availability
* Manage interview with client/vendor if needed
* Create contract for the client with resource information and duration
* Notify contract expiration ahead of time with information about resource skill set

3.Ability to manage hiring process
* Create roles and add interview structure.
* Create candidate profiles with personal information, skills, expertise level and resume
* Execute interview process (may have 0 or more interviews)
* Add interview structure for each role
* Add feedback for each interview performed
* Print candidate profile with all information about his skills, interviews and feedbacks
* Create assignment (if candidate is hired) which includes hardware purchase, account creation and other HR related tasks

4.Ability to manage training process
* Create trainings for different roles
* Status update when a training course is being taken, completes or is overdue
Notes
* System will send notifications for every activity happened in the system. Recipients will be configurable
* System will have different roles for the users and access to data/feature will be based on these roles


#Entities/Business Objects
* Business (It represents client, vendor, pivotal and INSYS practice)
* Opportunity
* Engagement
* EngagementOpening
* Project
* Role 
* Skill
* Contract
* Contract Detail
* Person
* Interview
* Feedback
* Assignment
* Training

#Technologies
Spring Cloud, Spring Security(OAuth2), Spring MVC (Thymleaf), MySQL, AngularJS (ES6?), Bootstrap (Responsive SPA).

#Applications
This effort will produce two applications, trapps-api and trapps-web. As name suggests, api will be the back-end and web will be the responsive UI application.
