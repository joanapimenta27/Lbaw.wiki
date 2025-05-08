# PA: Product and Presentation

> The main goal of Flick is to connect strangers online through a Public Feed, while still keeping a private and personalized space for the user in a separate feed. The features in Flick allow people to interact with each other easily and even become friends in a free and safe space. Our vision is to create a dynamic and engaging social networking platform that allows users to connect with friends, share content and much more.

> By providing a personalized and user-friendly experience, Flick will empower users to interact with their communities, express themselves, and engage with a diverse range of content in the Public and in the Personalized Timeline. Users will have the opportunity to interact with each other by engaging with posts or even talking, privately or in group chats.

## A9: Product

> The Flick final product is the result of implementing an innovative information system, designed through meticulous planning and development. It utilizes PHP and the Laravel Framework for creating dynamic and robust web pages, alongside AJAX for enhanced interactivity and a seamless user experience. PostgreSQL is used as the database management system, ensuring reliable data storage and retrieval.

> Flick strives to deliver a dynamic, engaging, and user-friendly social networking experience, empowering users to:Connect: Build relationships through posts, private messages, and group chats, Express: Share content and express individuality in both public and personal spaces, Engage: Interact with a diverse range of content and communities, by blending personalization with public interaction, Flick creates a balanced, inclusive, and secure environment for users to thrive.

### 1. Installation

[View Release](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24155/-/releases/pa)
 
Run the following commands in order (in webapp directory):
 
docker pull gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24155:latest

docker run -d --name webapp-app-1 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24155:latest

Then just go to http://localhost:8001 and enjoy.

### 2. Usage

#### 2.1. Administration Credentials

> Administration URL:
http://localhost:8001/home/public
http://localhost:8001/register
http://localhost:8001/users/4/profile/  

| Email| Password |
| -------- | -------- |
| dacgalvao@gmail.com   | P@ssw0rd2004.PLSWORK |


| Email | Password |
| -------- | -------- |
| superadmin@gmail.com  | P@ssw0rd2004.PLSWORK |

#### 2.2. User Credentials

| Type          | Email | Password |
| ------------- | --------- | -------- |
| basic user| antonio@gmail.com   | P@ssw0rd2004.PLSWORK |
| basic user| claudia@gmail.com    |  P@ssw0rd2004.PLSWORK |
| blocked from Flick| spam@gmail.com |  P@ssw0rd2004.PLSWORK |
| basic user|cristiano@gmail.com |  P@ssw0rd2004.PLSWORK |

### 3. Application Help

To ensure the application is user-friendly, we have implemented help features to guide users. These features assist users in understanding the consequences of their actions or correcting mistakes when something goes wrong.

## Examples of Help Features:

### Form Assistance:
Users receive helpful error messages when filling out forms, such as the registration form. These messages guide them on what information to provide or alert them if their chosen username is already taken.

![Registration Form Help](uploads/cae6c56c6ba2b9e2dc8450df1b00cef1/help_in_register.png)

### Password Strength Feedback:
If the entered password is weak, an error message will appear, explaining the weaknesses of the password and suggesting improvements.

![Password Strength Feedback](uploads/ea0facce6b3be35e81e13a2b76b5e0de/help_in_passwoard_strengh.png)

### Account Deletion Warning:
There are warnings when users attempt to make decisions that cannot be undone, such as when they want to delete their account.

![Account Deletion Warning](uploads/de6298d36d62551c0f20f55089f622c0/help_in_delete_account.png)

### Password Reset Confirmation:
When users reset their password through the "Forgot Password" feature, a confirmation message appears, notifying them that the password has been successfully changed.

![Password Reset Confirmation](uploads/3cb2f47821f9f0415aaba00fd6bed5fe/help_in_passwoard_strengh.png)

### Hover Tooltips:
There are hover tooltips that explain what each user action will do.

For example, actions related to posts, such as sharing, liking, or commenting, have clear descriptions.

![Post Actions Help](uploads/0068ede48ae6d42178a148d8809a88bd/help_co.png)

Users also have the option to set their post to private or public.

![Post Privacy Option Help](uploads/a7fdfb95d1d1e87c997153cb3f0b281a/help_in_add_post.png)

### Admin and Super Admin Help:
For Admin and Super Admin users, help is available when editing or creating profiles. This includes guidance on what the field permissions mean and how they work.

* **Editing Profiles:**

![Edit Profile Help](uploads/2e7fe8c1ed4465903ec9220b1350d318/help_in_the_edit_profile_admin.png)

* **Creating Profiles:**

![Create Profile Help](uploads/933576e38010357a2cf641cdb193fe4f/help_creating_users.png)

### 4. Input Validation

Throughout the project, we needed to validate various user inputs, with the most commonly used approach being server-side validation using Laravel's validate function. 
#### Server-side validation

This method of validation is ultimately more secure, even though it may sometimes be less user-friendly.The validate function in Laravel is used to validate incoming request data against a set of rules. It checks if the data meets the specified criteria and automatically redirects back with validation errors if they occur. It also supports custom error messages and allows for conditional or custom validation rules.

![laravel-validate](uploads/d78b140cdfa0b7c764060644c396f9fe/laravel-validate.png) 
#### Client-side validation

In relation to user validation, HTML form validation is commonly used in most HTML forms to provide immediate feedback to users. However, server-side validation is always necessary because we should never fully trust user input. Client-side validation can be bypassed (e.g., by disabling JavaScript or manipulating the form), so it is crucial to revalidate all inputs on the server to ensure data integrity, security, and to prevent malicious activities. 

![clienSide](uploads/5cdd1531cfd5413aa3beebbf302627cb/clienSide.png)


 
### 5. Check Accessibility and Usability

> Accessibility: [Checklist_de_Acessibilidade_-_SAPO_UX.pdf](uploads/839b4b8df64bbfaaaca9ab6fc185d4f1/Checklist_de_Acessibilidade_-_SAPO_UX.pdf)  
> Usability: [Checklist_de_Usabilidade_-_SAPO_UX.pdf](uploads/96598dd2d6fd5d2327b86bb14cafd7a1/Checklist_de_Usabilidade_-_SAPO_UX.pdf) 

### 6. HTML & CSS Validation
   
> HTML: [htmlCheckReport.pdf](uploads/17711b86ef35533f91ae1d6a1008abd5/htmlCheckReport.pdf) 

> CSS: [cssCheckReport.pdf](uploads/f03c26c65ec09292da813676859569ee/cssCheckReport.pdf) 

### 7. Revisions to the Project

* Added Primary Keys (PK) in the Relational Schema
* Improved Sitemap
* Enhanced Actors Section
* R011 Error Correction
* Notification Growth Correction
* Update OpenAI Documentation:

### 8. Implementation Details

#### 8.1. Libraries Used

The libraries used were:

Pusher: Used to create broadcasts and real-time events to implement a messaging system and groups.
Pusher is used in the message controller and in the message.js file. The message.js file is responsible for responding to the event, while the controller is responsible for validating all changes made by the event and activating the event reaction. Pusher is also used to send a post to a group, following a similar logic to sending a message.[Message.js](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24155/-/blob/main/webapp/public/js/message/message.js?ref_type=heads)

https://pusher.com/channels/use-cases/chat/

Zxcvbn: A library used to ensure a secure and strong password, and to assign a security level to the user's password to provide advice on improving it.

Zxcvbn is only used in the register controller to confirm the strength of the password.
[Register Controller](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24155/-/blob/main/webapp/app/Http/Controllers/Auth/RegisterController.php?ref_type=heads)

https://github.com/dropbox/zxcvbn


#### 8.2 User Stories
 

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US101          | Register | Authentication  | High | **Rodrigo Ribeiro**, Dinis Galvão  |  100%  |
|  US100       | Login | Authentication | High| **Rodrigo Ribeiro**, Dinis Galvão  |   100%  | 
|  US204          | View Profile| Users and Profiles | High | **Rodrigo Ribeiro**, Joana Pimenta  |   100%  | 
|  US200        | Edit Profile| Users and Profiles | High| **Rodrigo Ribeiro**, Joana Pimenta  |   100%  | 
|  US201        | Create Post| Posts | High| **Dinis Galvão** |   100%  | 
| US006 | View Public Timeline | Posts |  High| **Bruno Fortes** , Dinis Galvão |   100%  | 
|  US702      | View users’ account| User administration and static pages | High| **Joana Pimenta** |   100%  | 
|  US005 | Search for Users | Users and Profiles | High| **Rodrigo Ribeiro** , Bruno Fortes|   100% | 
|  US301        | Delete Post| Posts | High| **Dinis Galvão** |   100%  | 
|  US227 | Full-Text Search | Users and Profiles | High| **Rodrigo Ribeiro** |   100% | 
|  US300        | Edit Post| Posts | High| **Dinis Galvão** |   100%  | 
|  US701      | Edit Users’ accounts | User administration and static pages | High| **Joana Pimenta** |   100%  | 
|  US202      | Log out | Authentication | High| **Joana Pimenta** , Rodrigo Ribeiro |   100%  | 
|US203| View Personalized Timeline | Posts | High | **Bruno Fortes** |   100%  | 
|  US700   | Admin Search User Account | User administration and static pages | High| **Joana Pimenta** |   100%  |
| US707| Admin Creates User |  User administration and static pages | High| **Joana Pimenta** |   100%  |
| US215 | Like Post| Posts | Medium| **Joana Pimenta** , Dinis Galvão |   100%  | 
|US210 | Add Friend | Users and Profiles |Medium |**Bruno Fortes** | 100%|
| US102 | Recover Password | Authentication | Medium | **Rodrigo Ribeiro**| 100%|
| US205| Support Profile Picture | Users and Profiles | Medium | **Rodrigo Ribeiro**| 100%|
|US228| Search Filters| Users and Profiles | Medium | **Rodrigo Ribeiro**| 100%|
|US229| Search over Multiple Attributes | Users and Profiles | Medium | **Rodrigo Ribeiro**| 100%|
|US207| Delete account | Users and Profiles| Medium| **Joana Pimenta**| 100%|
|US703| Delete users’ accounts| User administration and static pages| Medium | **Joana Pimenta** |100%|
|US214 | Comment posts | Posts | Medium | **Dinis Galvão**| 100%|
|US231| Like a Comment | Posts | Medium| **Dinis Galvão**|100%|
|US226| Contextual Help| Posts |Medium | **Dinis Galvão**|100%|
|US002| View About Page | User administration and static pages| Medium | **Joana Pimenta** | 100% |
|US003| View Main Features Page| User administration and static pages| Medium | **Joana Pimenta** | 100% |
| US004| View Contacts Page | User administration and static pages| Medium | **Joana Pimenta** | 100% |
|US704| Block Users| User administration and static pages| Medium| **Joana Pimenta** | 100% |
|US705| Unlock User Accounts|  User administration and static pages| Medium| **Joana Pimenta** | 100% |
|US216| Create Group | Users and Profiles | Medium | **Rodrigo Ribeiro** | 100%|
|US500| Leave Group | Users and Profiles | Medium | **Rodrigo Ribeiro** | 100%|
|US400| Edit group Information| Users and Profiles | Medium | **Rodrigo Ribeiro**| 100%|
|US401| Remove members from group| Users and Profiles | Medium | **Rodrigo Ribeiro**| 100%|
|US503| Share a post to a group| Users and Profiles | Medium | **Rodrigo Ribeiro**| 100%|
|US208| Check Friend List | Users and Profiles | Medium | **Bruno Fortes**| 100%|
|US224| Placeholders in Form Inputs | Posts | Medium| **Rodrigo Ribeiro**, Dinis Galvão| 100%|
|US225| Contextual Error Messages | Users and Profiles | Medium | **Rodrigo Ribeiro**, Dinis Galvão| 100%|
|US600| Delete comment | Posts | Medium | **Dinis Galvão**|100%|
| Us302 | Post like notifications | Post author | Medium | **Bruno** | 100% |
|Us230 | View Private Profile |Authenticated user | Medium | **Dinis** | 80% |
|US209 | Friend Request | Users and Profiles | Medium | **Bruno Fortes** | 70%|
|US303| Posts Comment notifications | Posts | Medium | **Bruno Fortes**| 70%|
|US402| Invite to group| Users and Profiles | Medium | **Rodrigo Ribeiro**| 70%|
|US206| Notifications for Friend Requests| Users and Profiles | Medium | **Bruno Fortes**| 70%|
|Us213 | Search for Groups and Friends |Authenticated user | Medium | **Rodrigo** | 50% |
|US601| Edit comment | Posts | Low | **Dinis Galvão**|100%|
|US233| Send Message to a Friend | Users and Profiles | Low | **Rodrigo Ribeiro**| 100%|
|US008| View Privacy Policy Page | User administration and static pages| Low| **Joana Pimenta** | 100% |
|US009| View Terms and Services Page | User administration and static pages| Low| **Joana Pimenta** | 100% |
|US232| Reply comment | Posts | Low | **Dinis Galvão**|100%|
|US211| Block Friend| Users and Profiles | Low | **Joana Pimenta** , **Bruno Fortes** |100%|
|US706| Remove Comments | User administration and static pages| Low| **Joana Pimenta** | 100% |
|US707| Edit Comments | User administration and static pages| Low| **Joana Pimenta** | 100% |
|US501| Send message in group| Users and Profiles | Low | **Rodrigo Ribeiro**| 100%|
|US800| Change a member to admin| User administration and static pages| Low| **Joana Pimenta** | 100% |
|US801| Remove Admin Status| User administration and static pages| Low| **Joana Pimenta** | 100% |


---


## A10: Presentation
 
> Flick is an innovative social network that connects users through a Public Feed while providing a private and personalized space in a separate feed. Flick’s features make it easy for people to interact, share content, and even form meaningful friendships in a secure and engaging environment. By fostering connection and community, Flick empowers users to express themselves, discover diverse content, and interact with others in a dynamic social space.

> With a focus on personalization and user-friendly design, Flick delivers an intuitive experience that balances public engagement with private interactions. Whether through posts, comments, group chats, or direct messaging, users can engage with their community on their own terms. The platform’s vision is to create a vibrant social network where users feel connected and supported.

### 1. Product presentation

> Flick is an innovative social network designed to foster connections and meaningful interactions. It features a dynamic Public Timeline where users can explore trending content, share posts, and engage with the community. The platform also offers a Private Timeline, giving users a secure space to share personal moments with friends and select groups. This dual-feed approach ensures that users can navigate their social experience with both privacy and public engagement.

> In addition to the timelines, Flick offers a variety of interactive features, including chat functionality, post comments, and the ability to share both private and public posts. These features allow users to easily communicate, form connections, and engage with others on their own terms. Whether for casual interaction or deeper personal conversations, Flick provides a flexible and user-friendly space for social engagement.

### 2. Video presentation

> ![Screenshot_from_2024-12-23_22-59-53](uploads/b656fcada5160f7d3f105436ec8fcdca/Screenshot_from_2024-12-23_22-59-53.png)

[Watch the Video](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24155/-/blob/main/lbaw24155.mp4?ref_type=heads)


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP24155, 22/12/2024

* Bruno Fortes, up202209730@up.pt (Editor)
* Dinis Galvão, up202207217@up.pt
* Joana Pimenta, up202206120@up.pt
* Rodrigo Ribeiro, up202206396@up.pt 