### System Design Document (SDD)

1. Introduction

     1. Purpose of the system

        - The purpose of this system is to give students in the same school - university a chance to connect to each other through a private social platform, allowing more chances for student to make friends and engage in school's activities or events.

     2. Overview

        - As there are many social platform already developed (Facebook, Twitter and Discord). We thrive to create a Social Platform that is exclusively for the student, allow more connection between people in the same university using the suggestion algorithm.

2. Current software architecture

        - The current software architechture of this demo is the Discord Platform, of which we will implimented it further to suit the needs of a Academic - Educational enviroment (for schools).

3. Proposed software architecture

     1. Overview

        - Of the current, we have manage to create the basic Authentication System, storing User ID, and impliment the Texting Channel using the Firebase Server. It has been made possible with Javascript and CSS, along with the react - native - app open source project. We are expecting to create a new User Interface for Personal Profile, Friend List, and make the Voice Channel function possible.
 
     2. Subsystem decomposition

        [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Package%20Diagram.svg|alt=UML%20Package%20Diagram]]

     3. Hardware/software mapping

        [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Deployment%20Diagram.svg|alt=UML%20Deployment%20Diagram]]

     4. Persistent data management

        - We are using the Firebase server database (Online) to handle the whole app - database. As of the current, there are two types of main storage on Firebase: User's Credential and Text Channel Data (including Channel ID [Channel Name, Channel Message]).

     5. Access control and security

        - In the future, user can access and manage their: User Information (shown in the Profile page) and their Credentials (their login method on Firebase). Only the authorize administrator - the client - of this Project can access directly to those information apart from the User.

     6. Global software control

        - The whole Social Platform website application will be developed in the localhost (local machine). The build project will then be deployed and on Firebase Server. Since it is already deployed online, the whole application will communicate itself with the server database.

     7. Boundary conditions

        - As of the current, the website application will not be able to maintain a large number of active users at the same time. No further out of bound has been detected.

4. Subsystem services

        [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Object.svg|alt=UML%20Object]]

- Appendix. Project Plan

     - Will update further as we are planning on the next development steps. We are expecting to finish the Voice Channel function, as well as the improvement on the User Interface at the end of next week (November 15th, 2020).