Feature List 

#### 1. Hosting (1/2 day - Date TBD)

#### 2. User Authentication (2 days 10/12 November)
* Users can sign-up for a new account with email and password. 
* Two different demo logins for the site (to test live chat)
* Users cannot use any of the primary features (DMs, Channels) without logging in 
* Bonus Feature: Using email to confirm, and add recovery password. Actual slack login looks a little different 


#### 3. User Profile (1 day 13 November)  

* Users can edit their profile details after signing up
* Auto-create a unique display name based on their sign up email
* Can add optional details to be displayed on profile page: phone number, about me, status (online - default if they are logged_in somewhere, Out of office , Working etc.)
* Default photo set to an alhabet photo of the first letter of their display name; (Bonus) Users can upload photos if required

#### 4. Direct Messaging (one or more users) (3 days) (CRUD)(14/15/16 November)
* Users can search for other users and message them - can start a DM with one or more users at the same time 
* Messages persist to database and users can view a history of all messages in the DM in the order in which they were created
* Users can edit and delete any message that they have written 
* Messages are updated in real-time (using WebSockets)
* Users see a side bar of their DMs 


#### 5. Reactions (1 day) (17 November)
* Users can provide reactions to messages in DMs where they are present
* Reactions can be from a pre-defined list including [:thums-up, OMG etc.)

#### 6. Thread (1 day) (20 November)

* Users can start threads in response to messages (One level only)

#### 7. Production README (0.5 day) (22 November)

Bonus: Channels - CRUD

* Users can (1) create channels with users and (2) search for and join channels with other users
* Channels can be private or public 
* Channels have creators, many members and users can join many channels 
* Channel members can send and receive messages in channels they are subscribed to
* Users can start threads against particular messages and continue their chat

Bonus: Bookmarking messages
* Users can


#### Bonus feature (Workspace)
* Users can join workspaces.
* Channels and DMs exist only within workspace - users can only join channels/ DMs with users in the same workspace

#### Bonus features (Notification)
* Users receive notifications if channels or DMs that they are subscribed to receive any messages
* Messages are updated in real-time (using WebSockets)