# ER: Requirements Specification Component

The main goal of Flick is to connect strangers online through a Public Feed, while still keeping a private and personalised space for the user in a separate feed. The features in Flick allow people to interact with eachother easily and even become friends in a free and safe space.

## A1: Flick

The Flick social network is being developed by a group of computer engineering students and targets everyone, regardless of who they are, that is looking to have fun and connect with friends and strangers online. 

What motivated the creation of Flick was the fact that there isn't many apps where you can be public while still keeping a lot of your account private, so now this project is hoping to develop a web-based social network that allows its users to interact with each other and post freely, while still keeping the option of a separate feed for each user. The separate feed will be personalized regarding the users interests and friends.  

A team of administrators is defined by the super administrator. Besides the super administrator, this team will be one of the multiple possible groups with different permissions that a user can be part of.  

A second group is the unauthenticated users, also known as guests or visitors. This group will have access to the initial page where they can see the public feed but not interact with it (like, comment, post...). They still have the option to search for users and view their public profiles. They will also have access to information about Flick and the options to create an account and sign in. After doing these two last steps the user will now be part of a third group of users. 

This third group would be the authenticated users. They can add or remove information to the application, such as posting photos, texts and videos or even editing or deleting previous posts. Since only the author of the post as these permissions, they became part of the group post owner, the same applies for the authors of comments and these become part of the group comment author. Registered users can interact with the content by liking, commenting and sharing, and even interact with other users by becoming friends and chatting, individually or in group chats. The registered user can gain more permissions when he creates a group chat. When this appends the user becomes administrator of this group chat and is now part of a new type of user, the group owners. Group members also gain some more permissions like the ability to chat in the group or leave the group, so they also form a new type of user, the group members. 

The administrators will have all the features that the previous groups have and also some additional permissions that will allow them to manage the app, like for example, they will be able to moderate the users by blocking them or removing other users' posts. One other permission will allow the administrators to make changes in the tags that will be optional for users to personalize their content. 

The platform will have a flexible design with easy navigation, allowing the user to have access to intuitive menus, with quick access to other pages. It will also have two main pages, one in which a user can see public posts, and another one for friends and personalized content according to the user’s preferences. The user can also search for specific content and users, with the searching feature with filters in Flick. We hope that all of these features will enable users to have a pleasant experience while connecting with each other, making conversations fun and easy. 

---


## A2: Actors and User stories

> Actors and user stories contain specifications about the people that are going to use Flick in any way and how they will interact with the platform. This documentation provides a simple and fast reference to the project's requirements, ensuring a clear understanding of user needs and functionality.

### 1. Actors

> For the Flick system, the actors are represented in Figure 1 and described in Table 1.  

![actors](uploads/1ee42c2814468ade8dbb1be8f1ecb310/actors.PNG)

Figure 1: Flick Actors

| Identifier | Description |
|------------|-------------|
| User       | A general user who has access to the social network. |
| Visitor User | A user who is not logged in, with limited access to the platform and no personalized settings.|
| Authenticated User | A user who is logged into their account, with full access to the platform and personalized settings.|
| Post Author | The post author is a user who creates and publishes content within the platform. They are responsible for engaging with their audience, replying to comments, and contributing valuable content that aligns with their interests. |
| Group Creator | The group creator is the user who establishes and manages a community group on the platform. They define the group’s purpose, set its rules, and invite or approve members to join. |
| Group member | A group member is a user who joins a group. Group members can participate in discussions and share content. The group members can leave the group. | 
| Comment Author | The comment author is a user who responds to a post by providing their thoughts, opinions, or feedback. |
| Administrator (Admin) | Admins have more capabilities than regular users, allowing them to manage and ensure the smooth operation of the social network. |
| Creator (Super Admin) | The individuals who developed the social network. They have the authority to form a team of administrators. |

Table 1: Flick Actors Description


### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.0. User

| Identifier | Name | Priority | Description | Responsible |
|------------|------|----------|-------------|-------------|
| Us001 | See Feed | High | As a User, I want to access the main feed, so that I can see the most recent posts. | Bruno |
| Us002 | View About Page | Medium | As a User I want to be able to view the About Page of the system, so that I can see a description of the website and its authors. | Joana |
| Us003 | View Main feature Page | Medium | As a user,I want to see a list of main features available on the social network,So that I can understand the functionalities and benefits of using the platform. | Dinis |
| Us004 | View Contacts Page | Medium | As a user,I want to access the Contacts page to find information on how to reach customer support,So that I can get help with any issues  I have regarding the platform.| Bruno|
| Us005 |  Search for Users   | High | As  User, I want to search for users with public profiles, so that I can discover and connect with other users.  | Dinis |
| Us006 |  View Public Timeline  | High | As a user, I want to view the public timeline, so that I can see what is being posted on the app.| Rodrigo |
| Us007 |  View Public Profiles  | High |As a User, I want to view profiles of other public users, so that I can see their shared information and posts. | Bruno 


 
#### 2.1. Visitor User

| Identifier | Name | Priority | Description | Responsible |
|------------|------|----------|-------------|-------------|
| Us100 |  Login | High | As a Visitor user, I want to Login into the app so I can access to privileged information. | Dinis |
| Us101 |  Register | High |As a Visitor user, I want to register into the app, so I can authenticate into the system. | Joana |
| Us102 |  Recover password  | Medium  | As a Visitor user, I want to recovery my password, so that I can enter in my account if I forget my password. | Rodrigo |
|

#### 2.2. Authenticated User

| Identifier | Name | Priority | Description | Responsible |
|------------|------|----------|-------------|-------------|
| Us200 |Edit Profile  | High | As an authenticated user, I want to be able to edit my profile information, so that I can keep my account details up to date and accurate.  | Dinis |
| Us201 | Create Post | High | As an Authenticated User, I want to create posts so that I can share my pictures or content with other users. | Joana |
| Us202 | Log out  | High | As an Authenticated User, I want to log out from the app, so that I can use other account in my device. | Rodrigo |
| Us203 | View Personalized Timeline | High |As an Authenticated User, I want to view a personalized timeline, so that I can see content that is aligned with my interests and activity.| Dinis |
| Us204 | View Profile   | High |As an authenticated user, I want to be able to view my profile, so that I can see my personal information, my activity on the platform, and my account settings.  | Rodrigo |
| Us205 | Support Profile Picture  | Medium | As an authenticated user I want to be able to support my profile picture, so that I can personalize my account and make it easily recognizable to other users. | Bruno |
| Us206 | Notification for Friend Requests | Medium |As an Authenticated User, I want to receive a notification when someone sends me a friend request, so that I can accept or decline it promptly. | Joana |
| Us207 | Delete account  | Medium  |As an Authenticated User, I want to delete my account, so that I won’t have an undesirable account. | Dinis |
| Us208 | Check Friend List  | Medium  | As an Authenticated User, I want to check my friend list, so that I know who my friends are. | Bruno |
| Us209 | Friend Request | Medium  |As an Authenticated User, I want to send and receive friend requests, so that I can make new friends. | Dinis |
| Us210 | Add Friend  | Medium | As an Authenticated User, I want to add other users as my friends, so we can see each other's private posts. | Joana |
| Us211 | Block Friend | Low | As an Authenticated User I want to be able to block a friend, so he won't be able to see my private posts or talk to me. | Rodrigo |
| Us212 | Delete account  | Medium  |As an Authenticated User, I want to delete my account, so that I won’t have an undesirable account. | Dinis |
| Us213 | Search for Groups and Friends | Medium |As an Authenticated User, I want to search for groups and friends in my chat list, so that I can find the group or the friend that I want to interact with. | Dinis |
| Us214 | Comment posts  | Medium |As an Authenticated User, I want to comment on posts, so that I can share my opinion about that post with other users.  | Joana |
| Us215 | Like posts  | Medium |As an Authenticated User, I want to like posts, so that I can express my appreciation for content I enjoy. | Bruno |
| Us216 | Create Group  | Medium |As an Authenticated User, I want to create a group, so that I can gather users with shared interests. | Dinis |
| Us217 | Accept group invitations | Low |As an Authenticated User, I want to accept group invitations, so that I can join groups based on my interests. | Rodrigo |
| Us218 | Decline group invitations | Low |As an Authenticated User, I want to decline group invitations, so that I can avoid groups that don't align with my preferences. | Bruno |
| Us219 | Notification management   | Low |As an Authenticated User, I want to manage my notifications, so that I can view and control which notifications I receive.  | Rodrigo |
| Us220 | Tag a friend in a post  | Low |As an Authenticated User, I want to tag a friend in a post, so that I can share the post with them directly. | Dinis |
| Us221 | Request to Join Public Group | Low |As an Authenticated User, I want to request to join a public group, so that I can participate in discussions and access content within the group. | Joana |
| Us222 | Report a post  | Low |As an authenticated user I want to be able to report a post, so that I can ensure that inappropriate content is review and removed from the platform  | Bruno |
| Us223 | Flick a post   | Low | As an authenticated user,I want to be able to flick a post,so that I can share it with my friends by adding it to their private feed. | Dinis |
| Us224 | Placeholders in Form Inputs  | Medium | As an authenticated user, I want placeholders in form inputs so that I know what information to enter. |Joana|
| Us225 |  Contextual Error Messages | Medium | As an authenticated user, I want contextual error messages to understand any mistakes I make while filling out forms.| Bruno|
| Us226 | Contextual Help | Medium |As an authenticated user,I want contextual help available to assist me in using the application effectively. | Rodrigo|
| Us227 | Full-Text Search    | Medium   | As an authenticated user, I want to perform full-text searches to find specific posts so that I can easily access relevant content. | Dinis |
| Us228 | Search Filters       | Medium   | As an authenticated user, I want the ability to filter search results to help me locate what I need more efficiently. |Joana|
| Us229| Search over Multiple Attributes | Medium   | As an authenticated user, I want to search across multiple attributes, such as name, username, description, or title, so that I can find relevant information more effectively. | Rodrigo|
| Us230 | View Private Profile | Medium   | As an authenticated user, I want to be able to view my friend's private profile so that I can see their information and updates. | Dinis |
| Us231| Like a Comment | Medium   | As an authenticated user, I want to quickly like comments so that I can show my  support without having to write a response. | Dinis |
| Us232| Reply comment | Low| As an authenticated user, I want to reply to comments,so that I can respond to other comments |Bruno |



#### 2.3. Post Author

| Identifier  | Name  | Priority  | Description | Responsible  |
|-------------|-------|-----------|-------------|------------------|
| Us300      | Edit Post                     | High      | As a post author,  I want to edit my posts,  so that I can correct any mistakes or update the content as needed.                                       | Rodrigo      |
| Us301       | Delete Post                   | High      | As a post author,  I want to delete my posts,  so that I can remove content that I no longer want to share.                                            | Bruno        |
| Us302      | Post like notifications       | Medium    | As a post author, I want to receive  notifications when someone likes my post, so that I am aware of how many people are interacting with my content.  | Dinis        |
| Us303      | Post Comment notifications    | Medium    | As a post author, I want to receive  notifications when someone comments on my post, so that I can respond quickly and engage with them.               | Joana        |
| Us304      | Add Tags to post             | Low    | As a post author,I want to be able to add tags to my post,so that I can increase its likes and help others discover related content. | Joana        |

#### 2.4. Group Owner

| Identifier  | Name | Priority  | Description | Responsible  |
|-------------|------|-----------|-------------|--------------|
| Us400      | Edit Group Information           | Medium    | As a group owner,  I want to edit group information,  so that I can keep the group details accurate and relevant to its members.           | Bruno        |
| Us401       | Remove members from group | Medium    | As a group owner,  I want to remove members from the group,  so that I can manage the group and maintain a positive environment.               | Dinis        |
| Us402      | Invite to Group                  | Medium    | As a group owner,  I want to invite members to the group,  so that I can grow the community and invite users who share similar interests.  | Joana        |



#### 2.5. Group Member

| Identifier  | Name | Priority  | Description  | Responsible  |
|-------------|------|-----------|--------------|--------------|
| Us500      | Leave Group                | Medium    |  As a group member,  I want the ability to leave a group,  so that I can stop receiving notifications, updates, and no longer be associated with the group.           | Joana        |
| Us501       | Send message in the group  | Low    | As a group member,  I want to write messages in the group,  so that I can share information, ask questions, and participate in discussions with other group members.  | Rodrigo      |
| US502       | View Group Members       | Low    | As a group member, I want to be able to view the list of all members in a group, so that I can see who is part of the group.| Bruno        |
| US503  | Share a post to a group | Low |As an group member, I want to be able to share a post with my friends in groups |so that I can show interesting content with them  | Bruno |


#### 2.6. Comment Author

| Identifier  | Name            | Priority  | Description    | Responsible  |
|-------------|-----------------|-----------|----------------|--------------|
| Us600       | Delete comment  | Medium    | As a comment author,  I want to delete a comment I previously posted,  so that it is no longer visible to others.                                                     | Dinis        | 
| Us601      | Edit comment    | Low       |  As a comment author,  I want to edit my previously posted comment,  so that I can make corrections or update the information I provided.  | Bruno        |



#### 2.7. Administrator (Admin)

| Identifier  | Name | Priority  | Description | Responsible  |
|-------------|------|-----------|-------------|--------------|
| US700     | Administer search user Accounts  | High      | As an administrator, I want to search for other users' accounts so that it can find all information about the user                                                               | Bruno        |
| US701       | Edit Users' accounts             | High      | As an administrator, I want to edit users' accounts, so that I can moderate posts                                                                                                | Dinis        |
| US702       | View users' account              | High      | As an administrator, I want to be able to see users' profiles, so that I can see users' information                                                                              | Joana        |
| US703       | Delete users' account            | Medium      | As an administrator, I want to be able to Delete a user from the platform, so the account is deleted from the app                                                                | Rodrigo      |
| US704       | Block Users                      | Medium    | As an administrator, I want to block a user, so he won’t be able to use the app with the same account                                                                            | Bruno        |
| US705       | Unblock User Accounts            | Medium    | As an administrator, I want to be able to unblock user accounts, so that users who were previously blocked can regain access to their accounts and continue using the platform.  | Joana        |
| US706       | Remove comments                  | Low       | As an administrator, I want to be able to remove comments in posts, so they won’t show up again in any users' feed.                                                             | Dinis        |

#### 2.8. Creator (Super Admin)

| Identifier  | Name | Priority  | Description | Responsible  |
|-------------|------|-----------|-------------|--------------|
| Us800     | Change a member to admin  | Low      | As a   Super admin, I want to be able to change the status of a group member, so he can become admin  | Rodrigo      |
| Us801       | Remove admin status       | Low      | As a   Super admin, I want to be able to remove the status of an admin, so he can become a member     | Bruno        |


### 3. Supplementary Requirements


#### 3.1. Business rules

| Identifier  | Name | Description |
|-------------|------|-------------|
| BR01        | Age Limit                       | Users must be at least 13 years old to register, following global regulations.                                                                                                                                                  | 
| BR02        | Unique username and email       | Each email address is limited to one account, and all users must have a unique username                                                                                                                                         |   |
| BR03        | Content Posting and Moderation  | Any posts containing inappropriate content will be flagged for review and removed if they violate guidelines. Users can report inappropriate content. Posts that receive 3 confirmed violations will be automatically deleted.  |
| BR04        | Account deletion norms          | Upon account deletion shared user data (e.g. comments, reviews, likes) is kept but is made anonymous                                                                                                                            |   |
| BR05        | Private and Public Information  | Posts can be public or private. Private posts are only visible to friends.                                                                                                                                                      | 
|BR06         | Interact with users' onw posts| Authenticated users can like and comment on their own posts. |
|BR07         | Date of posts | The date of a post is always less or equal that the current date. |


#### 3.2. Technical requirements

| Identifier  | Name             | Description |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
|-------------|------------------|-------------|
| TR01        | Availability     | The system shall ensure high availability by implementing redundancy, load balancing, and failover mechanisms to minimize downtime and ensure continuous access to services even during peak usage or hardware failures.|
| TR02        | Accessibility    | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the web browser they use. | 
| TR03        | Usability        | The system should be simple, intuitive and easy to use.|  
| TR04        | Web application  | The system should be implemented in HTML, CSS, PHP, JavaScript. | 
| TR05        | Robustness       |The system must be prepared to handle a massive use of the server.|
| TR06        | Scalability      |The system must ensure that it can handle increasing numbers of users, interactions, and data without performance degradation. |
| TR07        | Performance     |The system should have response times shorter than 2s to ensure the user's attention. |
| TR08        | Ethics      | The system must respect ethical principles in social network app development. For example, user data must be collected transparently, and strong encryption must be applied to protect personal information, ensuring only authorized users can access it. |


The three most important technical requirements for Flick are Availability, Scalability, and Performance. High availability ensures continuous access to the platform, even during peak times or hardware failures. Scalability is crucial to handle the growing number of users and interactions without degrading performance. Finally, fast response times of under 2 seconds will ensure a smooth user experience, keeping users engaged with the platform. 

#### 3.3. Restrictions

| Identifier  | Name       | Description                                                       |
|-------------|------------|-------------------------------------------------------------------|
| C01         | Deadline   | The system should be ready to be used at the end of the semester. |
| C02         | Framework  | The web framework that can be used is Laravel                     |
| C03         | Database   | The database should use PostgreSQL                                |


## A3: Information Architecture

> The Information Architecture gives us a little demonstration of how the app should look and how it should work, to make it easy for the consumer to understand the concept of the app.

### 1. Sitemap

The following sitemap is a simple representation of the navegation expirience that the average user will have and the pages which he will interact with when using Flick

![SiteMap](uploads/8b2f950c1f0e7abde4ebbb23c2f8bb52/wiree.PNG)

### 2. Wireframes

The wireframes bellow show the design of our user friendly Flick interface

#### UI12: Public Feed Page

![image](uploads/39cef8b06e89b3af15714a904f655488/image.png)

#### UI08: Profile Page

![image](uploads/43a141fc5f4dfa09ebe236c8d6a8a8af/image.png)

#### UI19: Search Page

![image](uploads/23f932308e3f69cc419bc34bfc546af4/image.png)

#### UI18: Chat Page

![image](uploads/653d3130de86552eaa1a3106e31086d0/image.png)

#### UI17: Messages Page

![image](uploads/d1b1a35a557d04af8496a678ca74210a/image.png)

#### UI01: Initial Page

![image](uploads/eb45439a25700e9b8ddd34bcc558420e/image.png)


---


## Revision history

Changes made to the first submission:
1. Added  authenticated user story (228,229,230,231) and post owner story (304),change user story numeration date:15/10/24
2. change user story numeration date:15/10/24
3. Added several mandatory user stories (US.005, US.004, US.226, US.227, US.228, US.503, Us.232). Removed the user story related to the Administrator account. Additionally, the search user story in the user table was eliminated, and some search-related user stories were updated to align with the requirements.date:03/11/24-Rodrigo
4. FeedBack uptdate 04/11/24-Rodrigo
5. Change US703 priority to medium date:24/11/24 -Joana
***
GROUP24155, DD/MM/20YY

* Bruno Fortes, up202209730@up.pt
* Dinis Galvão, up202207217@up.pt (Editor)
* Joana Pimenta, up202206120@up.pt
* Rodrigo Ribeiro, up202206396@up.pt