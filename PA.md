# PA: Product and Presentation

## A9: Product

**Project vision:**  

The Tech Crafted project envisions creating a versatile and accessible platform that brings together universities throughout the world, offering a comprehensive solution for event organization, promotion, and participation. With easy access across various devices and an intuitive interface, we aspire to enhance the experience for organizers, attendees, and administrators, fostering active engagement and the success of academic and cultural events of every campus. 

### 1. Installation

> [Installation](https://github.com/duardoliveiras/tech-crafted-events/blob/main/README.md)

### 2. Usage

> URL to the product: http://lbaw2316.lbaw.fe.up.pt  

#### 2.1. Administration Credentials

> Administration URL: https://lbaw2316.lbaw.fe.up.pt/admin/dashboard 

| Username | Password |
| -------- | -------- |
| admin@gmail.com    | admin123 |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| basic account | manoelgomes@gmail.com    | manoel123 |
| event organizer | kleber@gmail.com     | kleber123 |

----------------------------------------
#### 2.3 Purchase Credentials
| Card name      | Card number   |  Card expiration| Card security Code |
| -------------- | ------------- | ---------------- | ------------------ |
| You can choose | 4242 4242 4242 4242 | You can choose | You can choose |

### 3. Application Help

Tech Crafted is equipped with informative fields tailored for diverse sections, including administration, university management, event registration, and a comprehensive reports dashboard.

### 4. Input Validation

**Client-side validation:** Was used in html tags with attributes as "required" that validates empty inputs mostly implemented in admin, university, user, event also for the edit forms. 

**Server-side validation:** We employ policies, middleware, and controllers to scrutinize inputs on the server side. Additionally, at the database level, we utilize PostgreSQL's `CHECK` constraints for enhanced validation.



### 5. Revisions to the Project

#### ER
1. PayPal API has been replaced by Stripe API for ease and compatibility.

2. We use Google and Github's OAuth sign in / sign up API

3. We implemented the Email Trap actor as a controlling API responsible for sending and capturing emails from the platform

4. We implemented the Pusher API controller actor responsible for creating a communication socket for each logged in user.

#### EBD

5. Creation of ENUM for status in the Event table. Use of `CHECK` in the attributes of `start_tickets_qty`, `current_tickets_qty`, `current_price`.

6. Creation of ENUM for Ticket table status.

7. Added `read` attribute to the `Notification` table. Foreign key creation for `event_id` or `user_id`.

8. Creation of the `eventNotications` table that stores edits made to an event.

9. Creation of the `userEventNotifications` table that stores the notification of each user who participates in the event, has a many-to-many relationship with `eventNotifications`.

10. Addition of attribute for logical deletion `is_deleted` in the tables: `Comment, Users and Event`.

11. Creation of tables: eventReport and commentReport that stores reports made by users.

12. Creation of a trigger that, with each update made to an event, generates an eventNotification and a record for each user who has a valid ticket for the changed event.

13. Indexes for full-text-search on attributes `name, address, description`.



### 6. Implementation Details

#### 6.1. Libraries Used

- **Socialite:** Facilitates social authentication in Laravel applications, enabling easy integration with third-party services such as Facebook, Google, etc.

- **Font Awesome:** Provides an extensive collection of vector icons that can be customized and used in web projects to enhance the visual experience.

- **CropperJS:** A JavaScript library that allows users to interactively crop images in the browser, useful for image editing operations.

- **Nominatim:** A geocoding and search service for open geonames, allowing the retrieval of geographic information based on name queries.

- **Simlplesoftwareio/Simple-qrcode:** A Laravel library that simplifies the generation of QR codes in a straightforward and quick manner.

- **Intervention/Image:** A package for image manipulation in Laravel, offering a variety of features for editing and processing images.

- **IntlTelInput:** Provides a user-friendly interface for easy input of international phone numbers, particularly useful in registration forms.

- **Laravel DOMPDF:** Laravel integration with DOMPDF, enabling the generation of PDF documents from HTML views.

#### 6.2. Services

- **Email (Mailtrap.io):** A sandbox service for testing email sending in development environments without sending real messages.

- **Realtime (Pusher):** Facilitates the implementation of real-time features in Laravel, using Pusher as a real-time communication service.

- **Payments (Stripe Payments):** Laravel integration with Stripe, an online payment platform, to facilitate secure and efficient transactions.

#### 6.2 User Stories


| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  AD01          | Administrator Account | Module A | High | **Bernardo**  |  100%  |
|  AD02          | Administrate User-created content | Module A | High | **Bernardo**, Eduardo                 |   100%  | 
|  AD03          | Block and unblock users | Module A | Medium | **Eduardo**                 |   100%  | 
|  AD04          | Delete event or user | Module A | Medium | **Bernardo** , Vicente        |   100%  | 
| AD05           | Manage events report | Module A | Low    |  **Eduardo**                  | 100% |
| AD05           | Manage events report | Module A | Low    |  **Eduardo**                  | 100% |
| AD06(*)        | Create/edit/delete university | Module A | Medium    |  **Bernardo**                  | 100% |
| US01        | View Homepage | Module B | High    |  **Vicente**                  | 100% |
| US02        | View events | Module B | High    |  **Vicente**, Bernardo                 | 100% |
| US03        | Browse Events | Module B | High    |  **Vicente**, Eduardo                 | 100% |
| US04        | Search events | Module B | High    |  **Eduardo**, Vicente                 | 100% |
| US05        | Explore Events by Tag | Module B | Low    |  **Vicente**                 | 100% |
| US06        | View About us page | Module B | Low    |  **Bernardo**                 | 100% |
| US07        | View FAQ/Help page | Module B | Low    |  **Bernardo**                 | 100% |
| VS01        | Sign up | Module C | High   |  **Vicente**                 | 100% |
| VS02        | Sign in | Module C | High   |  **Vicente**                 | 100% |
| VS03        | Sign up OAuth API | Module C | Low  |  **Eduardo**                 | 100% |
| VS04        | Sign in OAuth API | Module C | Low   |  **Eduardo**                 | 100% |
| AU01        | Create event | Module D | High   |  **Bernardo**, Vicente                 | 100% |
| AU02        | Purchase Ticket to Event Stripe API | Module D | Medium   |  **Vicente**            | 100% |
| AU03        | View profile | Module D | Medium   |  **Bernardo**                 | 100% |
| AU04        | Edit profile | Module D | Medium   |  **Bernardo**, Vicente                 | 100% |
| AU05        | Support Profile Picture | Module D | Low   |  **Vicente**, Bernardo   | 100% |
| AU06        | Manage my events | Module D | Low   |  **Bernardo**, Vicente   | 100% |
| AU07        | View Personal Notifications | Module D | Low   |  **Eduardo**   | 100% |
| AU08        | Report an event | Module D | Low   |  **Eduardo**   | 100% |
| AU09        | Manage Invitations Sent/Received | Module D | Low   |  **Eduardo**   | 100% |
| AU10        | Logout | Module D | Low   |  **Eduardo** | 100% |
| EO01        | Edit Event details | Module E | Medium   |  **Bernardo**, Vicente | 100% |
| EO02        | Invite Users | Module E | Low   |  **Eduardo** | 100% |
| EO03        | Manage Available Tickets | Module E | Medium   |  **Bernardo**, Vicente | 100% |
| EO04        | Cancel an event | Module E | High  |  **Bernardo**, Vicente | 100% |
| EO05        | Manage Event Participants | Module E | Low   |  **Bernardo**, Vicente | 100% |
| EO06        | Create Polls | Module E | Low   |  **None** | 0% |
| EO07        | Manage Event's Visibility | Module E | Low   |  **None** | 0% |
| EO08        | Access Statistics on Event | Module E | Low   |  **None** | 0% |
| EO11(*)        | Authenticate ticket | Module E | Low   |  **Bernardo** | 100% |
| EO12(*)        | Connect to Stripe API | Module E | Low   |  **Vicente** | 100% |
| AT01        | View Event's Messages | Module F | High   | **Bernardo**, Vicente | 100% |
| AT02        | Add comments | Module F | High   | **Bernardo**, Vicente | 100% |
| AT03        | Upload files | Module F | Medium   | **Vicente** | 100% |
| AT04        | Leave event | Module F | Medium   | **Vicente** | 100% |
| AT05        | Edit Comment | Module F | Medium   | **Vicente** | 100% |
| AT06        | Delet Comment | Module F | Medium   | **Vicente** | 100% |
| AT07        | Answer Polls | Module F | Low   | **None** | 0% |
| AT08(*)        | Access ticket | Module F | Medium   | **Bernardo** | 100%|
| AT09(*)        | Download ticket pdf | Module F | Low   | **Bernardo** | 100% |
| AT10(*)        | Report comments | Module F | Low   | **Eduardo** | 100% |


(*) Indicates new features defined after ER






---


## A10: Presentation

### 1. Product presentation

A Tech Crafted is an event management website that provides an easily accessible interactive platform, allowing students from around the world to participate in and create events. We offer both free and paid event creation options. Additionally, we provide a discussion environment where participants can interact with others, share files, and engage in conversations about topics relevant to the event.

URL to the product: http://lbaw23g16.lbaw.fe.up.pt  


### 2. Video presentation



[![Video](https://raw.githubusercontent.com/duardoliveiras/tech-crafted-events/main/uploads/aboutus.png)](https://youtu.be/ucvq9tmYUHU)


---


## Revision history

Changes made to the first submission:
#### Second submission  22-12-2023 (01:21)

* Add script `crontab` in Dockerfile 

#### Third submission 22-12-2023 (15:49)
* We need to change the way refunds and event cancellations were made. In the local database, we were able to do all of this within a Transaction. However, the FEUP bank was limiting the waiting time, causing an error.

* We updated the website image links, as the link was not correctly captured in production.

---
Editor: Eduardo Silva

***
Done at 21/12/2023

## Team

* Member 1 [Bernardo Brito](https://github.com/brito-bernardo)
* Member 2 [Eduardo Oliveira](https://github.com/duardoliveiras)
* Member 3 [Vicente Damasceno](https://github.com/Vicente-MD)


