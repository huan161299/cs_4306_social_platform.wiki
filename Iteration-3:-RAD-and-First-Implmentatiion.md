## Requirements Analysis Document (RAD)
1. Introduction:

      1. Purpose of the system:
    
         * The purpose of this system is to give students who are isolated during this pandemic a social platform alternative for them to connect with other students, as well as make it easy for users to come together in their own social groups

      2. Scope of the system:
     
         - This platform will allow users to communicate through multiple forms, those being text, audio, and video calling. Using an online web server, the system can host the network that allows for the transfer of messages. WebRTC is also used for audio and video calling functionality. 

      3. Objectives and success criteria of the project:
    
         * The main objectives of this project are that the system allows for simple text chat, group creation and management, allows the user to customize their profile, and match the user with groups or other users that best suit their interests. The project will have succeeded if the system can match users with others like them. 

2. Current system:
     
         * Many other systems exist in this space, such as Snapchat, Facebook, Instagram, and others.  

3. Proposed system:

      1. Overview:
      
         * This Social Platform web - app will allow the user to texting and calling each other.

      2. Functional requirements:
         * This system will:
             - Allow for the management of a user’s profile (includes information such as bio, username, and other interests)
             - Use information from a user’s profile to match users with others of similar interests, including group chats.
             - Allow for the creation of group chats, ability to invite other users, and those with admin privileges can modify the group chat. 
             - Allow for voice chat using audio or camera depending on the user’s preference. 

      3. Non functional requirements:

         1. Usability:
         
              * It will be use mainly on website, using native - react - app.

         2. Reliability:

              * As the system is built around a web server, it will be online all the time. Authentication is based on the user's email and password.

         3. Performance:

              * Javascript and CSS design will handle the smoothe User Interface.

         4. Supportability:

              * The system will be able to support most personal computers and run at ease, as this system runs in a web browser. 

         5. Implementation:

              * The web - app will be deployed as a native - react - app. It will be hosting on Firebase. This project include the use of Javascript, CSS, HTML, and C++.

         6. Interface:

             * The system will be real-time interactive, so the user is always looking at the environment in real time. 

         7. Legal:

             * No personal information will be sold or bought to be used for the system. The only data that the system will ask the user for is that for the matching algorithm, and this is completely optional. 

      4. System models:

         1. Use case model:

           [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20case.svg|alt=UML%20case]]

         2. Object model:

           [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Object.svg|alt=UML%20Object]]

         3. Dynamic model:

           * Since all activites in the platform model is easy-to-understand, only a Voice Activity Dynamic Model will be provided.

         [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Dynamic%20model%20(Voice%20Channel%20Activity).svg|alt=UML%20Dynamic%20model%20(Voice%20Channel%20Activity)]]

         4. User interface—navigational paths and screen mock-ups:

           [[https://cdn.discordapp.com/attachments/502550760521728011/770102327176462336/unknown.png|alt=unknown]]

           * Social Group: 
                 - User can click on the rounded Group List (display by avatar on the left column) to navigate between different Group.
                 - The Social Group that User own (As an Admin User) will be display seperately on the top left corner.
           
           * Text Channel:
                 - User can choose between different text channel, read the message in it, and enter their message in the inbox at the bottom of the screen.

           * Voice Channel:
                 - To join a voice channel, simply click on the Voice Channel Name (for ex: General) to connect to the Voice Chat Room, their avatar and name will be display according under the Voice Channel Name, along with other user.

           * Friendlist:
                 - The user's friendlist will go at the right - column of the screen, where it will display the user's friend's avatar and their status.


4. Glossary:

           * IPAddress: Internet Protocal Address

## First Implementation

           * A demo web-app has been deployed onto Firebase! The authentication and Text Channel function has been deployed!