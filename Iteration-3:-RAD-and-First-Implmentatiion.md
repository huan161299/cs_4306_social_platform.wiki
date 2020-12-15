## Requirements Analysis Document (RAD)
1. Introduction:

      1. Purpose of the system:
    
         * The purpose of this system is to give students who are isolated during this pandemic a social platform alternative for them to connect with other students, as well as make it easy for users to come together in their own social groups.

      2. Scope of the system:
     
         * This platform will allow users to communicate through multiple forms, those being text, audio, and video calling. Using Firebase server hosting site, the system can host the network that allows for the transfer of messages. 

      3. Objectives and success criteria of the project:
    
         * The main objectives of this project are that the system allows for simple text chat, group creation and management, allows the user to customize their profile, and match the user with groups or other users that best suit their interests. The project will have succeeded if the system can match users with others like them.

2. Current system:

      - Many other systems exist before this project, best highlighted as Discord, Facebook and Twitter.

3. Proposed system:

      1. Overview:
      
         * This Social Platform web - app will allow the user to texting, calling and connecting to each other.

      2. Functional requirements:
         * This system will:
             - Allow for the management of a user’s profile (includes information such as bio, username, and other interests)
             - Use information from a user’s profile to match users with others of similar interests, including group chats.
             - Allow for the creation of group chats, ability to invite other users, and those with admin privileges can modify the group chat. 
             - Allow for voice chat using audio or camera depending on the user’s preference. 

      3. Non functional requirements:

         1. Usability:
         
              * It will be hosted at [https://cs-4306-social-platform.web.app/](https://cs-4306-social-platform.web.app/) using Firebase.

         2. Reliability:

              * Authentication is currently use by the user Google account, in the future it will be mainly based on the user's email and password with a recovery options.

         3. Performance:

              * React Native (using Javascript and CSS) will handle the User Interface and the overall application usage.

         4. Supportability:

              * The system is now supporting Microsoft Edge, Firefox, Opera, Chrome, and other browsers available on Windows. It does not supported Safari yet (and Mac operating systems in general).

         5. Implementation:

              * The web - app is deployed as a react native appication. It will be hosting on Firebase. This project include the use of Javascript, CSS, HTML, and in the future C++.

         6. Interface:

             * We are expecting to make the User Interface easier to use, since the prototype version deployed on Firebase is currently replicate Discord User Interface.

         7. Legal:

             * All the user's credentials will be held on Firebase database. No personal information will be sold or used outside of the system's scope. User can choose to further provide their personal information (hobbies, interest, majors) for furthermore matching with other users in the system.

      4. System models:

         1. Use case model:

           [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20case.svg|alt=UML%20case]]

         2. Object model:

           [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Object.svg|alt=UML%20Object]]

         3. Dynamic model:

           [[https://github.com/huan161299/cs_4306_social_platform/blob/master/Overall%20Dynamic%20Model.svg|alt=Overall%20Dynamic%20Mode]]

           [[https://github.com/huan161299/cs_4306_social_platform/blob/master/UML%20Dynamic%20model%20(Voice%20Channel%20Activity).svg|alt=UML%20Dynamic%20model%20(Voice%20Channel%20Activity)]]

         4. User interface—navigational paths and screen mock-ups:

           [[https://cdn.discordapp.com/attachments/502550760521728011/787363210965417984/unknown.png|alt=unknown]]

           * Text Channel:
                 - User can choose between different text channel, read the message in it, and enter their message in the inbox at the bottom of the screen.

4. Glossary:

      - IPAddress: Internet Protocal Address
      - User Interface: the means by which the user and a computer system interact, in particular the use of input devices and software.
      - React Native: is an open-source mobile application framework created by Facebook, Inc. It can be used to develop applications for Android, Android TV, iOS, macOS, tvOS, Web, Windows and UWP.

## First Implementation

- A demo version of the Social Platform has been deployed onto Firebase! It is currently supported Authentication using Google Account. The user can create a Text Channel, chatting and seeing other users' message in the platform. 