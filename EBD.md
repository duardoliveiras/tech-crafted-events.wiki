# EBD: Database Specification Component

**Project vision:**   
The Tech Crafted project envisions creating a versatile and accessible platform that brings together universities throughout the world, offering a comprehensive solution for event organization, promotion, and participation. With easy access across various devices and an intuitive interface, we aspire to enhance the experience for organizers, attendees, and administrators, fostering active engagement and the success of academic and cultural events of every campus.
## A4: Conceptual Data Model

In Chapter A4, the main objective is to delve into the intricacies of the Conceptual Data Model, which serves as the foundation for understanding and representing the data structures within a database system.

### 1. Class diagram

Figure 1's UML diagram illustrates the primary organizational entities, their interrelationships, attributes along with their respective domains, and the multiplicity of connections within the Tech Crafted platform.

![LBAW_-_Tech_Crafted_3_](https://raw.githubusercontent.com/duardoliveiras/tech-crafted-events/main/uploads/diagram.png)
*Figure 1: Tech Crafted conceptual data model in UML.*

### 2. Additional Business Rules

- BR01. The forum is created as soon as an event is created
- BR02. An event belongs to one or more tags
- BR03. An event must be on-site
- BR04. The event organizer should have an identification number(passport, NIF)
- BR05. An event must have at least one ticket
- BR06. The maximum number of attendees for an event cannot exceed a predefined capacity limit set by the event organizer.



## A5: Relational Schema, validation and schema refinement

In Chapter A5, the primary goal is to explore the essential concepts of relational schema, validation, and schema refinement within the realm of database design for Tech Crafted.

### 1. Relational Schema

| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | Category(<ins>id</ins>, name **NN**)                     |
| R02                | Country(<ins>id</ins>, name **NN**, initials)            |
| R03                | State(<ins>id</ins>, name **NN**, initials, country_id **NN** → Country <ins>id</ins>)   |
| R04                | City(<ins>id</ins>, name **NN**, state_id **NN** → State <ins>id</ins>) |
| R05                | Event(<ins>id</ins>, name **NN**, description **NN**, startDate **NN**, endDate **NN**, startTicketsQty **NN**, currentTicketsQty **NN**, ticketsAvailable **NN**, currentPrice **NN**, address **NN**, category_id **NN** → Category <ins>id</ins>, city_id **NN** → City <ins>id</ins>) |
| R06                | University(<ins>id</ins>, address **NN**, name **NN**, city_id **NN** → City <ins>id</ins>) |
| R07                | Users(<ins>id</ins>, name **NN**, phone **NN**, email **NN UK**, password **NN**, birthDate **NN**, university_id **NN** → University <ins>id</ins>, isBanned, isDeleted) |
| R08                | Notification(<ins>id</ins>, text **NN**, expiresAt **NN**, type **NN**, user_id **NN** → User <ins>id</ins>) |
| R09                | Admin(<ins>id</ins>, user_id **NN** → User <ins>id</ins>) |
| R10                | EventOrganizer(<ins>id</ins>, legalId **NN**, user_id **NN** → User <ins>id</ins>) |
| R11                | Discussion(<ins>id</ins>, event_id **NN** → Event <ins>id</ins>) |
| R12                | Ticket(<ins>id</ins>, pricePaid **NN**, event_id **NN** → Event <ins>id</ins>, user_id **NN** → User <ins>id</ins>) |
| R13                | Comment(<ins>id</ins>, text **NN**, commentedAt **NN**, user_id **NN** → User <ins>id</ins>, discussion_id **NN** → Discussion <ins>id</ins>) |
| R14                | Vote(<ins>id</ins>, type **NN**, votedAt **NN**, user_id **NN** → User <ins>id</ins>, comment_id **NN** → Comment <ins>id</ins>) |


### 2. Domains

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| NotificationType    | ENUM ('INVITE', 'REMINDER', 'REPORT') |

### 3. Schema validation

| **TABLE R01**    | Users               |
| ---------------  | -------------------- |
| **Keys**         | { id, email, university_id } |
| **Functional Dependencies** |                 |
| FD0101           | id → {name, phone, email, password, birthDate, university_id, isBanned, isDeleted} |
| FD0102           | email → {name, phone, id, password, birthDate, university_id, isBanned, isDeleted} |
| FD0103           | university_id → {name, phone, email, password, birthDate, id, isBanned, isDeleted} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R02**    | Category            |
| ---------------  | -------------------- |
| **Keys**         | { id }               |
| **Functional Dependencies** |                 |
| FD0201           | id → {name}          |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R03**    | State               |
| ---------------  | -------------------- |
| **Keys**         | { id, country_id }   |
| **Functional Dependencies** |                 |
| FD0301           | id → {name, initials, country_id} |
| FD0302           | country_id → {id, initials, name} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R04**    | City                |
| ---------------  | -------------------- |
| **Keys**         | { id, state_id }     |
| **Functional Dependencies** |                 |
| FD0401           | id → {name, state_id} |
| FD0402           | state_id → {id, name} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R05**    | Event               |
| ---------------  | -------------------- |
| **Keys**         | { id }               |
| **Functional Dependencies** |                 |
| FD0501           | id → {name, description, startDate, endDate, startTicketsQty, currentTicketsQty, ticketsAvailable, currentPrice, address, category_id, city_id} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R06**    | University           |
| ---------------  | -------------------- |
| **Keys**         | { id }               |
| **Functional Dependencies** |                 |
| FD0601           | id → {address, name, city_id} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R07**    | Vote                |
| ---------------  | -------------------- |
| **Keys**         | { id, user_id, comment_id } |
| **Functional Dependencies** |                 |
| FD0701           | id → {type, votedAt, user_id, comment_id} |
| FD0702           | user_id → {type, votedAt, id, comment_id} |
| FD0703           | comment_id → {type, votedAt, user_id, id} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R08**    | Notification         |
| ---------------  | -------------------- |
| **Keys**         | { id, user_id }      |
| **Functional Dependencies** |                 |
| FD0801           | id → {text, expiresAt, notificationType, user_id} |
| FD0802           | user_id → {text, expiresAt, notificationType, id} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R09**    | Admin               |
| ---------------  | -------------------- |
| **Keys**         | { id, user_id }      |
| **Functional Dependencies** |                 |
| FD0901           | id → {user_id}       |
| FD0902           | user_id → {id}       |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R10**    | EventOrganizer      |
| ---------------  | -------------------- |
| **Keys**         | { id, user_id }      |
| **Functional Dependencies** |                 |
| FD1001           | id → {legalId, user_id} |
| FD1002           | user_id → {legalId, id} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R11**    | Discussion          |
| ---------------  | -------------------- |
| **Keys**         | { id, event_id }     |
| **Functional Dependencies** |                 |
| FD1101           | id → {event_id}      |
| FD1102           | event_id → {id}      |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R12**    | Ticket              |
| ---------------  | -------------------- |
| **Keys**         | { id, event_id, user_id } |
| **Functional Dependencies** |                 |
| FD1201           | id → {pricePaid, event_id, user_id} |
| FD1202           | event_id → {pricePaid, id, user_id} |
| FD1203           | user_id → {pricePaid, event_id, id} |
| **NORMAL FORM**  | BCNF                 |

| **TABLE R13**    | Comment             |
| ---------------  | -------------------- |
| **Keys**         | { id, user_id, discussion_id } |
| **Functional Dependencies** |                 |
| FD1301           | id → {text, commentedAt, user_id, discussion_id} |
| FD1302           | user_id → {text, commentedAt, id, discussion_id} |
| FD1303           | discussion_id → {text, commentedAt, user_id, id} |
| **NORMAL FORM**  | BCNF                 |

### 4. Database Schema - SQL Code

```sql
-------------------------
-- TABLES ---------------
-------------------------

CREATE TABLE Category
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL
);

CREATE TABLE Country
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  initials CHAR(3),
  UNIQUE (initials)
);

CREATE TABLE State
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  initials CHAR(3),
  country_id INT NOT NULL,
  UNIQUE (initials),
  FOREIGN KEY (country_id) REFERENCES Country(id)
);

CREATE TABLE City
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  state_id INT NOT NULL,
  FOREIGN KEY (state_id) REFERENCES State(id)
);

CREATE TABLE Event
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  startDate DATE NOT NULL,
  endDate DATE NOT NULL,
  startTicketsQty INT NOT NULL,
  currentTicketsQty INT NOT NULL,
  ticketsAvailable INT NOT NULL,
  currentPrice DECIMAL(10, 2) NOT NULL,
  address VARCHAR(255) NOT NULL,
  category_id INT NOT NULL,
  city_id INT NOT NULL,
  FOREIGN KEY (category_id) REFERENCES Category(id),
  FOREIGN KEY (city_id) REFERENCES City(id)
);

CREATE TABLE University
(
  id SERIAL PRIMARY KEY,
  address VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  city_id INT NOT NULL,
  FOREIGN KEY (city_id) REFERENCES City(id)
);

CREATE TABLE Users
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  phone CHAR(15) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  birthDate DATE NOT NULL,
  university_id INT NOT NULL,
  FOREIGN KEY (university_id) REFERENCES University(id),
  isBanned BOOLEAN DEFAULT FALSE,
  isDeleted BOOLEAN DEFAULT FALSE
);

CREATE TYPE NotificationType AS ENUM ('INVITE', 'REMINDER', 'REPORT');

CREATE TABLE Notification
(
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  expiresAt DATE NOT NULL,
  notificationType NotificationType NOT NULL,
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE Admin
(
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE EventOrganizer
(
  id SERIAL PRIMARY KEY,
  legalId CHAR(50) NOT NULL,
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE Discussion
(
  id SERIAL PRIMARY KEY,
  event_id INT NOT NULL,
  FOREIGN KEY (event_id) REFERENCES Event(id)
);

CREATE TABLE Ticket
(
  id SERIAL PRIMARY KEY,
  pricePaid DECIMAL(10,2) NOT NULL,
  event_id INT NOT NULL,
  user_id INT NOT NULL,
  FOREIGN KEY (event_id) REFERENCES Event(id),
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE Comment
(
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  commentedAt DATE NOT NULL,
  user_id INT NOT NULL,
  discussion_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id),
  FOREIGN KEY (discussion_id) REFERENCES Discussion(id)
);


CREATE TABLE Vote
(
  id SERIAL PRIMARY KEY,
  voteType TINYINT NOT NULL, -- 1 for upvote, -1 for downvote
  votedAt TIMESTAMP WITHOUT TIME ZONE DEFAULT NOW(),
  user_id INT NOT NULL,
  comment_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id),
  FOREIGN KEY (comment_id) REFERENCES Comment(id)
);

```

---


## A6: Indexes, triggers, transactions and database population

Chapter A6 focuses on the core elements of database management, including indexes, triggers, transactions, and the essential process of populating a database for Tech Crafted Application.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| Relational | Relational name | Order of magnitude | Estimated growth   |
|-----|------|-----|------|
|R01|category| 100| 1 / day|
|R02|country|100| 1 / day|
|R03|state|1k| 1 / day|
|R04|city|1k| 1 / day|
|R05|event|10k| 10 / day|
|R06|university|1k| 1 / day|
|R07|users|10k| 10 / day|
|R08|notification|100k| 100 / day|
|R09|admin|100| 1 / day|
|R10|eventOrganizer|1k| 1 / day|
|R11|discusison|10k| 10/day|
|R12|tickets|100k| 100 / day|
|R13|comment|100K| 100 / day|
|R14|vote|100k| 100 / day|

### 2. Proposed Indices

#### 2.1. Performance Indices
 

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Category                              |
| **Attribute**       | name                                  |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'name' column in the 'Category' table is frequently accessed for exact match filtering. A B-tree index is chosen as the best option to enhance query performance without clustering, as the expected update frequency is medium. |
| ``` CREATE INDEX idx_category_name ON Category USING btree (name);```||

| **Index**           | IDX02                                  |
| ---                 | ---                                    |
| **Relation**        | Country                               |
| **Attribute**       | name                                  |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'name' column in the 'Country' table is frequently used for exact match filtering. A B-tree index is selected to optimize query performance without clustering, considering a medium expected update frequency. |
| ```CREATE INDEX idx_country_name ON Country USING btree (name);```||

| **Index**           | IDX03                                  |
| ---                 | ---                                    |
| **Relation**        | State                                 |
| **Attribute**       | name                                  |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'name' column in the 'State' table is commonly accessed for exact match filtering. To improve query performance without clustering, a B-tree index is applied, taking into account a medium expected update frequency. |
| ```CREATE INDEX idx_state_name ON State USING btree (name);```||

| **Index**           | IDX04                                  |
| ---                 | ---                                    |
| **Relation**        | State                                 |
| **Attribute**       | country_id                            |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'country_id' column in the 'State' table is frequently used for exact match filtering. To enhance query performance without clustering, a B-tree index is utilized, considering a medium expected update frequency. |
| ```CREATE INDEX idx_state_country_id ON State USING btree (country_id);```||

| **Index**           | IDX05                                  |
| ---                 | ---                                    |
| **Relation**        | City                                  |
| **Attribute**       | name                                  |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'name' column in the 'City' table is frequently accessed for exact match filtering. To optimize query performance without clustering, a B-tree index is employed, taking into account a medium expected update frequency. |
| ```CREATE INDEX idx_city_name ON City USING btree (name);```||

| **Index**           | IDX06                                  |
| ---                 | ---                                    |
| **Relation**        | City                                  |
| **Attribute**       | state_id                              |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'state_id' column in the 'City' table is commonly used for exact match filtering. To improve query performance without clustering, a B-tree index is chosen, considering a medium expected update frequency. |
| ```CREATE INDEX idx_city_state_id ON City USING btree (state_id);```||

| **Index**           | IDX07                                  |
| ---                 | ---                                    |
| **Relation**        | Event                                 |
| **Attribute**       | startDate, endDate                    |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'startDate', 'endDate', 'category_id', and 'city_id' columns in the 'Event' table are frequently accessed for various filtering conditions. To enhance query performance without clustering, B-tree indexes are applied, considering a medium expected update frequency. |
| ```CREATE INDEX idx_event_dates ON Event USING btree (startDate, endDate);```||

| **Index**           | IDX08                                  |
| ---                 | ---                                    |
| **Relation**        | Event                                 |
| **Attribute**       | category_id                           |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'category_id' column in the 'Event' table is commonly used for exact match filtering. To improve query performance without clustering, a B-tree index is employed, considering a medium expected update frequency. |
| ```CREATE INDEX idx_event_category_id ON Event USING btree (category_id);```||

| **Index**           | IDX09                                  |
| ---                 | ---                                    |
| **Relation**        | Event                                 |
| **Attribute**       | city_id                               |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'city_id' column in the 'Event' table is frequently accessed for exact match filtering. To optimize query performance without clustering, a B-tree index is chosen, considering a medium expected update frequency. |
| ```CREATE INDEX idx_event_city_id ON Event USING btree (city_id);```||

| **Index**           | IDX10                                  |
| ---                 | ---                                    |
| **Relation**        | University                            |
| **Attribute**       | city_id                               |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'city_id' column in the 'University' table is commonly used for exact match filtering. To enhance query performance without clustering, a B-tree index is applied, considering a medium expected update frequency. |
| ```CREATE INDEX idx_university_city_id ON University USING btree (city_id);```||

| **Index**           | IDX11                                  |
| ---                 | ---                                    |
| **Relation**        | Users                                 |
| **Attribute**       | university_id                         |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'university_id' column in the 'Users' table is frequently accessed for exact match filtering. To optimize query performance without clustering, a B-tree index is chosen, considering a medium expected update frequency. |
| ```CREATE INDEX idx_users_university_id ON Users USING btree (university_id);```||

| **Index**           | IDX12                                  |
| ---                 | ---                                    |
| **Relation**        | Notification                          |
| **Attribute**       | user_id                               |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'user_id' column in the 'Notification' table is commonly used for exact match filtering. To improve query performance without clustering, a B-tree index is employed, considering a medium expected update frequency. |
| ```CREATE INDEX idx_notification_user_id ON Notification USING btree (user_id);```||

| **Index**           | IDX13                                  |
| ---                 | ---                                    |
| **Relation**        | Admin                                 |
| **Attribute**       | user_id                               |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'user_id' column in the 'Admin' table is frequently accessed for exact match filtering. To enhance query performance without clustering, a B-tree index is applied, considering a medium expected update frequency. |
| ```CREATE INDEX idx_admin_user_id ON Admin USING btree (user_id);```||

| **Index**           | IDX14                                  |
| ---                 | ---                                    |
| **Relation**        | EventOrganizer                        |
| **Attribute**       | user_id                               |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'user_id' column in the 'EventOrganizer' table is commonly used for exact match filtering. To optimize query performance without clustering, a B-tree index is chosen, considering a medium expected update frequency. |
| ```CREATE INDEX idx_event_organizer_user_id ON EventOrganizer USING btree (user_id);```||

| **Index**           | IDX15                                  |
| ---                 | ---                                    |
| **Relation**        | Discussion                            |
| **Attribute**       | event_id                              |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'event_id' column in the 'Discussion' table is frequently accessed for exact match filtering. To enhance query performance without clustering, a B-tree index is applied, considering a medium expected update frequency. |
| ```CREATE INDEX idx_discussion_event_id ON Discussion USING btree (event_id);```||

| **Index**           | IDX16                                  |
| ---                 | ---                                    |
| **Relation**        | Ticket                                |
| **Attribute**       | event_id                              |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'event_id' column in the 'Ticket' table is commonly used for exact match filtering. To improve query performance without clustering, a B-tree index is employed, considering a medium expected update frequency. |
| ```CREATE INDEX idx_ticket_event_id ON Ticket USING btree (event_id);```||

| **Index**           | IDX17                                  |
| ---                 | ---                                    |
| **Relation**        | Comment                               |
| **Attribute**       | user_id, discussion_id                |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                   |
| **Justification**   | The 'user_id' and 'discussion_id' columns in the 'Comment' table are frequently accessed for exact match filtering. To optimize query performance without clustering, B-tree indexes are applied, considering a medium expected update frequency. |
| ```CREATE INDEX idx_comment_user_id ON Comment USING btree (user_id); CREATE INDEX idx_comment_discussion_id ON Comment USING btree (discussion_id);```||

| **Index**           | IDX18                                  |
| ---                 | ---                                    |
| **Relation**        | Vote                                  |
| **Attribute**       | user_id, comment_id                   |
| **Type**            | B-tree                                 |
| **Clustering**      | No                                  |
| ```CREATE INDEX idx_vote_user_id ON Vote USING btree (user_id); CREATE INDEX idx_vote_comment_id ON Vote USING btree (comment_id);```||
| **Justification**   | The 'user_id' and 'comment_id' columns in the 'Vote' table are frequently accessed for exact match filtering. To enhance query performance without clustering, B-tree indexes are applied, considering a medium expected update frequency. |

### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**       | TRIGGER01 - CreateDiscussionOnEventInsert                              |
| :---:              | ---                                    |
| **Description**   | Creates a discussion associated with an event when a new event is created. |
| SQL Code          | CREATE OR REPLACE FUNCTION CreateDiscussionOnEventInsert() RETURNS TRIGGER AS $$<br>  BEGIN<br>    -- insert a new discussion linked to the event<br>    INSERT INTO Discussion (event_id) VALUES (NEW.id);<br>    RETURN NEW;<br>  END;<br>$$ LANGUAGE plpgsql;<br><br>CREATE TRIGGER CreateDiscussionOnEventInsert<br>AFTER INSERT ON Event<br>FOR EACH ROW EXECUTE PROCEDURE CreateDiscussionOnEventInsert();<br> |                                     


### 4. Transactions
 

| TRAN01  | BuyTicket                    |
| :---------------: | ----------------------------------- |
| Justification   | Confirms ticket availability before making a purchase to ensure that the tickets wanted are in stock.   |
| Isolation level | SERIALIZABLE |
|   SQL code     |  BEGIN; <br> SET TRANSACTION ISOLATION LEVEL SERIALIZABLE; <br> DO <br> $$ <br> DECLARE availableTickets INT; <br> BEGIN <br> -- verify available quantity <br> SELECT ticketsAvailable INTO availableTickets <br> FROM Event <br> WHERE id = eventID; <br> -- verify if there is needed quantity <br> IF availableTickets >= ticketsDesired THEN <br> INSERT INTO Ticket (pricePaid, event_id, user_id) <br> VALUES (ticketPrice, eventID, userID); <br> UPDATE Event <br> SET ticketsAvailable = ticketsAvailable - ticketsDesired <br> WHERE id = eventID; <br> ELSE <br> ROLLBACK; <br> END IF; <br> END; <br> $$; <br> COMMIT; <br> |



## Annex A. SQL Code

### A.1. Database schema

```sql

DROP TABLE IF EXISTS Vote CASCADE;
DROP TABLE IF EXISTS Comment CASCADE;
DROP TABLE IF EXISTS Ticket CASCADE;
DROP TABLE IF EXISTS Discussion CASCADE;
DROP TABLE IF EXISTS EventOrganizer CASCADE;
DROP TABLE IF EXISTS Admin CASCADE;
DROP TABLE IF EXISTS Notification CASCADE;
DROP TABLE IF EXISTS Users CASCADE;
DROP TABLE IF EXISTS University CASCADE;
DROP TABLE IF EXISTS Event CASCADE;
DROP TABLE IF EXISTS City CASCADE;
DROP TABLE IF EXISTS State CASCADE;
DROP TABLE IF EXISTS Country CASCADE;
DROP TABLE IF EXISTS Category CASCADE;

-------------------------
-- TABLES ---------------
-------------------------

CREATE TABLE Category
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL
);

CREATE TABLE Country
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  initials CHAR(3),
  UNIQUE (initials)
);

CREATE TABLE State
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  initials CHAR(3),
  country_id INT NOT NULL,
  UNIQUE (initials),
  FOREIGN KEY (country_id) REFERENCES Country(id)
);

CREATE TABLE City
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  state_id INT NOT NULL,
  FOREIGN KEY (state_id) REFERENCES State(id)
);

CREATE TABLE Event
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  startDate DATE NOT NULL,
  endDate DATE NOT NULL,
  startTicketsQty INT NOT NULL,
  currentTicketsQty INT NOT NULL,
  currentPrice DECIMAL(10, 2) NOT NULL,
  address VARCHAR(255) NOT NULL,
  category_id INT NOT NULL,
  city_id INT NOT NULL,
  ownerId INT NOT NULL,
  FOREIGN KEY (ownerId) REFERENCES EventOrganizer(id),
  FOREIGN KEY (category_id) REFERENCES Category(id),
  FOREIGN KEY (city_id) REFERENCES City(id)
);

CREATE TABLE University
(
  id SERIAL PRIMARY KEY,
  address VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  city_id INT NOT NULL,
  FOREIGN KEY (city_id) REFERENCES City(id)
);

CREATE TABLE Users
(
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  phone CHAR(15) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  birthDate DATE NOT NULL,
  university_id INT NOT NULL,
  FOREIGN KEY (university_id) REFERENCES University(id),
  isBanned BOOLEAN DEFAULT FALSE,
  isDeleted BOOLEAN DEFAULT FALSE
);

CREATE TYPE NotificationType AS ENUM ('INVITE', 'REMINDER', 'REPORT');

CREATE TABLE Notification
(
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  expiresAt DATE NOT NULL,
  notificationType NotificationType NOT NULL,
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE Admin
(
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE EventOrganizer
(
  id SERIAL PRIMARY KEY,
  legalId CHAR(50) NOT NULL,
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE Discussion
(
  id SERIAL PRIMARY KEY,
  event_id INT NOT NULL,
  FOREIGN KEY (event_id) REFERENCES Event(id)
);

CREATE TABLE Ticket
(
  id SERIAL PRIMARY KEY,
  pricePaid DECIMAL(10,2) NOT NULL,
  event_id INT NOT NULL,
  user_id INT NOT NULL,
  FOREIGN KEY (event_id) REFERENCES Event(id),
  FOREIGN KEY (user_id) REFERENCES Users(id)
);

CREATE TABLE Comment
(
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  commentedAt DATE NOT NULL,
  user_id INT NOT NULL,
  discussion_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id),
  FOREIGN KEY (discussion_id) REFERENCES Discussion(id)
);


CREATE TABLE Vote
(
  id SERIAL PRIMARY KEY,
  voteType TINYINT NOT NULL, -- 1 for upvote, -1 for downvote
  votedAt TIMESTAMP WITHOUT TIME ZONE DEFAULT NOW(),
  user_id INT NOT NULL,
  comment_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES Users(id),
  FOREIGN KEY (comment_id) REFERENCES Comment(id)
);

------------------
-- TRIGGERS ------
------------------

CREATE OR REPLACE FUNCTION CreateDiscussionOnEventInsert() RETURNS TRIGGER AS $$
BEGIN
  -- insert new discussion vinculated to event
  INSERT INTO Discussion (event_id) VALUES (NEW.id);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER CreateDiscussionOnEventInsert
AFTER INSERT ON Event
FOR EACH ROW EXECUTE PROCEDURE CreateDiscussionOnEventInsert();


------------------
-- INDEXES -------
------------------
-- Index on 'name' column in 'Category' table
CREATE INDEX idx_category_name ON Category USING btree (name);

-- Index on 'name' column in 'Country' table
CREATE INDEX idx_country_name ON Country USING btree (name);

-- Index on 'name' column in 'State' table
CREATE INDEX idx_state_name ON State USING btree (name);

-- Index on 'country_id' column in 'State' table
CREATE INDEX idx_state_country_id ON State USING btree (country_id);

-- Index on 'name' column in 'City' table
CREATE INDEX idx_city_name ON City USING btree (name);

-- Index on 'state_id' column in 'City' table
CREATE INDEX idx_city_state_id ON City USING btree (state_id);

-- Index on 'startDate', 'endDate', 'category_id', and 'city_id' columns in 'Event' table
CREATE INDEX idx_event_dates ON Event USING btree (startDate, endDate);
CREATE INDEX idx_event_category_id ON Event USING btree (category_id);
CREATE INDEX idx_event_city_id ON Event USING btree (city_id);

-- Index on 'city_id' column in 'University' table
CREATE INDEX idx_university_city_id ON University USING btree (city_id);

-- Index on 'university_id' column in 'Users' table
CREATE INDEX idx_users_university_id ON Users USING btree (university_id);

-- Index on 'user_id' column in 'Notification', 'Admin', and 'EventOrganizer' tables
CREATE INDEX idx_notification_user_id ON Notification USING btree (user_id);
CREATE INDEX idx_admin_user_id ON Admin USING btree (user_id);
CREATE INDEX idx_event_organizer_user_id ON EventOrganizer USING btree (user_id);

-- Index on 'event_id' column in 'Discussion', and 'Ticket' tables
CREATE INDEX idx_discussion_event_id ON Discussion USING btree (event_id);
CREATE INDEX idx_ticket_event_id ON Ticket USING btree (event_id);

-- Index on 'user_id', and 'discussion_id' columns in 'Comment' table
CREATE INDEX idx_comment_user_id ON Comment USING btree (user_id);
CREATE INDEX idx_comment_discussion_id ON Comment USING btree (discussion_id);

-- Index on 'user_id', and 'comment_id' columns in 'Vote' table
CREATE INDEX idx_vote_user_id ON Vote USING btree (user_id);
CREATE INDEX idx_vote_comment_id ON Vote USING btree (comment_id);
```

### A.2. Database population

```sql
------------------
--- POPULATION
------------------

INSERT INTO Category (name) VALUES
  ('Concerts'),
  ('Sports'),
  ('Conferences');

INSERT INTO Country (name, initials) VALUES
  ('United States', 'US'),
  ('Canada', 'CA'),
  ('United Kingdom', 'UK'),
  ('Brazil', 'BR'),
  ('Spain', 'SP'),
  ('Portugal', 'PT');

INSERT INTO State (name, initials, country_id) VALUES
  ('California', 'CA', 1),
  ('New York', 'NY', 1),
  ('Ontario', 'ONT', 2),
  ('São Paulo', 'SP', 4),
  ('Porto', 'PO', 6);

INSERT INTO City (name, state_id) VALUES
  ('Los Angeles', 1),
  ('New York City', 2),
  ('Toronto', 3),
  ('São Paulo', 4),
  ('Porto', 5);

INSERT INTO University (name, address, city_id) VALUES
  ('University of California, Los Angeles', '405 Hilgard Ave', 1),
  ('Columbia University', '116th St & Broadway', 2),
  ('Universidade de São Paulo', 'R. da Reitoria, R. Cidade Universitária, 374', 4),
  ('Universidade do Porto', 'Praça de Gomes Teixeira', 5);

INSERT INTO Users (name, phone, email, password, birthDate, university_id, isBanned, isDeleted) VALUES
  
('John Doe', '+1 (123) 456-7890', 'john.doe@example.com', 
'902fab49244e61e09d9568aedebc84daa1da7b2a', '1990-03-15', 1, false, false),


('Jane Smith', '+1 (987) 654-3210', 'jane.smith@example.com', 
'3dbd406aad81722b7311188ab5600ea0239f7965',
'1988-08-20', 2, false, false);
```

***
Done at 22/10/2023
 
* Member 1 [Bernardo Brito](https://github.com/brito-bernardo)
* Member 2 [Eduardo Oliveira](https://github.com/duardoliveiras)
* Member 3 [Vicente Damasceno](https://github.com/Vicente-MD)
