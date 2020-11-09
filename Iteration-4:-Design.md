### System Design Document (SDD)

1. Introduction

     1. Purpose of the system

        - The purpose of this system is to give students in the same school - university a chance to connect to each other through a private social platform, allowing more chances for student to make friends and engage in school's activities or events.

     2. Overview

        - As there are many social platform already developed (Facebook, Twitter, Instagram, Snapchat, etc...). We thrive to replicate a Social Platform that is exclusively for the student, allow more connection between people in the same university using the suggestion algorithm.

2. Current software architecture

     - The current software architechture of this Project is the Discord Platform, of which we will implimented it further to suit the needs of a Academic - Educational enviroment (for schools).

3. Proposed software architecture

     1. Overview

        - Of the current, we have manage to create the basic Authentication System, storing User ID, and impliment the Texting Channel using the Firebase Server. It has been made possible with Javascript and CSS, along with the react - native - app open source project. We are expecting to create a new User Interface for Personal Profile, Friend List, and make the Voice Channel function possible.
 
     2. Subsystem decomposition

        [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Package%20Diagram.svg|alt=UML%20Package%20Diagram]]

     3. Hardware/software mapping

        [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Deployment%20Diagram.svg|alt=UML%20Deployment%20Diagram]]

     4. Persistent data management

        - A database model such as Entity-Relationship Diagram (video) or a NoSQL data model.

     5. Access control and security

        - Access matrix, which users access which parts of the software.

     6. Global software control

        - Describe how the global software control is implemented. In particular, this section should describe how requests are initiated and how subsystems synchronize. This section should list and address synchronization and concurrency issues.

     7. Boundary conditions

        - List and describe the boundary conditions: startup, shutdown, and error behavior of the system.

4. Subsystem services

   - UML Class Diagram for each subsystem in 3.ii

- Glossary

Appendix. Project Plan

Project tasks (product backlog) and time needed to implement with a deadline.