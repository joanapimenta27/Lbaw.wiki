# EAP: Architecture Specification and Prototype

> The EAP will act as a foundational tool for managing and refining architectural specifications and prototypes. It will support a wide range of interactions and use cases, including user account creation, post creation, post viewing, and user interaction with the application. EAP aims to provide a seamless and intuitive experience for users while enabling efficient handling of these core functionalities within the platform.

## A7: Web Resources Specification

> This artifact serves as a comprehensive specification for the web API to be developed, focusing on the resources required, their properties, and the structure of JSON responses. The API will enable the fundamental operations of create, read, update, and delete (CRUD), when applicable, for each resource.

> This specification outlines the overall architecture of the web application, providing a detailed catalog of the API resources, their attributes, and the expected data formats. To ensure consistency and interoperability, the specification adheres to the OpenAPI standard and is presented in YAML format. This approach facilitates clear documentation, seamless integration, and easier maintenance of the web application.

### 1. Overview

> This section provides an overview of the application to be implemented. The application is divided into distinct modules, each responsible for specific functionalities within the system. The web resources associated with this prototype are specified in detail within the individual documentation of each module, following the OpenAPI specification format. This ensures a clear and standardized approach to defining and implementing the API endpoints, data structures, and interactions for the application.

| Modules | Description |
|---------|-------------|
| M01: Authentication | Endpoints related to user authentication, including login, logout, and registration. |
| M02: Users and Profiles | Endpoints for managing user profiles, including viewing and editing profiles, and searching for users. |
| M03: User administration and static pages | Endpoints for administrative tasks and static pages, including user management by admins. |
| M04: Posts | Endpoints for managing posts, including creating, editing, deleting, and viewing posts. |


### 2. Permissions

> This section outlines the permissions framework utilized across the application's modules to define access conditions for various resources. Permissions specify the actions that users or system components are allowed to perform, ensuring controlled and secure interaction with the application's functionality. These permissions are enforced at the resource level to guarantee that users and processes only access data or operations they are authorized for.

| Identifier | Name | Description |
|------------|------|-------------|
| PUB | Visitor | Unauthenticated user. |
| AUTH | authenticated  | Authenticated user. |
| OWN | Owner | The owner of a post. |
| ADM | Administrator | Platform administrator. | 

### 3. OpenAPI Specification

> This section contains the complete API specification for the vertical prototype, presented in OpenAPI (YAML) format. The specification outlines all endpoints, methods, parameters, request bodies, and responses for the resources included in the prototype.
This specification provides a foundation for development, ensuring clarity and alignment on the API’s structure and behavior.

> Link to the [Flick OpenAPI](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24155/-/blob/main/docs/a7_openapi.yaml) file in the group's repository.


```yaml
openapi: 3.0.0
info:
  version: '1.0'
  title: 'Flick Web API'
  description: 'Web Resources Specification (A7) for Flick'

servers:
  - url: http://127.0.0.1:8000 #duvida
    description: Production server

tags:
  - name: 'M01:Authentication'
  - name: 'M02:Users and Profiles'
  - name: 'M03:User administration and static pages'
  - name: 'M04:Posts'

paths:
  /search:
    get:
      operationId: US005_SearchUsers
      summary: 'Search for Users'
      description: 'Search for users with public profiles. Access: PUB.'
      tags:
        - 'M02:Users and Profiles'
      parameters:
        - in: query
          name: query
          description: Search query string for users
          schema:
            type: string
          required: false
      responses:
        '200':
          description: Success. Returns a list of matching public user profiles.
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    name:
                      type: string
                  example:
                    - id: 1
                      name: "Alice Doe"
                      bio: "Nature photographer and traveler."
                    - id: 2
                      name: "John Smith"
                      bio: "Software developer and tech enthusiast."

  /users/{userId}/profile/edit:
    put:
      operationId: Us200
      summary: 'Edit User Profile'
      description: 'Allows an authenticated user to edit their profile. Access: AUTH.'
      tags:
        - 'M02:Users and Profiles'
      parameters:
        - name: userId
          in: path
          description: The ID of the user whose profile is being edited.
          required: true
          schema:
            type: integer
      requestBody:
        description: Profile details to be updated. At least one field (name, email, or password) must be provided.
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                password:
                  type: string
              example:
                name: "Alice Docinha"
                email: "alice.docinha@example.com"
                password: "NewSecureP@ssw0rd!"
      responses:
        '200':
          description: Profile updated successfully.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  message:
                    type: string
                example:
                  success: true
                  message: "Profile updated successfully."
        '400':
          description: Bad request. Invalid input data.
        '401':
          description: Unauthorized. User not authenticated.
        '404':
          description: User not found.

  /addposts:
    post:
      operationId: Us201
      summary: 'Create a Post'
      description: 'Allows an authenticated user to create a new post. Access: AUTH.'
      tags:
        - 'M04:Posts'
      parameters:
        - name: userId
          in: path
          description: The ID of the user creating the post.
          required: true
          schema:
            type: integer
      requestBody:
        description: Details of the post to be created.
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                title:
                  type: string
                  maxLength: 100
                content_path:
                  type: string
                  description: The main content of the post. Can include text or a path to an image.
                  example: "/images/uploads/my-photo.jpg"
                description:
                  type: string
                is_public:
                  type: boolean
              example:
                title: "A Day in the Mountains"
                content_path: "/images/uploads/mountain-sunset.jpg"
                description: "A stunning sunset I captured during my hike."
                is_public: true
      responses:
        '201':
          description: Post created successfully.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  postId:
                    type: integer
                  message:
                    type: string
                example:
                  success: true
                  postId: 42
                  message: "Post created successfully."
        '400':
          description: Bad request. Invalid input data.
        '401':
          description: Unauthorized. User not authenticated.
        '403':
          description: Forbidden. User not authorized to create a post.

  /logout:
    post:
      operationId: Us202
      summary: 'User Logout'
      description: 'Logout the current authenticated user. Redirect to the login page. Access: AUTH.'
      tags:
        - 'M01:Authentication'
      responses:
        '302':
          description: 'Successful Logout. Redirect to the login page.'
          headers:
            Location:
              description: 'The URL to redirect the user after logout.'
              schema:
                type: string
              example: '/login'
        '401':
          description: 'Unauthorized. The user is not authenticated.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: 'Unauthorized access. Please log in.'

  /login:
    post:
      operationId: Us100
      summary: 'User Login'
      description: 'Authenticate a user and create a session. Access: PUB.'
      tags:
        - 'M01:Authentication'
      requestBody:
        description: 'User credentials for authentication.'
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                email:
                  type: string
                  description: 'The email address of the user.'
                  example: 'johndoe@example.com'
                password:
                  type: string
                  description: 'The password of the user.'
                  example: 'SecureP@ssword'
      responses:
        '302':
          description: 'Successful login. Redirect to the user dashboard.'
          headers:
            Location:
              description: 'The URL to redirect the user after login.'
              schema:
                type: string
              example: '/dashboard'
        '400':
          description: 'Bad request. Invalid input data.'
        '401':
          description: 'Unauthorized. Invalid credentials.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: 'Invalid email or password.'

  /register:
    post:
      operationId: Us101
      summary: 'User Registration'
      description: 'Register a new user account. Access: PUB.'
      tags:
        - 'M01:Authentication'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'The name of the user.'
                  example: 'John Doe'
                email:
                  type: string
                  description: 'The email address of the user.'
                  example: 'johndoe@example.com'
                password:
                  type: string
                  description: 'The password for the user account.'
                  example: 'SecureP@ssw0rd!'
      responses:
        '302':
          description: 'Redirects based on the outcome of registration.'
          headers:
            Location:
              description: 'The URL to which the client should be redirected.'
              schema:
                type: string
              example: '/user/123/profile' # Successful registration.
        '400':
         description: 'Bad request. Invalid input data.'
        '409':
          description: 'Conflict. User already exists.'
          headers:
            Location:
              description: 'Redirect to the registration page for retry.'
              schema:
                type: string
                example: '/register'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: 'User already exists.'

  /user/{userId}/posts/{postId}: 
    put:
      operationId: 'Us300'
      summary: 'Edit Post'
      description: 'Edit an existing post. Access: AUTH,OWN.'
      tags:
        - 'M04:Posts'
      parameters:
        - name: userId
          in: path
          description: 'The ID of the user who created the post.'
          required: true
          schema:
            type: integer
        - name: postId
          in: path
          description: 'The ID of the post to be edited.'
          required: true
          schema:
            type: integer
      requestBody:
        description: 'Details of the post to be edited.'
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                title:
                  type: string
                  description: 'Updated title of the post.'
                  example: 'A New Title'
                content_path:
                  type: string
                  description: 'Updated content of the post.'
                  example: '/images/uploads/updated-photo.jpg'
                description:
                  type: string
                  description: 'Updated description of the post content.'
                  example: 'Updated description of the post content.'
                is_public:
                  type: boolean
                  description: 'Specify whether the post is public.'
                  example: true
      responses:
        '200':
          description: 'Post updated successfully.'
        '400':
          description: 'Bad request. Invalid input data.'
        '404':
          description: 'Post not found.'

  /user/privatefeed:
    get:
      operationId: "Us203"
      summary: "Us203 view personalized Timeline"
      description: "Allows an authenticated user to view a personalized timeline containing posts from their friends. Access: AUTH."
      tags:
        - 'M02:Users and Profiles'
      parameters:
        - name: userId
          in: path
          description: The ID of the authenticated user requesting the timeline.
          required: true
          schema:
            type: integer
        - name: limit
          in: query
          description: The maximum number of posts to retrieve (pagination).
          required: false
          schema:
            type: integer
            example: 20
      responses:
        '200':
          description: "Success. Returns a list of posts for the user's personalized timeline."
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    postId:
                      type: integer
                      description: "The ID of the post."
                    author:
                      type: string
                      description: "The name of the user who authored the post."
                    title:
                      type: string
                      description: "The title of the post."
                    content:
                      type: string
                      description: "The main content of the post."
                    description:
                      type: string
                      description: "A brief description of the post content."
                    date:
                      type: string
                      format: date-time
                      description: "The date and time when the post was published."
                    is_public:
                      type: boolean
                      description: "Indicates whether the post is public."
                  example:
                    postId: 101
                    author: "Jane Doe"
                    title: "Exploring the Alps"
                    content: "/images/uploads/alps-photo.jpg"
                    description: "A beautiful photo from my recent trip to the Alps."
                    date: "2024-11-01T14:30:00Z"
                    is_public: true
        '401':
          description: "Unauthorized. User not authenticated."
        '403':
          description: "Forbidden. User does not have permission to access this resource."
        '404':
          description: "User not found."

  /user/publicfeed:
    get:
      operationId: "Us006"
      summary: "Us006 view public Timeline"
      description: "Allows any user to view a public timeline containing posts that are marked as public. Access: PUBLIC."
      tags:
        - 'M02:Users and Profiles'
      parameters:
        - name: limit
          in: query
          description: The maximum number of posts to retrieve (pagination).
          required: false
          schema:
            type: integer
            example: 20
      responses:
        '200':
          description: "Success. Returns a list of public posts."
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    postId:
                      type: integer
                      description: "The ID of the post."
                    author:
                      type: string
                      description: "The name of the user who authored the post."
                    title:
                      type: string
                      description: "The title of the post."
                    content:
                      type: string
                      description: "The main content of the post."
                    description:
                      type: string
                      description: "A brief description of the post content."
                    date:
                      type: string
                      format: date-time
                      description: "The date and time when the post was published."
                    is_public:
                      type: boolean
                      description: "Indicates whether the post is public."
                  example:
                    postId: 102
                    author: "John Smith"
                    title: "Sunset at the Beach"
                    content: "/images/uploads/beach-sunset.jpg"
                    description: "A stunning sunset at the beach."
                    date: "2024-11-02T18:00:00Z"
                    is_public: true
        '400':
          description: "Bad request. Invalid input data."
        '404':
          description: "No public posts found."

  /user/{userId}/profile : #add profile picture in that base
    get:
      operationId: 'Us204'
      summary: 'View Profile'
      description: 'As a user i want to see my personal information: AUTH,OWN.'
      tags:
          - 'M02:Users and Profiles'
      parameters:
      - name: userId
        in : path
        description: The ID of the authenticated user requesting the timeline.
        required: true
        schema :
          type: integer
          example: 123
      responses:
        '200':
          description: 'User profile retrieved successfully.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  userId:
                    type: integer
                    description: 'The ID of the user.'
                    example: 123
                  name:
                    type: string
                    description: 'The name of the user.'
                    example: 'John Doe'
                  email:
                    type: string
                    description: 'The email of the user.'
                    example: 'johndoe@example.com'
                  age:
                    type: integer
                    description: 'The age of the user.'
                    example: 25
                  profilePicture:
                    type: string
                    description: 'URL to the user’s profile picture.'
                    example: 'https://example.com/profile_pictures/123.jpg'
        '400':
          description: 'Bad request. Invalid user ID.'
        '403':
          description: 'Forbidden. User not authorized to view this profile.'
        '404':
          description: 'Not found. User profile does not exist'

  /admin/user/search:
    get:
      operationId: 'Us700'
      summary: 'Search Users Accounts'
      description: 'As an administrator, I want to search for user accounts to view their information. Access: ADM.'
      tags:
        - 'M03:User administration and static pages'
      parameters:
        - name: searchQuery
          in: query
          description: 'The search query to filter users (e.g., name, email).'
          required: false
          schema:
            type: string
            example: 'john'
        
      
      responses:
        '200':
          description: 'Users retrieved successfully based on search criteria.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  users:
                    type: array
                    items:
                      type: object
                      properties:
                        userId:
                          type: integer
                          example: 123
                        name:
                          type: string
                          example: 'John Doe'
                        email:
                          type: string
                          example: 'johndoe@example.com'
                      
                example:
                  users:
                    - userId: 123
                      name: 'John Doe'
                      email: 'johndoe@example.com'
                     
        '400':
          description: 'Bad request. Invalid search query or parameters.'
        '404':
          description: 'No users found for the search criteria.'

  /admin/user/{userId}:
    get:
      operationId: 'Us702'
      summary: 'View User Account'
      description: 'As an administrator, I want to view a user’s profile to see their information. Access: ADM.'
      tags:
        - 'M03:User administration and static pages'
      parameters:
        - name: userId
          in: path
          description: 'The ID of the user to view.'
          required: true
          schema:
            type: integer
            example: 123
      responses:
        '200':
          description: 'User profile retrieved successfully.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  userId:
                    type: integer
                    example: 123
                  name:
                    type: string
                    example: 'John Doe'
                  email:
                    type: string
                    example: 'johndoe@example.com'
                  age:
                    type: integer
                    example: 25
                
                  profilePicture:
                    type: string
                    example: 'https://example.com/profile_pictures/123.jpg'
        '404':
          description: 'User not found.'

    put:
      operationId: 'Us703'
      summary: 'Edit User Account'
      description: 'As an administrator, I want to edit a user’s account to moderate posts. Access: ADM.'
      tags:
        - 'M03:User administration and static pages'
      parameters:
        - name: userId
          in: path
          description: 'The ID of the user to edit.'
          required: true
          schema:
            type: integer
            example: 123
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'The name of the user.'
                  example: 'John Doe'
                email:
                  type: string
                  description: 'The email address of the user.'
                  example: 'johndoe@example.com'
                age:
                  type: integer
                  description: 'The age of the user.'
                  example: 25
                
      responses:
        '200':
          description: 'User account updated successfully.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: 'User account updated successfully.'
        '404':
          description: 'User not found.'
        '400':
          description: 'Invalid input data.'
  /delete-post/{id}:
    delete: 
      operationId: 'Us704'
      summary: 'Delete User Account'
      description: 'As an administrator, I want to delete a user’s account from the platform. Access: ADM.'
      tags:
        - 'M03:User administration and static pages'
      parameters:
        - name: userId
          in: path
          description: 'The ID of the user to delete.'
          required: true
          schema:
            type: integer
            example: 123
      responses:
        '204':
          description: 'User account deleted successfully.'
        '404':
          description: 'User not found.'
```

---


## A8: Vertical prototype

> The Vertical Prototype provides a focused implementation of high-priority features within the web application. These high-priority features have been specifically selected to address the core requirements of the application. By focusing on these essential features, the prototype ensures a solid foundation for further development, enabling a smoother transition to later stages of the project where additional features and refinements will be implemented.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> The following table outlines the high priority user stories that have been implemented in the prototype. These stories represent the most critical features required for the initial functionality of the application.

| User Story reference | Name      | Priority    | Responsible        | Description                                           |
| -------------------- | --------- | ----------- | ------------------ | ----------------------------------------------------- |
| Us001 | See Feed | High | Bruno| As a User, I want to access the main feed, so that I can see the most recent posts.|
| Us005 |  Search for Users   | High | Rodrigo | As  User, I want to search for users with public profiles, so that I can discover and connect with other users.  | 
| Us006 |  View Public Timeline  | High | Bruno | As a user, I want to view the public timeline, so that I can see what is being posted on the app.| 
| Us100 |  Login | High | Bruno | As a Visitor user, I want to Login into the app so I can access to privileged information. | 
| Us101 |  Register | High | Rodrigo | As a Visitor user, I want to register into the app, so I can authenticate into the system. | 
| Us200 |Edit Profile  | High | Rodrigo |As an authenticated user, I want to be able to edit my profile information, so that I can keep my account details up to date and accurate.  | 
| Us201 | Create Post | High |  Dinis |As an Authenticated User, I want to create posts so that I can share my pictures or content with other users. |
| Us202 | Log out  | High |Rodrigo e Joana | As an Authenticated User, I want to log out from the app, so that I can use other account in my device. | 
| Us203 | View Personalized Timeline | High | Bruno |As an Authenticated User, I want to view a personalized timeline, so that I can see content that is aligned with my interests and activity.| 
| Us204 | View Profile   | High | Joana e Rodrigo |As an authenticated user, I want to be able to view my profile, so that I can see my personal information, my activity on the platform, and my account settings.  | 
| Us300      | Edit Post                     | High      |Dinis      | As a post author,  I want to edit my posts,  so that I can correct any mistakes or update the content as needed.                                       | 
| Us301       | Delete Post                   | High      |Dinis       | As a post author,  I want to delete my posts,  so that I can remove content that I no longer want to share.                                            | 
| US700     | Admin search user Accounts  | High      |  Joana        | As an administrator, I want to search for other users' accounts so that it can find all information about the user                                                               |
| US701       | Edit Users' accounts             | High      | Joana        |As an administrator, I want to edit users' accounts, so that I can moderate posts                                                                                                | 
| US702       | View users' account              | High      | Joana        | As an administrator, I want to be able to see users' profiles, so that I can see users' information                                                                              | 
| US227       |    Full-Text Search         | High      | Rodrigo      |As an administrator, I want to be able to Delete a user from the platform, so the account is deleted from the app                                                                | 


#### 1.2. Implemented Web Resources

> The following section describes the web resources that have been implemented in the vertical prototype. These resources correspond to the API endpoints required to support the user stories  

#### Module M01: Authentication  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: User logout | POST [/login](http://127.0.0.1:8000/login)|
| R02: User login| POST /logout |
| R03: User Registation| POST [/register](http://127.0.0.1:8000/register)|

#### Module M02: Users and Profiles

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Search for Users | GET [/search](http://127.0.0.1:8000/search)|
| R02: Edit User Profile | PUT /users/{userId}/profile/edit|
| R03: View Personalized timeline | GET [/user/privatefeed](http://127.0.0.1:8000/home/foryou)|
| R04: View Public Timeline | GET [/user/publicfeed](http://127.0.0.1:8000/home/public)|
| R05: View Profile| GET /user/{userId}/profile |

#### Module M03: User administration and static pages

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Search Users Accounts | GET /admin/user/search|
| R02: View User Account | GET /admin/user/search|
| R03: Edit User Account | PUT /admin/user/{userId}|


#### Module M04: Posts

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Create Post | POST [/users/{userId}/posts](http://127.0.0.1:8000/add-post)|
| R02: Edit Post | PUT /user/{userId}/posts/{postId} |

### 2. Prototype

> To start the Docker containers for the project, follow these steps:

1. Navigate to the root directory of the project:
2. Run the following command to start the containers using Docker Compose:
```docker compose up```


> User credentials necessary to test all features.

user

email : manuel@gmail.com

pass : manuelsecret

admin

admin@gmail.com

passe : adminsecret


> We can find the source code here [source code](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24155/-/tree/main/webapp?ref_type=heads).


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP24155, 25/11/2024
 
* Bruno Fortes, up202209730@up.pt
* Dinis Galvão, up202207217@up.pt 
* Joana Pimenta, up202206120@up.pt (editor)
* Rodrigo Ribeiro, up202206396@up.pt  