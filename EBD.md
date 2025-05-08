# EBD: Database Specification Component

> In this project delivery, we aim to plan a system that allows us to manage various interactions on our social network, Flick, such as, for example, profile updates, friendship management, interactions with posts, participations in group chats, and more. Data integrity and consistency are fundamental, especially in an environment like Flick, where multiple users can perform various operations simultaneously.

> The following articles will help us provide a more detailed planning of how the Flick social network's database will function, preventing future problems.

## A4: Conceptual Data Model

>  The creation of a conceptual data model has several goals for our project. Firstly, the model will serve as a blueprint that outlines the structure and relationships of the data within our social network, ensuring that everyone has a clear understanding of how the system will operate. This clarity helps identify potential issues early in the design process, reducing the risk of more complicated changes later.
Secondly, a conceptual data model facilitates effective communication among team members. By providing a visual representation of the data and its interconnections, we can ensure that everyone is aligned with the project’s goals and requirements.
Additionally, the model helps in establishing data integrity and consistency. By defining data types, constraints, and relationships, we can ensure that user interactions, such as friend requests, likes in posts, and comments, are accurately represented and managed.

### 1. Class diagram


![LBAW-Conceptual_Mod.drawio](uploads/971441fb0c502e4a2775af668f506a4a/LBAW-Conceptual_Mod.drawio.png)

### 2. Additional Business Rules
 

**BR01**: A user can send multiple friend requests to different users, and a user can receive friend requests from various users. However, a user can only send one friend request to each individual user.

**BR02**: A post can receive likes from different users, and a user can like various posts. However, each user can only like a specific post once.

**BR03**: The message can be sent to a user or can be sent to a group.

**BR04**: A user can react to multiple comments, and a comment can be reacted to by multiple users, but a user can only react once to a comment.

**BR05**: A group owner is also a member of a group.

**BR06**: A user can only send a friend request to someone who is not their friend.

**BR07**: A user cannot friend request themselves.

**BR08**: A post can receive flicks from different users, and a user can flick various posts. However, each user can only flick a specific post once.


---


## A5: Relational Schema, validation and schema refinement

>  A relational schema provides a clear framework for organizing data into tables with defined relationships, making it easier to manage and access user information, interactions, and content. This structure is essential for handling the complexity of a social network, where various entities (users, posts, comments, etc.) interact dynamically. The schema is also important, since validation rules within the schema ensure that data entered into the system adheres to predefined standards and constraints. This minimizes errors and inconsistencies thereby preserving the integrity of the database.
>  In a social network environment, transactional integrity is vital. With appropriate constraints, a relational schema ensures that operations — such as friend requests or post interactions — are executed reliably, maintaining a consistent state of the database.
>  These are the goals that our relational schema hopes to reach.

### 1. Relational Schema

| Relation | Reference |
|----------|-----------|
| R01 | user (**_id_**, username UK NN, password NN, name NN, email UK NN, age NN CK age>=13, profile_picture DF "/DefaultProfile") |
| R02 | post (**_id_**, author_id->user NN, content DF NULL, date NN CK data<=today, is_public DF True, title NN, description DF NULL, like_num DF 0 CK like_num>=0, flick_num DF 0 CK flick_num >=0, share_num DF 0 CK share_num >=0) |
| R03 | report (**_user_id_**->user, **_post_id_**->user, type NN, date NN) |
| R04 | comment (**_id_**, user_id -> user, post_id -> post, parent_id->comment DF NULL, content NN, date NN) |
| R05 | admin (**_user_id_** -> user, is_super DF FALSE) |
| R06 | message (**_id_**, content, date NN, sender_id -> user NN, receiver_id -> user, group_id->group) |
| R07 | group (**_id_**, owner_id->user UK NN, name NN) |
| R08 | tag (**_id_**, name NN) |
| R09 | notification (**_id_**, user_id->user UK NN, date NN CK date<=today) |
| R10 | banned_user (**_user_id_**->user NN, admin_id->admin NN) |
| R11 | message_notification (**_notification_id_** ->notification, user_id-> user) |
| R12 | group_notification (**_notification_id_** ->notification, group_id -> group, notification_type NN CK notification_type IN group_notification_types) |
| R13 | user_notification (**_notification_id_** ->notification, user_id->user_notification, notification_type NN CK notification_type IN user_notification_types) |
| R14 | post_notification (**_notification_id_** ->notification, post_id->post, notification_type NN CK notification_type IN post_notification_types) |
| R15 | friend_request (**_req_id_** -> user, **_rcv_id_**->user) |
| R16 | post_likes (**_user_id_** -> user, **_post_id_** -> post) |
| R17 | post_tag (**_post_id_** -> post, **_tag_id_** -> tag) |
| R18 | group_members (**_user_id_** -> user, **_group_id_** -> group) |
| R19 | flick_post (**_user_id_**->user, **_post_id_**->post) |
| R20 | block_friend (**_blocked_id_**->user, **_blocker_id_**->user) |
| R21 | share_post (**_post_id_**->post, **_user_id_**->user) |
| R22 | friend (**_user_id_**->user, **_friend_id_**->user) |
| R23 | react_comment (**_user_id_**->user, **_comment_id_**->comment) |
| R24 | group_invite (**_invited_id_**->user, **_group_id_**->group) |
| R25 | comment_like (**_user_id_**->user, **_comment_id_**->comment) |


* **Bold** = Private key
* **UK** = UNIQUE KEY
* **NN** = NOT NULL
* **DF** = DEFAULT
* **CK** = CHECK



### 2. Domains 

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| today	      | DATE DEFAULT CURRENT_DATE      |
| user_notification_type |ENUM (‘FRIEND REQUEST’, ’REQUEST ACCEPTED’ )|
|group_notification_types| ENUM (‘JOIN GROUP ‘,’LEAVE GROUP’, ’GROUP MESSAGE’, ’INVITED TO GROUP’)|
| post_notification_types | ENUM (‘POST LIKE’, ’POST COMMENT’, ’POST SHARE’, ’COMMENT LIKE’, ’POST FLICK’, ‘COMMENT REPLY’, ‘COMMENT REACT’) |


### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

|**Table R01** | user|
| --------------  | ---                |
| **Keys**        | {id} {username} {email}  |
| **Functional Dependencies:**      |
| FD0101          | {id} -> {username, password, name, email, age,profile_picture} |
| FD0102          |{username} -> {id, password, name, email, age,profile_picture} |
| F01D03             | {email} -> {id, username, password, name, age,profile_picture}              |
| **NORMAL FORM** | BCNF               |

|**Table R02** | post|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F02D01 |	{id} -> {author_id, content, date, is_public,    title, description, like_num, flick_num, share_num} |
| Normal Form  | BCNF |

|**Table R03** | report|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F03D01 |	{id} -> {reporter_id, post_id, date, type} |
| Normal Form  | BCNF |

|**Table R04** | comment|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F04D01 |	{id}-> {user_id, post_id, parent_id, content, type,date} |
| Normal Form  | BCNF |


|**Table R05** | admin|
|--------------|-----|
|**Keys** | {user_id} |
|**Functional Dependencies:** | |
| F05D01 |	{user_id}->{is_super} |
| Normal Form  | BCNF |

|**Table R06** | message|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F06D01 |	{id} -> {content, date, sender_id , receiver_id, group_id } |
| Normal Form  | BCNF |

|**Table R07** | group|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F07D01 |	{id} -> {group_owner, name} |
| Normal Form  | BCNF |

|**Table R08** | tag|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F08D01 |	{id} -> {name} |
| Normal Form  | BCNF |

|**Table R09** | notification|
|--------------|-----|
|**Keys** | {id} |
|**Functional Dependencies:** | |
| F09D01 |	{id} -> {user_id, date} |
| Normal Form  | BCNF |

|**Table R010** | banned_user|
|--------------|-----|
|**Keys** | {user_id,admin_id} |
|**Functional Dependencies:** |None |
| Normal Form  | BCNF |

| **Table R011**           | message_notification       |
|--------------------------|----------------------------|
| **Keys**                 | {(notification_id, user_id)} |
| **Functional Dependencies** | F11D01: {(notification_id, user_id)} -> (notification_id, user_id) |
| **Normal Form**          | BCNF                       |

|**Table R012** | group_notification|
|--------------|-----|
|**Keys** | { notification_id } |
|**Functional Dependencies:** | |
| F12D01 |	{ notification_id }->{group_id, notification_type} |
| Normal Form  | BCNF |

|**Table R013** | user_notification|
|--------------|-----|
|**Keys** | { notification_id} |
|**Functional Dependencies:** | |
| F13D01 |	{notification_id}->{user_id, notification_type} |
| F13D02 |	{user_id}->{notification_id, notification_type} |
| Normal Form  | BCNF |

|**Table R014** | post_notification|
|--------------|-----|
|**Keys** | { notification_id} |
|**Functional Dependencies:** | |
| F14D01 |	{ notification_id}->{post_id, notification_type} |
| Normal Form  | BCNF |

|**Table R015** | friend_request|
|--------------|-----|
|**Keys** | {req_id, rcv_id} |
|**Functional Dependencies:** | None | 
| Normal Form  | BCNF |

|**Table R016** | post_likes|
|--------------|-----|
|**Keys** | {user_id, post_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R017** | post_tag|
|--------------|-----|
|**Keys** | {post_id, tag_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R018** | group_members|
|--------------|-----|
|**Keys** | {user_id, group_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R019** | flick_post|
|--------------|-----|
|**Keys** | {user_id, post_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R020** | block_friend|
|--------------|-----|
|**Keys** | {blocked_id, blocker_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R021** | share_post|
|--------------|-----|
|**Keys** | {post_id, user_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R022** | friend|
|--------------|-----|
|**Keys** | {user_id, friend_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R023** | react_comment|
|--------------|-----|
|**Keys** | {user_id, comment_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R024** | group_invite|
|--------------|-----|
|**Keys** | {invited_id,group_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

|**Table R025** | comment_like|
|--------------|-----|
|**Keys** | {user_id, comment_id} |
|**Functional Dependencies:** | None |
| Normal Form  | BCNF |

The Boyce–Codd Normal Form (BCNF) is achieved when, for every functional dependency in a table, the left side of the dependency is a superkey. This ensures that no partial dependencies exist, thereby eliminating redundancy and preventing update anomalies.

**Table R01** user:

- Primary keys {id}, {username}, and {email} uniquely determine all other attributes (password, name, age,profile_picture), ensuring that no attribute is dependent on only part of a primary key. This table satisfies BCNF.

**Table R02** post:

- Primary key {id} uniquely determines all attributes (author_id, content, date, is_public, title, description, like_num, flick_num, share_num). No partial dependencies exist, making the table compliant with BCNF.

**Table R03** report:

- Primary key {id} uniquely determines other attributes (reporter_id, post_id, date, type). Each attribute is fully dependent on the primary key, meeting BCNF.

**Table R04** comment:

- Primary key {id} uniquely determines all attributes (user_id, post_id, parent_id, content, date). There are no partial dependencies, satisfying BCNF.

**Table R05** admin:

- Primary key {user_id} uniquely determines the attribute is_super, with no partial dependencies. This table is in BCNF.

**Table R06** message:

- Primary key {id} uniquely determines all other attributes (content, date, sender_id, receiver_id, group_id). There are no partial dependencies, fulfilling BCNF.

**Table R07** group:

- Primary key {id} uniquely determines group_owner and name, with no partial dependencies. This table complies with BCNF.

**Table R08** tag:

- Primary key {id} uniquely determines name. All dependencies are on the entire key, satisfying BCNF.

**Table R09** notification:

- Primary key {id} uniquely determines all attributes (user_id, date), ensuring BCNF compliance with no partial dependencies.

**Table R10** banned_user:

- Composite primary key {user_id, admin_id} has no additional attributes to determine, making it compliant with BCNF.

**Table R11** message_notification:

- Primary key {notification_id} uniquely determines user_id. There are no partial dependencies, ensuring BCNF compliance.

**Table R12** group_notification:

- Primary key {notification_id} uniquely determines group_id and notification_type, meeting BCNF requirements.

**Table R13** user_notification:

- Primary key {notification_id} uniquely determines user_id and notification_type. There are no partial dependencies, so this table is in BCNF.

**Table R14** post_notification:

- Primary key {notification_id} uniquely determines post_id and notification_type, making the table compliant with BCNF.

**Table R15** friend_request:

- Composite primary key {req_id, rcv_id} has no other attributes to determine, satisfying BCNF.

**Table R16** post_likes:

- Composite primary key {user_id, post_id} has no other attributes to determine, ensuring BCNF compliance.

**Table R17** post_tag:

- Composite primary key {post_id, tag_id} has no other attributes to determine, meeting BCNF requirements.

**Table R18** group_members:

- Composite primary key {user_id, group_id} has no additional attributes to determine, satisfying BCNF.

**Table R19** flick_post:

- Composite primary key {user_id, post_id} has no further attributes to determine, ensuring BCNF compliance.

**Table R20** block_friend:

- Composite primary key {blocked_id, blocker_id} has no other attributes to determine, satisfying BCNF.

**Table R21** share_post:

- Composite primary key {post_id, user_id} has no other attributes to determine, meeting BCNF.

**Table R22** friend:

- Composite primary key {user_id, friend_id} has no additional attributes to determine, ensuring BCNF compliance.

**Table R23** react_comment:

- Composite primary key {user_id, comment_id} has no further attributes to determine, satisfying BCNF.

**Table R24** group_invite:

- Composite primary key {invited_id, group_id} has no additional attributes to determine, ensuring BCNF compliance.

**Table R25** comment_like:

- Composite primary key {user_id, comment_id} has no further attributes to determine, meeting BCNF requirements.

Since  all tables in the schema already satisfy BCNF requirements, no additional changes are needed to convert the schema to BCNF.

---


## A6: Indexes, triggers, transactions and database population

> In this artifact the goal of the indexes is to help us optimize data retrieval speed for commonly queried fields and enhance the performance of frequent operations, such as user searches, post and comment retrieval, and notification lookups.
The trigger goal is to help us enforce data integrity, maintain consistency across tables, and automate business logic within the database. The transactions have the goal of helping us ensure that multistep operations across the database maintain atomicity, consistency, isolation, and durability (ACID properties), especially in concurrent environments and finally the database population, with the goal of providing meaningful test data for system testing, load testing, and realistic scenario simulations.

### 1. Database Workload

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | user 	     | 10K	|10/day |
| R02                |post 	     | 100k	| 1k/day |
| R03                |report         |  1 k	 | 50/day|
| R04                | comment 	| 100k	| 5k/day |
| R05                | admin	| 100	| 1/week |
| R06                | message |	100 K |	1K/day |
| R07                | group | 10k |	100/day |
| R08                | tag |	100 |	1/month
| R09                | notifications |	80k |	100k/day |
| R11                | message_Notification |	50k	| 1k/day |
| R12                | group_notification |	10k |	1k/day |
| R13                | user_notification |	5k	| 500/day |
| R14                | post_notification |	10K |	1k/day |
| R15                | friend_request 	| 1k	| 10/day |
| R16                | post_likes 	| 100k	| 10k/day |
| R17                | post_tag 	| 100k	| 1k/day |
| R18                | group_members |	1k	| 10/day |
| R19                | flick_post	| 10k |	100/day |
| R20                | remove_Admin	| 10	| 1/day |
| R21                | block_friend	|100	|1/day |
| R22                | share_post |	10k |	100/day |
| R23                | friend	| 1k	| 1/day       | 
| R24                | group_invite | 100k | 1k/day |
| R25                | comment_like | 500k | 10k/day |



### 2. Proposed Indices

#### 2.1. Performance Indices
 

<table>
    <tr>
        <th>Index</th>
            <td>IDX01</td>
        </tr>
        <tr>
            <th>Index relation</th>
            <td>notification</td>
        </tr>
        <tr>
            <th>Index attribute</th>
            <td>user_id</td>
        </tr>
        <tr>
            <th>Index type</th>
            <td>hash</td>
        </tr>
        <tr>
            <th>Cardinality</th>
            <td>medium</td>
        </tr>
        <tr>
            <th>Clustering</th>
            <td>no</td>
        </tr>
        <tr>
            <th>Justification</th>
            <td>The notification table is significantly large, and various queries across different features (such as comments, posts, and groups) need to efficiently retrieve notifications related to specific users. These queries often rely on exact matches for user_id to quickly identify the user being notified. This exact matches for user_id in notification queries make hash indexes particularly well-suited for this scenario. </td>
        </tr>
        <tr>
            <th>SQL Code</th>
            <td>
                <pre><code class="sql">
CREATE INDEX notification_date_index ON notification using hash(user_id);
                </code></pre>
            </td>
        </tr>
</table>      

<table>
    <tr>
        <th>Index</th>
            <td>IDX02</td>
        </tr>
        <tr>
            <th>Index relation</th>
            <td>post</td>
        </tr>
        <tr>
            <th>Index attribute</th>
            <td>author_id,date</td>
        </tr>
        <tr>
            <th>Index type</th>
            <td>bTree</td>
        </tr>
        <tr>
            <th>Cardinality</th>
            <td>High for author_id , moderated for date</td>
        </tr>
        <tr>
            <th>Clustering</th>
            <td>no</td>
        </tr>
        <tr>
            <th>Justification</th>
            <td>This composite B-tree index supports efficient retrieval of posts by author_id and ordered by date. This is useful for queries fetching recent posts by a specific user, optimizing for both equality and ordering. The index is highly efficient for filtering by author_id while also providing fast sorting on date.</td>
        </tr>
        <tr>
            <th>SQL Code</th>
            <td>
                <pre><code class="sql">
CREATE INDEX idx_author_id_date ON posts (author_id, date);
                </code></pre>
            </td>
        </tr>
</table>    

<table>
    <tr>
        <th>Index</th>
            <td>IDX03</td>
        </tr>
        <tr>
            <th>Index relation</th>
            <td>comment</td>
        </tr>
        <tr>
            <th>Index attribute</th>
            <td>post_id,date</td>
        </tr>
        <tr>
            <th>Index type</th>
            <td>bTree</td>
        </tr>
        <tr>
            <th>Cardinality</th>
            <td>medium</td>
        </tr>
        <tr>
            <th>Clustering</th>
            <td>yes</td>
        </tr>
        <tr>
            <th>Justification</th>
            <td>The goal is to create a clustered index that groups comments by the same post_id. This setup makes it faster to retrieve all comments for a specific post. By using a B-tree structure, we can also ensure that the comments are ordered by their creation date. This combination allows for quick access to comments related to a post while presenting them in the correct chronological order.</td>
        </tr>
        <tr>
            <th>SQL Code</th>
            <td>
                <pre><code class="sql">
CREATE INDEX idx_comments_post_date ON comments (post_id, date);
CLUSTER comments USING idx_comments_post_date;
                </code></pre>
            </td>
        </tr>
</table>    


#### 2.2. Full-text Search Indices 

 

<table>
    <tr>
        <th>Index</th>
            <td>IDX05</td>
        </tr>
        <tr>
            <th>Index relation</th>
            <td>posts</td>
        </tr>
        <tr>
            <th>Index attribute</th>
            <td>description,title</td>
        </tr>
        <tr>
            <th>Index type</th>
            <td>Gin</td>
        </tr>
        <tr>
            <th>Cardinality</th>
            <td>Low</td>
        </tr>
        <tr>
            <th>Clustering</th>
            <td>no</td>
        </tr>
        <tr>
            <th>Justification</th>
            <td>To enable full-text search for posts based on their description and title, a GIN index is appropriate, as the indexed fields are not expected to change frequently.</td>
        </tr>
        <tr>
            <th>SQL Code</th>
            <td>
                <pre><code class="sql">
ALTER TABLE post ADD COLUMN tsvectors TSVECTOR;

CREATE FUNCTION post_search_update() RETURNS TRIGGER AS $$

BEGIN IF TG_OP = 'INSERT' THEN 
  NEW.tsvectors = ( setweight(to_tsvector('portuguese', NEW.title), 'A') ||     
 setweight(to_tsvector('portuguese', NEW. description), 'B') ); 
END IF;

IF TG_OP = 'UPDATE' THEN

IF (NEW.title <> OLD.title OR NEW. description <> OLD. description) THEN
 NEW.tsvectors = 
( setweight(to_tsvector('portuguese', NEW.title), 'A') || setweight(to_tsvector('portuguese', NEW. description), 'B') 
);
 END IF;
 END IF;
 RETURN NEW; 
END $$ LANGUAGE plpgsql;
CREATE TRIGGER post_search_update 
BEFORE INSERT OR UPDATE ON post
 FOR EACH ROW 
EXECUTE PROCEDURE post_search_update();

CREATE INDEX search_post ON post USING GIN (tsvectors);
                </code></pre>
            </td>
        </tr>
</table>


### 3. Triggers
   

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER01</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Logged users must be over 13 years old</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION enforce_age_requirement() 
RETURNS TRIGGER AS $$  
BEGIN  
    IF NEW.age < 13 THEN 
        RAISE EXCEPTION 'Users must be at least 13 years old to register.';  
    END IF;  
    RETURN NEW;  
END;  
$$ LANGUAGE plpgsql;  

CREATE TRIGGER enforce_age_on_insert  
BEFORE INSERT ON user  
FOR EACH ROW 
EXECUTE FUNCTION enforce_age_requirement(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER02</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Date of post must be less than current date</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION validate_post_date()  
RETURNS TRIGGER AS $$  
BEGIN  
    IF NEW.date > CURRENT_DATE THEN 
        RAISE EXCEPTION 'Post date cannot be in the future.'; 
    END IF; 
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql; 

CREATE TRIGGER validate_post_date_on_insert 
BEFORE INSERT ON post 
FOR EACH ROW 
EXECUTE FUNCTION validate_post_date(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER03</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Automatically update like_num counts when users interact with posts</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION increment_like_count() 
RETURNS TRIGGER AS $$ 
BEGIN 
    UPDATE post SET like_num = like_num + 1 WHERE id = NEW.post_id;  
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql;  

CREATE TRIGGER after_like_insert  
AFTER INSERT ON post_likes  
FOR EACH ROW  
EXECUTE FUNCTION increment_like_count(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER04</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Automatically update share_num counts when users share a post</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION increment_share_count() 
RETURNS TRIGGER AS $$ 
BEGIN 
    UPDATE post SET share_num = share_num + 1 WHERE id = NEW.post_id;  
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql;  

CREATE TRIGGER after_share_insert  
AFTER INSERT ON share_post  
FOR EACH ROW  
EXECUTE FUNCTION increment_share_count(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER05</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Automatically update flick_num counts when users flick with a post</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION increment_flick_count() 
RETURNS TRIGGER AS $$ 
BEGIN 
    UPDATE post SET flick_num = flick_num + 1 WHERE id = NEW.post_id;  
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql;  

CREATE TRIGGER after_flick_insert  
AFTER INSERT ON flick_post  
FOR EACH ROW  
EXECUTE FUNCTION increment_flick_count(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER06</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications for post authors when their posts receive likes, comments, shares, or flicks</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION create_interaction_notification() 
RETURNS TRIGGER AS $$ 
DECLARE 
    notification_type TEXT; 
BEGIN 
    IF TG_TABLE_NAME = 'post_likes' THEN 
        notification_type := 'POST LIKE'; 
    ELSIF TG_TABLE_NAME = 'comment' THEN 
        notification_type := 'POST COMMENT'; 
    ELSIF TG_TABLE_NAME = 'share_post' THEN 
        notification_type := 'POST SHARE'; 
    ELSIF TG_TABLE_NAME = 'flick_post' THEN 
        notification_type := 'POST FLICK'; 
    ELSE 
        RAISE EXCEPTION 'Unsupported notification type for table %', TG_TABLE_NAME; 
    END IF;  
    INSERT INTO notifications (user_id, date) 
    VALUES  ( 
        (SELECT author_id FROM post WHERE id = NEW.post_id), 
        CURRENT_DATE  
    );  
    INSERT INTO post_notification (notification_id, post_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        NEW.post_id,  
        notification_type 
    );  
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_on_like 
AFTER INSERT ON post_likes 
FOR EACH ROW 
EXECUTE FUNCTION create_interaction_notification(); 

CREATE TRIGGER notify_on_comment 
AFTER INSERT ON comment 
FOR EACH ROW 
EXECUTE FUNCTION create_interaction_notification(); 

CREATE TRIGGER notify_on_share 
AFTER INSERT ON share_post 
FOR EACH ROW 
EXECUTE FUNCTION create_interaction_notification(); 

CREATE TRIGGER notify_on_flick 
AFTER INSERT ON flick_post 
FOR EACH ROW 
EXECUTE FUNCTION create_interaction_notification(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER07</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications for group owner when someone joins the group</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_group_join() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES ((SELECT owner_id FROM "group" WHERE id = NEW.group_id), CURRENT_DATE); 
    INSERT INTO group_notification (notification_id, group_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        NEW.group_id,  
        'JOIN GROUP' 
     );  
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_group_join 
AFTER INSERT ON group_members 
FOR EACH ROW 
EXECUTE FUNCTION notify_on_group_join(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER08</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications for group owner when someone leaves the group</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_group_leave() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES ((SELECT owner_id FROM "group" WHERE id = OLD.group_id), CURRENT_DATE); 
    INSERT INTO group_notification (notification_id, group_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        OLD.group_id,  
        'LEAVE GROUP' 
     );  
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_group_leave 
AFTER DELETE ON group_members 
FOR EACH ROW 
EXECUTE FUNCTION notify_on_group_leave(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER09</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when user receives a friend request</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_friend_request() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.rcv_id, CURRENT_DATE); 
    INSERT INTO user_notification (notification_id, user_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        NEW.rcv_id, 
        'FRIEND REQUEST' 
     ); 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_friend_request 
AFTER INSERT ON friend_request 
FOR EACH ROW 
EXECUTE FUNCTION notify_on_friend_request(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER10</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when user has a friend request accepted</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_friend_request_accept() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.req_id, CURRENT_DATE); 
    INSERT INTO user_notification (notification_id, user_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        NEW.req_id,  
        'REQUEST ACCEPTED' 
    ); 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_friend_request_accept 
AFTER INSERT ON friend  
FOR EACH ROW 
EXECUTE FUNCTION notify_on_friend_request_accept(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER11</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when user is invited to a group</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_group_invite() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.user_id, CURRENT_DATE); 
    INSERT INTO group_notification (notification_id, group_id, notification_type) 
    VALUES ( 
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        NEW.group_id, 
        'INVITED TO GROUP' 
    ); 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_on_group_invite 
AFTER INSERT ON group_invite 
FOR EACH ROW 
WHEN (NEW.group_id IS NOT NULL) 
EXECUTE FUNCTION notify_on_group_invite(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER12</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when a user’s comment is liked</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_comment_like() 
RETURNS TRIGGER AS $$ 
BEGIN  
    INSERT INTO notifications (user_id, date) 
    VALUES ((SELECT user_id FROM comment WHERE id = NEW.comment_id), CURRENT_DATE); 

    INSERT INTO post_notification (notification_id, post_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        (SELECT post_id FROM comment WHERE id = NEW.comment_id), 
        'COMMENT LIKE'  
    );  
    RETURN NEW;  
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_on_comment_like 
AFTER INSERT ON comment_like 
FOR EACH ROW 
EXECUTE FUNCTION notify_on_comment_like(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER13</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when a user’s comment is replied</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_comment_reply() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF NEW.parent_id IS NOT NULL THEN 
        INSERT INTO notifications (user_id, date) 
        VALUES ((SELECT user_id FROM comment WHERE id = NEW.parent_id), CURRENT_DATE); 

        INSERT INTO post_notification (notification_id, post_id, notification_type) 
        VALUES ( 
            (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
            (SELECT post_id FROM comment WHERE id = NEW.parent_id), 
            'COMMENT REPLY' 
        ); 
    END IF; 
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_on_comment_reply 
AFTER INSERT ON comment 
FOR EACH ROW WHEN (NEW.parent_id IS NOT NULL) 
EXECUTE FUNCTION notify_on_comment_reply(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER14</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when user receives a message</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_message_received() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.receiver_id, CURRENT_DATE); 

    INSERT INTO message_notification (notification_id) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))) 
    ); 

    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_on_message_received 
AFTER INSERT ON message 
FOR EACH ROW 
WHEN (NEW.receiver_id IS NOT NULL) 
EXECUTE FUNCTION notify_on_message_received(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER15</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Generate notifications when user receives a group message</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION notify_on_group_message() 
RETURNS TRIGGER AS $$ 
DECLARE 
    member RECORD; 
BEGIN 
    IF NEW.group_id IS NOT NULL THEN 
        FOR member IN SELECT user_id FROM group_members WHERE group_id = NEW.group_id  
        LOOP 
            INSERT INTO notifications (user_id, date) 
            VALUES (member.user_id, CURRENT_DATE); 

            INSERT INTO group_notification (notification_id, group_id, notification_type) 
            VALUES ( 
                (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
                NEW.group_id, 
                'GROUP MESSAGE' 
            ); 
        END LOOP; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_on_group_message 
AFTER INSERT ON message 
FOR EACH ROW WHEN (NEW.group_id IS NOT NULL) 
EXECUTE FUNCTION notify_on_group_message(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER16</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Restricting duplicate friend requests</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION prevent_duplicate_friend_requests() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS ( 
        SELECT 1 FROM friend_request 
        WHERE req_id = NEW.req_id AND rcv_id = NEW.rcv_id  
    ) THEN 
        RAISE EXCEPTION 'Duplicate friend request: You have already sent a friend request to this user.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER prevent_duplicate_friend_requests 
BEFORE INSERT ON friend_request 
FOR EACH ROW 
EXECUTE FUNCTION prevent_duplicate_friend_requests(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER17</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Restricting duplicate likes on a post</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION prevent_duplicate_post_likes() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS ( 
        SELECT 1 FROM post_likes 
        WHERE user_id = NEW.user_id AND post_id = NEW.post_id 
    ) THEN 
        RAISE EXCEPTION 'Duplicate like: You have already liked this post.';  
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER prevent_duplicate_post_likes 
BEFORE INSERT ON post_likes 
FOR EACH ROW 
EXECUTE FUNCTION prevent_duplicate_post_likes(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER18</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Messages can be sent to a user or a group, never both</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION enforce_message_recipient() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF (NEW.receiver_id IS NOT NULL AND NEW.group_id IS NOT NULL) OR  
        (NEW.receiver_id IS NULL AND NEW.group_id IS NULL) THEN 
        RAISE EXCEPTION 'Message must be sent to either a user or a group, but not both.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER enforce_message_recipient 
BEFORE INSERT ON message 
FOR EACH ROW 
EXECUTE FUNCTION enforce_message_recipient(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER19</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>A user can only send friend requests to non-friends</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION prevent_request_to_existing_friend() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS (  
        SELECT 1 FROM friend 
        WHERE (user_id = NEW.req_id AND friend_id = NEW.rcv_id) OR 
              (user_id = NEW.rcv_id AND friend_id = NEW.req_id)  
    ) THEN  
        RAISE EXCEPTION 'Cannot send friend request: You are already friends with this user.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER prevent_request_to_existing_friend 
BEFORE INSERT ON friend_request 
FOR EACH ROW EXECUTE FUNCTION prevent_request_to_existing_friend(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER20</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>A user can not send a friend request to himself</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION prevent_self_friend_request() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF NEW.req_id = NEW.rcv_id THEN 
        RAISE EXCEPTION 'Invalid friend request: You cannot send a friend request to yourself.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER prevent_self_friend_request 
BEFORE INSERT ON friend_request 
FOR EACH ROW 
EXECUTE FUNCTION prevent_self_friend_request(); 
            </code></pre>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Trigger</th>
        <td>TRIGGER21</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>A user can not flick a post more than one time</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
CREATE OR REPLACE FUNCTION prevent_duplicate_post_flicks() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS ( 
        SELECT 1 FROM flick_post 
        WHERE user_id = NEW.user_id AND post_id = NEW.post_id  
    ) THEN 
        RAISE EXCEPTION 'Duplicate flick: You have already flicked this post.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER prevent_duplicate_post_flicks 
BEFORE INSERT ON flick_post 
FOR EACH ROW 
EXECUTE FUNCTION prevent_duplicate_post_flicks(); 
            </code></pre>
        </td>
    </tr>
</table>

### 4. Transactions
 
> Transactions are essential for ensuring data integrity, as they guarantee that all necessary operations are executed as a single atomic unit of work. This prevents inconsistencies or corruption of data in the event of failures, allowing the system to maintain a valid state even in the face of errors.  



<table>
    <tr>
        <th>Transition</th>
        <td>TRANS01</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>When a user blocks another, the request should be canceled, or we can remove them from the friend list</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>In order to handle the process of blocking a user by canceling pending friend requests or removing the friendship if it exists, we can use a transaction to ensure data consistency, so if any part of the process fails, no partial updates occur.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Read committed</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;
set transaction isolation level read committed;

delete FROM friend_request 
where user_id = :blocker_id AND friend_id = :blocked_user_id;

delete FROM friend 
where (user_id = :blocker_id AND friend_id = :blocked_user_id) 
   OR (user_id = :blocked_user_id AND friend_id = :blocker_id);

delete FROM post_likes 
where user_id = :blocked_user_id 
AND post_id IN (SELECT post_id FROM post where user_id = :blocker_id);

insert INTO block_friend (user_id, blocker_id) 
values (:blocked_user_id, :blocker_id);

End transaction;
            </code></pre>
        </td>
    </tr>
</table>      


<table>
    <tr>
        <th>Transition</th>
        <td>TRANS02</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>When a group is created we can add a user while creating</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>When a user is creating a group and adding a member during creation requires atomicity to ensure consistency. When both actions are combined in a single transaction, we can ensure that the group creation and user addition either succeed together or fail together. This prevents issues where a group could be created without an initial user due to partial completion, maintaining integrity by linking the group and its initial members from the start.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Read committed</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;

set transaction isolation level read committed;

insert into group (owner_id, name)
values (:owner_id, :group_name)
returning id into group_id;

insert into group_member (user_id, group_id)
values (:user_id, group_id);

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 


<table>
    <tr>
        <th>Transition</th>
        <td>TRANS03</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Remove a member of a group</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>When a member is removed from a group, it is essential to ensure that the operation is completed atomically to maintain the integrity of group membership records. Using a transaction guarantees that the removal of the member is consistent and that any related changes are also executed successfully. This ensures that the group’s state reflects the removal accurately across the application.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Read committed</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;

set transaction isolation level read committed;

Delete from group_member
where user_id = :user_id and group_id = :group_id;

Delete from group
where owner_id = :owner_id and name = :group_name;

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 


<table>
    <tr>
        <th>Transition</th>
        <td>TRANS04</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Update user information</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>This transaction ensures that when updating a user's profile information, it maintains data consistency, preventing conflicts with other transactions that might try to read or modify the same data simultaneously. The Repeatable Read isolation level is chosen to prevent any non-repeatable reads, ensuring that the user data remains consistent for the duration of the transaction.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Repeatable read</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;

set transaction isolation level repeatable read;

Select id into :user_id
from user
where user = :user_id;

IF user_id is not null THEN
update user
set email = :new_email
name = :new_name
where user_id = :user_id;
END IF;

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 


<table>
    <tr>
        <th>Transition</th>
        <td>TRANS05</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Report a post by a user</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>Reporting a post is a crucial function that allows users to ban inappropriate content. To do that we can use a transaction that verifies that both the user and the post exist before proceeding, ensuring data consistency. The chosen isolation level, Read committed, allows only committed data to be read, avoiding issues with uncommitted changes and reducing the chance of errors.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Read committed</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;

set transaction isolation level read committed;

Select id into :user_id
from user
where user = :user_id;

Select id into :post_id
from post
where post = :post_id;

IF user_id is not null and post_id is not null THEN
insert into report (user_id, post_id, type, date)
values (:user_id, :post_id, :report_type, CURRENT_TIMESTAMP);
END IF;

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 


<table>
    <tr>
        <th>Transition</th>
        <td>TRANS06</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Accept a friend request</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>This transaction is crucial for maintaining the integrity of the friend request system. By accepting a friend request, we need to update both users' friendship statuses simultaneously. Using a transaction ensures that both updates are executed together, preventing situations where one user's status is updated while the other is not, which could lead to inconsistencies in the application. The Repeatable Read isolation level ensures that any data read during the transaction remains consistent, protecting against anomalies if other transactions are concurrently modifying the same data.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Repeatable read</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
begin transaction;

set transaction isolation level repeatable read;

insert into friend (user_id, friend_id)
values (:user_id, :friend_id);

Delete from friend_request
where user_id = :user_id and friend_id = :friend_id;

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 


<table>
    <tr>
        <th>Transition</th>
        <td>TRANS07</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Accept a friend request notification</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>This transaction is essential to ensure that when a user accepts a friend request, the corresponding entries in the friend_request and friend tables are updated correctly. It ensures that the friendship is established while simultaneously removing the friend request, preventing any future confusion or duplicate requests. The use of the Repeatable Read isolation level prevents inconsistencies during the transaction, ensuring that the data being read remains stable throughout the process, thereby preserving the integrity of the data involved.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Repeatable Read</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
begin transaction;

set transaction isolation level repeatable read;

Delete from friend_request
where user_id = :user_id and friend_id = :friend_id;

insert into friend (user_id, friend_id)
values (:user_id, :friend_id);

insert into user_notification (user_id, date)
values (:user_id, CURRENT_TIMESTAMP); 

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 

<table>
    <tr>
        <th>Transition</th>
        <td>TRANS08</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Remove a post</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>Deleting a post and its related records in a single transaction ensures that no associated records are left orphaned, which could otherwise lead to data inconsistency and clutter in the database. This transaction prevents issues where related data might remain even after the post is deleted, which could create confusion for users and inefficiency in data storage. Using the Serializable isolation level guarantees that no other transactions interfere with the process while it’s executing, preserving database integrity and ensuring a seamless user experience.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Serializable</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;

set transaction isolation level serializable;

Delete from post_likes
where user_id = :user_id and post_id = :post_id;

Delete from post_notification
where post_id = :post_id and notification_id = :notification_id;

Delete from comment
where post_id = :post_id;

Delete from post
where id = :post_id;

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 

<table>
    <tr>
        <th>Transition</th>
        <td>TRANS09</td>
    </tr>
    <tr>
        <th>Description</th>
        <td>Delete a user account</td>
    </tr>
    <tr>
        <th>Justification</th>
        <td>When a user decides to delete their account, it’s crucial to remove all data associated with them, including their posts, comments, friend relationships, group memberships, and other linked records. This approach maintains data integrity by ensuring no orphaned data remains in the system, which could otherwise cause confusion, occupy unnecessary storage, and disrupt the functionality of other features. By using the Serializable isolation level, the transaction ensures that all deletions occur without interference from other concurrent operations, which prevents any inconsistent or partial deletions and guarantees a complete and clean removal of the user's presence from the system.</td>
    </tr>
    <tr>
        <th>Isolation level</th>
        <td>Serializable</td>
    </tr>
    <tr>
        <th>SQL Code</th>
        <td>
            <pre><code class="sql">
Begin transaction;

set transaction isolation level serializable;

Delete from post 
where user_id = :user_id;

Delete from comment
where user_id = :user_id;

Delete from post_likes
where user_id = :user_id;

Delete from post_notification
where user_id = :user_id;


Delete from friend
where user_id = :user_id or friend_id = :user_id;

Delete from message
where sender_id = :user_id or receiver_id = :user_id;

Delete from group_member
where user_id = :user_id;

Delete from user 
where id = :user_id;

End transaction;
            </code></pre>
        </td>
    </tr>
</table> 


## Annex A. SQL Code


### A.1. Database schema

```
CREATE SCHEMA IF NOT EXISTS lbaw24155;
SET search_path TO lbaw24155;

DROP TYPE IF EXISTS user_notification_type CASCADE;
DROP TYPE IF EXISTS group_notification_types CASCADE;
DROP TYPE IF EXISTS post_notification_types CASCADE;

DROP TABLE IF EXISTS post_tag CASCADE;
DROP TABLE IF EXISTS post_likes CASCADE;
DROP TABLE IF EXISTS group_members CASCADE;
DROP TABLE IF EXISTS flick_post CASCADE;
DROP TABLE IF EXISTS block_friend CASCADE;
DROP TABLE IF EXISTS share_post CASCADE;
DROP TABLE IF EXISTS friend CASCADE;
DROP TABLE IF EXISTS report CASCADE;
DROP TABLE IF EXISTS comment CASCADE;
DROP TABLE IF EXISTS admin CASCADE;
DROP TABLE IF EXISTS message_notification CASCADE;
DROP TABLE IF EXISTS group_notification CASCADE;
DROP TABLE IF EXISTS user_notification CASCADE;
DROP TABLE IF EXISTS post_notification CASCADE;
DROP TABLE IF EXISTS friend_request CASCADE;
DROP TABLE IF EXISTS banned_user CASCADE;
DROP TABLE IF EXISTS message CASCADE;
DROP TABLE IF EXISTS notifications CASCADE;
DROP TABLE IF EXISTS tag CASCADE;
DROP TABLE IF EXISTS groups CASCADE;
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS users CASCADE;
DROP TABLE IF EXISTS group_invite CASCADE;
DROP TABLE IF EXISTS react_comment CASCADE;
DROP TABLE IF EXISTS comment_like CASCADE;

DO $$ BEGIN
    CREATE TYPE user_notification_type AS ENUM ('FRIEND REQUEST', 'REQUEST ACCEPTED');
EXCEPTION
    WHEN duplicate_object THEN null;
END $$;

DO $$ BEGIN
    CREATE TYPE group_notification_types AS ENUM ('JOIN GROUP', 'LEAVE GROUP', 'INVITED TO GROUP', 'GROUP MESSAGE');
EXCEPTION
    WHEN duplicate_object THEN null;
END $$;

DO $$ BEGIN
    CREATE TYPE post_notification_types AS ENUM ('POST LIKE', 'POST COMMENT', 'POST SHARE', 'COMMENT LIKE', 'POST FLICK', 'COMMENT REPLY', 'COMMENT REACT');
EXCEPTION
    WHEN duplicate_object THEN null;
END $$;

-- Using `users` and `groups` instead of `user` and `group` because they are reserved keywords in PostgreSQL.

-- Define tables
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(50) NOT NULL UNIQUE,
    age INT NOT NULL
);

CREATE TABLE groups (
    id SERIAL PRIMARY KEY,
    owner_id INTEGER REFERENCES users(id),
    name VARCHAR(50) NOT NULL
);

CREATE TABLE post (
    id SERIAL PRIMARY KEY,
    author_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content TEXT DEFAULT NULL,
    date TIMESTAMP NOT NULL,
    is_public BOOLEAN DEFAULT TRUE,
    title VARCHAR(100) NOT NULL,
    description TEXT DEFAULT NULL,
    like_num INT DEFAULT 0 CHECK (like_num >= 0),
    flick_num INT DEFAULT 0 CHECK (flick_num >= 0),
    share_num INT DEFAULT 0 CHECK (share_num >= 0)
);

CREATE TABLE report (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE,  
    type VARCHAR(50) NOT NULL, 
    date TIMESTAMP NOT NULL  
);

CREATE TABLE comment (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    parent_id INT DEFAULT NULL REFERENCES comment(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    date TIMESTAMP NOT NULL
);

CREATE TABLE admin (
    user_id INT NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,  
    is_super BOOLEAN DEFAULT FALSE  
);

CREATE TABLE message (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    date TIMESTAMP NOT NULL,
    sender_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    receiver_id INT REFERENCES users(id) ON DELETE CASCADE,
    group_id INT REFERENCES groups(id) ON DELETE CASCADE
);

CREATE TABLE tag (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE notifications (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    date TIMESTAMP NOT NULL
);

CREATE TABLE banned_user (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    admin_id INT NOT NULL REFERENCES admin(user_id) ON DELETE CASCADE
);

CREATE TABLE message_notification (
    notification_id INT NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE  
);

CREATE TABLE group_notification (
    notification_id INT NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,
    group_id INT NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
    notification_type group_notification_types NOT NULL
);

CREATE TABLE user_notification (
    notification_id INT NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    notification_type user_notification_type NOT NULL
);

CREATE TABLE post_notification (
    notification_id INT NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE friend_request (
    req_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    rcv_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE post_likes (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, post_id)
);

CREATE TABLE post_tag (
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    tag_id INT NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    PRIMARY KEY (post_id, tag_id)
);

CREATE TABLE group_members (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    group_id INT NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, group_id)
);

CREATE TABLE flick_post (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, post_id)
);

CREATE TABLE block_friend (
    blocked_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    blocker_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (blocked_id, blocker_id)
);

CREATE TABLE share_post (
    post_id INT NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (post_id, user_id)
);

CREATE TABLE friend (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    friend_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, friend_id)
);

CREATE TABLE react_comment (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    comment_id INT NOT NULL REFERENCES comment(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, comment_id) 
);

CREATE TABLE group_invite (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
    group_id INT NOT NULL REFERENCES groups(id) ON DELETE CASCADE, 
    PRIMARY KEY (user_id, group_id)  
);

CREATE TABLE comment_like (
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
    comment_id INT NOT NULL REFERENCES comment(id) ON DELETE CASCADE, 
    PRIMARY KEY (user_id, comment_id)  
);

-- Indexes
CREATE INDEX notification_date_index ON notifications USING hash(user_id);
CREATE INDEX idx_author_id_date ON post (author_id, date);
CREATE INDEX idx_comments_post_date ON comment (post_id, date);
CLUSTER comment USING idx_comments_post_date;

-- Full-Text Search
ALTER TABLE post ADD COLUMN tsvectors TSVECTOR;

CREATE OR REPLACE FUNCTION post_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
            setweight(to_tsvector('portuguese', NEW.title), 'A') || 
            setweight(to_tsvector('portuguese', NEW.description), 'B')  
        );
    ELSIF TG_OP = 'UPDATE' THEN
        IF (NEW.title <> OLD.title OR NEW.description <> OLD.description) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('portuguese', NEW.title), 'A') ||
                setweight(to_tsvector('portuguese', NEW.description), 'B')
            );
        END IF;
    END IF;
    RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER post_search_update
BEFORE INSERT OR UPDATE ON post
FOR EACH ROW
EXECUTE FUNCTION post_search_update();

CREATE INDEX search_post ON post USING GIN (tsvectors);


--- TRIGGERS
CREATE OR REPLACE FUNCTION prevent_duplicate_post_flicks() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS ( 
        SELECT 1 FROM flick_post 
        WHERE user_id = NEW.user_id AND post_id = NEW.post_id  
    ) THEN 
        RAISE EXCEPTION 'Duplicate flick: You have already flicked this post.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER prevent_duplicate_post_flicks
BEFORE INSERT ON flick_post
FOR EACH ROW
EXECUTE FUNCTION prevent_duplicate_post_flicks();



CREATE OR REPLACE FUNCTION prevent_self_friend_request() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF NEW.req_id = NEW.rcv_id THEN 
        RAISE EXCEPTION 'Invalid friend request: You cannot send a friend request to yourself.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER prevent_self_friend_request
BEFORE INSERT ON friend_request
FOR EACH ROW
EXECUTE FUNCTION prevent_self_friend_request();



CREATE OR REPLACE FUNCTION prevent_request_to_existing_friend() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS (  
        SELECT 1 FROM friend 
        WHERE (user_id = NEW.req_id AND friend_id = NEW.rcv_id) OR 
              (user_id = NEW.rcv_id AND friend_id = NEW.req_id)  
    ) THEN  
        RAISE EXCEPTION 'Cannot send friend request: You are already friends with this user.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER prevent_request_to_existing_friend
BEFORE INSERT ON friend_request
FOR EACH ROW EXECUTE FUNCTION prevent_request_to_existing_friend();



CREATE OR REPLACE FUNCTION enforce_message_recipient() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF (NEW.receiver_id IS NOT NULL AND NEW.group_id IS NOT NULL) OR  
        (NEW.receiver_id IS NULL AND NEW.group_id IS NULL) THEN 
        RAISE EXCEPTION 'Message must be sent to either a user or a group, but not both.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER enforce_message_recipient
BEFORE INSERT ON message
FOR EACH ROW
EXECUTE FUNCTION enforce_message_recipient();



CREATE OR REPLACE FUNCTION prevent_duplicate_post_likes() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS ( 
        SELECT 1 FROM post_likes 
        WHERE user_id = NEW.user_id AND post_id = NEW.post_id 
    ) THEN 
        RAISE EXCEPTION 'Duplicate like: You have already liked this post.';  
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER prevent_duplicate_post_likes
BEFORE INSERT ON post_likes
FOR EACH ROW
EXECUTE FUNCTION prevent_duplicate_post_likes();



CREATE OR REPLACE FUNCTION prevent_duplicate_friend_requests() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF EXISTS ( 
        SELECT 1 FROM friend_request 
        WHERE req_id = NEW.req_id AND rcv_id = NEW.rcv_id  
    ) THEN 
        RAISE EXCEPTION 'Duplicate friend request: You have already sent a friend request to this user.'; 
    END IF; 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER prevent_duplicate_friend_requests
BEFORE INSERT ON friend_request
FOR EACH ROW
EXECUTE FUNCTION prevent_duplicate_friend_requests();



CREATE OR REPLACE FUNCTION notify_on_group_message() 
RETURNS TRIGGER AS $$ 
DECLARE 
    member RECORD; 
BEGIN 
    IF NEW.group_id IS NOT NULL THEN 
        FOR member IN SELECT user_id FROM group_members WHERE group_id = NEW.group_id  
        LOOP 
            INSERT INTO notifications (user_id, date) 
            VALUES (member.user_id, CURRENT_DATE); 
        INSERT INTO group_notification (notification_id, group_id, notification_type) 
        VALUES ( 
            (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
            NEW.group_id, 
            'GROUP MESSAGE' 
        ); 
    END LOOP; 
END IF; 
RETURN NEW; 

END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER notify_on_group_message
AFTER INSERT ON message
FOR EACH ROW WHEN (NEW.group_id IS NOT NULL)
EXECUTE FUNCTION notify_on_group_message();



CREATE OR REPLACE FUNCTION notify_on_message_received() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.receiver_id, CURRENT_DATE); 
INSERT INTO message_notification (notification_id) 
VALUES (  
    (SELECT currval(pg_get_serial_sequence('notifications', 'id'))) 
); 

RETURN NEW; 

END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER notify_on_message_received
AFTER INSERT ON message
FOR EACH ROW
WHEN (NEW.receiver_id IS NOT NULL)
EXECUTE FUNCTION notify_on_message_received();



CREATE OR REPLACE FUNCTION notify_on_comment_reply() 
RETURNS TRIGGER AS $$ 
BEGIN 
    IF NEW.parent_id IS NOT NULL THEN 
        INSERT INTO notifications (user_id, date) 
        VALUES ((SELECT user_id FROM comment WHERE id = NEW.parent_id), CURRENT_DATE); 
    INSERT INTO post_notification (notification_id, post_id, notification_type) 
    VALUES ( 
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        (SELECT post_id FROM comment WHERE id = NEW.parent_id), 
        'COMMENT REPLY' 
    ); 
END IF; 
RETURN NEW; 

END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER notify_on_comment_reply
AFTER INSERT ON comment
FOR EACH ROW WHEN (NEW.parent_id IS NOT NULL)
EXECUTE FUNCTION notify_on_comment_reply();



CREATE OR REPLACE FUNCTION notify_on_comment_like() 
RETURNS TRIGGER AS $$ 
BEGIN  
    INSERT INTO notifications (user_id, date) 
    VALUES ((SELECT user_id FROM comment WHERE id = NEW.comment_id), CURRENT_DATE); 
INSERT INTO post_notification (notification_id, post_id, notification_type) 
VALUES (  
    (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
    (SELECT post_id FROM comment WHERE id = NEW.comment_id), 
    'COMMENT LIKE'  
);  
RETURN NEW;  

END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER notify_on_comment_like
AFTER INSERT ON comment_like
FOR EACH ROW
EXECUTE FUNCTION notify_on_comment_like();



CREATE OR REPLACE FUNCTION notify_on_group_invite() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.user_id, CURRENT_DATE); 
    INSERT INTO group_notification (notification_id, group_id, notification_type) 
    VALUES ( 
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        NEW.group_id, 
        'INVITED TO GROUP' 
    ); 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER notify_on_group_invite
AFTER INSERT ON group_invite
FOR EACH ROW
WHEN (NEW.group_id IS NOT NULL)
EXECUTE FUNCTION notify_on_group_invite();



CREATE OR REPLACE FUNCTION notify_on_friend_request_accept() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.req_id, CURRENT_DATE); 
    INSERT INTO user_notification (notification_id, user_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        NEW.req_id,  
        'REQUEST ACCEPTED' 
    ); 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER notify_friend_request_accept
AFTER INSERT ON friend
FOR EACH ROW
EXECUTE FUNCTION notify_on_friend_request_accept();



CREATE OR REPLACE FUNCTION notify_on_friend_request() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES (NEW.rcv_id, CURRENT_DATE); 
    INSERT INTO user_notification (notification_id, user_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))), 
        NEW.rcv_id, 
        'FRIEND REQUEST' 
     ); 
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER notify_friend_request
AFTER INSERT ON friend_request
FOR EACH ROW
EXECUTE FUNCTION notify_on_friend_request();



CREATE OR REPLACE FUNCTION notify_on_group_leave() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES ((SELECT owner_id FROM "group" WHERE id = OLD.group_id), CURRENT_DATE); 
    INSERT INTO group_notification (notification_id, group_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        OLD.group_id,  
        'LEAVE GROUP'
    );
    RETURN NEW;
END;

$$ LANGUAGE plpgsql;
CREATE TRIGGER notify_group_leave
AFTER DELETE ON group_members
FOR EACH ROW
EXECUTE FUNCTION notify_on_group_leave(); 


CREATE OR REPLACE FUNCTION enforce_age_requirement() 
RETURNS TRIGGER AS $$  
BEGIN  
    IF NEW.age < 13 THEN 
        RAISE EXCEPTION 'Users must be at least 13 years old to register.';  
    END IF;  
    RETURN NEW;  
END;  
$$ LANGUAGE plpgsql;  
CREATE TRIGGER enforce_age_on_insert
BEFORE INSERT ON users
FOR EACH ROW
EXECUTE FUNCTION enforce_age_requirement();

CREATE OR REPLACE FUNCTION validate_post_date()  
RETURNS TRIGGER AS $$  
BEGIN  
    IF NEW.date > CURRENT_DATE THEN 
        RAISE EXCEPTION 'Post date cannot be in the future.'; 
    END IF; 
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql; 
CREATE TRIGGER validate_post_date_on_insert
BEFORE INSERT ON post
FOR EACH ROW
EXECUTE FUNCTION validate_post_date();

CREATE OR REPLACE FUNCTION increment_like_count() 
RETURNS TRIGGER AS $$ 
BEGIN 
    UPDATE post SET like_num = like_num + 1 WHERE id = NEW.post_id;  
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql;  
CREATE TRIGGER after_like_insert
AFTER INSERT ON post_likes
FOR EACH ROW
EXECUTE FUNCTION increment_like_count();


CREATE OR REPLACE FUNCTION increment_share_count() 
RETURNS TRIGGER AS $$ 
BEGIN 
    UPDATE post SET share_num = share_num + 1 WHERE id = NEW.post_id;  
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql;  
CREATE TRIGGER after_share_insert
AFTER INSERT ON share_post
FOR EACH ROW
EXECUTE FUNCTION increment_share_count();


CREATE OR REPLACE FUNCTION increment_flick_count() 
RETURNS TRIGGER AS $$ 
BEGIN 
    UPDATE post SET flick_num = flick_num + 1 WHERE id = NEW.post_id;  
    RETURN NEW; 
END;  
$$ LANGUAGE plpgsql;  
CREATE TRIGGER after_flick_insert
AFTER INSERT ON flick_post
FOR EACH ROW
EXECUTE FUNCTION increment_flick_count();


CREATE OR REPLACE FUNCTION create_interaction_notification() 
RETURNS TRIGGER AS $$ 
DECLARE 
    notification_type TEXT; 
BEGIN 
    IF TG_TABLE_NAME = 'post_likes' THEN 
        notification_type := 'POST LIKE'; 
    ELSIF TG_TABLE_NAME = 'comment' THEN 
        notification_type := 'POST COMMENT'; 
    ELSIF TG_TABLE_NAME = 'share_post' THEN 
        notification_type := 'POST SHARE'; 
    ELSIF TG_TABLE_NAME = 'flick_post' THEN 
        notification_type := 'POST FLICK'; 
    ELSE 
        RAISE EXCEPTION 'Unsupported notification type for table %', TG_TABLE_NAME; 
    END IF;  
    INSERT INTO notifications (user_id, date) 
    VALUES  ( 
        (SELECT author_id FROM post WHERE id = NEW.post_id), 
        CURRENT_DATE  
    );  
    INSERT INTO post_notification (notification_id, post_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        NEW.post_id,  
        notification_type 
    );  
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 
CREATE TRIGGER notify_on_like
AFTER INSERT ON post_likes
FOR EACH ROW
EXECUTE FUNCTION create_interaction_notification();
CREATE TRIGGER notify_on_comment
AFTER INSERT ON comment
FOR EACH ROW
EXECUTE FUNCTION create_interaction_notification();
CREATE TRIGGER notify_on_share
AFTER INSERT ON share_post
FOR EACH ROW
EXECUTE FUNCTION create_interaction_notification();
CREATE TRIGGER notify_on_flick
AFTER INSERT ON flick_post
FOR EACH ROW
EXECUTE FUNCTION create_interaction_notification();


CREATE OR REPLACE FUNCTION notify_on_group_join() 
RETURNS TRIGGER AS $$ 
BEGIN 
    INSERT INTO notifications (user_id, date) 
    VALUES ((SELECT owner_id FROM "group" WHERE id = NEW.group_id), CURRENT_DATE); 
    INSERT INTO group_notification (notification_id, group_id, notification_type) 
    VALUES (  
        (SELECT currval(pg_get_serial_sequence('notifications', 'id'))),  
        NEW.group_id,  
        'JOIN GROUP' 
     );  
    RETURN NEW; 
END; 
$$ LANGUAGE plpgsql; 

CREATE TRIGGER notify_group_join
AFTER INSERT ON group_members
FOR EACH ROW
EXECUTE FUNCTION notify_on_group_join();

```

### A.2. Database population


De seguida, apresentamos uma pequena porção da nossa database population.

```
INSERT INTO users (username, password, name, email, age) VALUES 
('john_doe', '$2y$10$Jeu8gMmADWB8FltvJtUUGehTZtfunFRHCHnUY2vA1GLKpejDm4O6S', 'John Doe', 'john@example.com', 30),/*12345678*/
('jane_smith', '$2y$10$ODiLRmnfE2e6245sYVkHpe2tYVkyUDVWAOP87qusOaR.wQO7WUcZS', 'Jane Smith', 'jane@example.com', 25),/*87654321*/
('admin_user', '$2y$10$FK0AI7rtzPV1i8q4oO.WI.02EvyhftW4IPZMos0BVY6PknGH7nf3G', 'Admin', 'admin@example.com', 35),/*5522667788*/
('alice', '$2y$10$MKIIZtpEQ3./2l/Mx5Rz2.G7S0yQjym/PCnU1ySbHjMQQiIHf.S6.', 'Alice Johnson', 'alice@example.com', 28),/*ola123456*/
('bob', '$2y$10$RMmDlanKO.Ig5IFgiSG64.JRsp8.6/PL/V31NH2pzt3nzCScPg1La', 'Bob Brown', 'bob@example.com', 22);/*lol123458753*/


INSERT INTO groups (owner_id, name) VALUES 
(3, 'Developers Group'),
(1, 'Database Enthusiasts'),
(2, 'Tech Innovators');


INSERT INTO post (author_id, content, date, is_public, title, description, like_num, flick_num, share_num) VALUES 
(1, 'This is my first post!', NOW(), TRUE, 'First Post', 'Description of first post.', 10, 1, 2),
(2, 'Hello World!', NOW(), TRUE, 'Hello World', 'A description about saying hello.', 5, 0, 1),
(1, 'Learning PostgreSQL', NOW(), TRUE, 'PostgreSQL Basics', 'An introduction to PostgreSQL.', 3, 1, 0),
(3, 'Excited about SQL!', NOW(), TRUE, 'SQL Excitement', 'SQL is fun and powerful!', 12, 2, 3);


INSERT INTO comment (user_id, post_id, parent_id, content, date) VALUES 
(1, 1, NULL, 'Great post!', NOW()),
(2, 1, 1, 'Thanks for sharing!', NOW()),
(3, 2, NULL, 'Nice to meet you!', NOW()),
(1, 3, NULL, 'Very informative!', NOW()),
(4, 4, NULL, 'I love SQL too!', NOW());

INSERT INTO tag (name) VALUES 
('Programming'),
('PostgreSQL'),
('Database'),
('SQL'),
('Tech');


INSERT INTO group_members (user_id, group_id) VALUES 
(1, 1),
(2, 1),
(3, 2),
(1, 3),
(4, 2);



```

---


## Revision history

Changes made to the first submission:
1. User got profile picture:Rodrigo 20/11/24
1. Added pk Rodrigo 23/11/24

***
GROUP24155, 04/11/2024

* Bruno Fortes, up202209730@up.pt
* Dinis Galvão, up202207217@up.pt 
* Joana Pimenta, up202206120@up.pt
* Rodrigo Ribeiro, up202206396@up.pt (Editor)