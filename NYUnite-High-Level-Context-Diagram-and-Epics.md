## **High-Level Context Diagram**
***

![High Level Context Diagram](https://user-images.githubusercontent.com/59707160/153783184-f3de13f7-f5a7-4aeb-9952-10066059fe38.png)


## **User Personas**
***
### **Administrator**
Administrator is the one who is responsible for managing the database to perform regular maintenance of the system like routines meant to help performance, free up disk space, check for data errors, check for hardware faults, update internal statistics, and many other obscure (but important) things. The administrator will also be able to manage users to perform administrative tasks like creating and updating content, creating backups, sorting out software issues, etc. Whenever a user issues a report against any pernicious user activity, the administrator has to review these reported issues and take appropriate action against the user.

### **User**
Users are NYU students who create an account and interact with the system. They will be able to sign up using a valid NYU email ID. Users can then proceed to customize their profiles, connect with friends through a friend request mechanism, chat with their connections and so on.

### **External Data Source**
Yelp Fusion will be the main external data source in providing business endpoints, event endpoints and featured events (updated by Yelp’s community managers).Request is user-driven. Users will provide their choice on business or event endpoints, then will provide exact name or types (keywords) and location, data source will receive these inputs and return the raw data result in real-time. The result will be displayed as the recommendation for the user to choose from. Google Maps Platform may be implemented for the purpose of showing graphical location with the coordinates (latitude, longitude) data returned by Yelp.

## **Epics**
***
### *User Management - Administrator*
* As an admin, I want to be able to remove users, so that I can manage the network if needed.
* As an admin, I want to be able to manage users, so that I can perform administrative tasks.
* As an admin, I want to be able to mediate/review reports from users so that I can moderate the platform.

### *Database Maintenance - Administrator*
* As an admin, I want to be able to maintain the database so that the data received is accurate and relevant.

### *Profile/Account Management - User*
![ProfileActivityDiagram](https://user-images.githubusercontent.com/90651906/154366679-4786661d-8e92-47a9-a1c3-47df587cb5f2.png)
* As a user, I want to be able to create, update and delete my profile so that I can interact with the system.
* As a user, I want to be able to log into my account using my username and password so that I can access my profile.
* As a user, I want to add or update preferences, so that I can keep my profile up to date.
* As a user, I want to be able to reset my password so that I can access my profile in case I get locked out.

### *Connection Management - User*
* As a user, I want to be able to add/skip user recommendations so that I can connect with people of my choice.
* As a user, I want to be able to accept/decline friend requests so that I can choose whether to connect with someone or not.
* As a user, I want to be able to search and add fellow NYU students by NetID so that I can use the platform for people I already know.
* As a user, I want to be able to report other users so that they are held accountable for inappropriate behavior and system abuse.

### *User Communication - User*
* As a user, I want to be able to chat with my connections so that I can get to know them better.

### *Provide Data on Attractions and Upcoming Events - External Data Source*
* As a data source, I want to supply up-to-date information on events, restaurants, and more, so that the system can provide activity recommendations to users.
* As a data source, I want to receive system input so that I can provide appropriate data as requested.

