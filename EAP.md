# EAP: Architecture Specification and Prototype

## A7: Web Resources Specification

This document outlines the architecture of the web application 'Tech Crafted,' providing comprehensive documentation for resource cataloging, individual resource properties, and the expected JSON response formats. Adhering to the OpenAPI standard, this specification is presented in YAML format.

The artifact offers a detailed guide to the Tech Crafted application, encompassing the CRUD (Create, Read, Update, Delete) operations for each resource incorporated in the vertical prototype. This documentation serves as a valuable reference for understanding the structure and functionality of Tech Crafted, facilitating effective development and maintenance of the event booking application.

### 1\. Overview

<table>
<tr>
<td>

**M01: Authentication**
</td>
<td>Web resources associated with user authentication, includes the following system features: login/logout, registration, credential recovery.</td>
</tr>
<tr>
<td>

**M02: User**
</td>
<td>Web resources associated with profile and ticket management, includes the following system features: view profile, edit profile, view events, view notifications.</td>
</tr>
<tr>
<td>

**M03: Administration/Static Pages**
</td>
<td>Web resources associated with administration profile management, includes the following system features: delete events, view reports, ban users. Web resources with static content are associated with this module: homepage, about and help/faq.</td>
</tr>
<tr>
<td>

**M04: Event**
</td>
<td>Web resources associated with events, includes the following system features: view event, create event, update event, view event's comment, buy/sell tickets, report event.</td>
</tr>
<tr>
<td>

**M05: Search**
</td>
<td>Web resources associated with Event's search, includes the following system features: search events, select tags, filter events.</td>
</tr>
</table>

### 2\. Permissions

<table>
<tr>
<td>

**PUB**
</td>
<td>Public</td>
<td>Users without privilege(Visitor)</td>
</tr>
<tr>
<td>

**USR**
</td>
<td>User</td>
<td>Authenticated users</td>
</tr>
<tr>
<td>

**EVO**
</td>
<td>Event Organizer</td>
<td>Users that created the event</td>
</tr>
<tr>
<td>

**ATT**
</td>
<td>Attendee</td>
<td>Users that are attending to an event</td>
</tr>
<tr>
<td>

**ADM**
</td>
<td>Administrator</td>
<td>System administrators</td>
</tr>
</table>

### 3\. OpenAPI Specification

```yaml
openapi: 3.0.0

info:
  version: "1.0"
  title: "Event"
  description: "Web Resources Specification (A7)"

servers:
  - url: http://lbaw.fe.up.pt
    description: Production server


paths:
  /login:
    get:
      operationId: R101
      summary: "R101: Login Form"
      description: "Display login form. Access: PUB"
      tags:
        - "M01: Authentication"
      responses:
        "200":
          description: "OK; Display Login UI."
    post:
      operationId: R102
      summary: "R102: Login Action"
      description: "Process login form submission. Access: PUB"
      tags:
        - "M01: Authentication"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password
      responses:
        "302":
          description: "Redirect after processing is finished."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Authentication successful; redirect to the main page."
                  value: "/"
                302Error:
                  description: "Authentication failed; redirect to the login page."
                  value: "/login"
  /logout:
    post:
      operationId: R103
      summary: "R103: Logout Action"
      description: "Logout current authenticated user. Access: USR, ADM"
      tags:
        - "M01: Authentication"
      responses:
        "302":
          description: "Redirect after processing ends."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Logout successful; redirect to the login page."
                  value: "/login"
  /register:
    get:
      operationId: R104
      summary: "R104: Register Form"
      description: "Display new user registration form. Access: PUB"
      tags:
        - "M01: Authentication"
      responses:
        "200":
          description: "OK; Display Registration UI."
    post:
      operationId: R105
      summary: "R106: Register Action"
      description: "Process registration form submission. Access: PUB"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
                password:
                  type: string
              required:
                - username
                - email
                - password
      responses:
        "302":
          description: "Redirect after processing is finished."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Registration successful; redirect to the main page."
                  value: "/"
                302Error:
                  description: "Registration failed; redirect to the register page."
                  value: "/register"
  /profile/{id}:
    get:
      operationId: R201
      summary: "R201: View user profile"
      description: "Display individual user profile. Access: USR"
      tags:
        - "M02: User"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK; Display Account Profile."
  /profile/{id}/edit:
    post:
      operationId: R203
      summary: "R203: Process user profile changes"
      description: "Process changes made to individual user profile. Access: USR"
      tags:
        - "M02: User"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
                phoneno:
                  type: string
                birthdate:
                  type: string
      responses:
        "302":
          description: "Redirect after processing is finished."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "OK; Redirect to user profile page."
                  value: "/profile/{id}"
                302Error:
                  description: "Edit failed; Redirect to edit page."
                  value: "/profile/{id}/edit"
  /profile/{id}/destroy:
    post:
      operationId: R204
      summary: "R204: Remove User"
      description: "Removes access to a user account. Access: USR, ADM"
      tags:
        - "M02: User"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK; Account access removed."
  /notifications:
    get:
      operationId: R205
      summary: "R205: Show notifications page"
      description: "Renders notifications index page. Access: USR, ADM"
      tags:
        - "M02: User"
      responses:
        "200":
          description: "OK; Show notifications page."
  /notifications/mark-read/{notification}:
    post:
      operationId: R206
      summary: "R206: Mark notification as read"
      description: "Flags a notification as read. Access: USR, ADM"
      tags:
        - "M02: User"
      parameters:
        - in: path
          name: notification
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Object containing response details."
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
  /home:
    get:
      operationId: R301
      summary: "R301: Show homepage"
      description: "Renders home page. Access: PUB"
      tags:
        - "M03: Administration/Static Pages"
      responses:
        "200":
          description: "OK; Display home page."
  /help:
    get:
      operationId: R302
      summary: "R302: Show help page"
      description: "Renders help page. Access: PUB"
      tags:
        - "M03: Administration/Static Pages"
      responses:
        "200":
          description: "OK; Display help page."
  /about:
    get:
      operationId: R303
      summary: "R303: Show 'About us' page"
      description: "Renders 'About us' page. Access: PUB"
      tags:
        - "M03: Administration/Static Pages"
      responses:
        "200":
          description: "OK; Display 'About us' page."
  /admin/dashboard:
    get:
      operationId: R304
      summary: "R304: Show administration dashboard"
      description: "Displays the administrator's dashboard, containing administrator exclusive actions. Access: ADM"
      tags:
        - "M03: Administration/Static Pages"
      responses:
        "200":
          description: "OK; Display administration dashboard."
  /events/{event}:
    get:
      operationId: R401
      summary: "R401: Show event page"
      description: "Renders event page. Access: PUB"
      tags:
        - "M04: Events"
      parameters:
        - in: path
          name: event
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK; Show event page."
  /my-events:
    get:
      operationId: R402
      summary: "R402: Show own events list page"
      description: "Renders event organiser's events list page. Access: EVO"
      tags:
        - "M04: Events"
      responses:
        "200":
          description: "OK; Show own events list page."
  /events/{event}/ticket/buy:
    get:
      operationId: R403
      summary: "R403: Show ticket purchase page"
      description: "Renders ticket purchase page. Access: USR"
      tags:
        - "M04: Events"
      parameters:
        - in: path
          name: event
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK; Show ticket purchase page."
  /events/{event}/ticket/acquire:
    post:
      operationId: R404
      summary: "R404: Reserve a ticket for the current user. Access: USR"
      description: "Reserves a ticket for the current user; status is promoted to ATT for this event. If the event has a cost, this redirects to the purchase page."
      tags:
        - "M04: Events"
      parameters:
        - in: path
          name: event
          schema:
            type: integer
          required: true
      responses:
        "302":
          description: "Redirect after processing is finished."
          headers:
            Location:
              schema:
                type: string
              examples:
                302SuccessFree:
                  description: "OK; Redirect to the event page."
                  value: "/events/{event}"
                302SuccessPaid:
                  description: "OK; Redirect to the payment page."
                  value: "/events/{event}/ticket/buy"
                302Error:
                  description: "Edit failed; Redirect to the previous page."
  /events/{event}/discussion:
    get:
      operationId: R405
      summary: "R405: Show event discussion page"
      description: "Renders ticket purchase page. Access: ATT, ADM, EVO"
      tags:
        - "M04: Events"
      parameters:
        - in: path
          name: event
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK; Show ticket purchase page."
        "403":
          description: "Refused; the user does not have enough privileges."
  /events/{event}/discussion/{discussion}/comment:
    post:
      operationId: R406
      summary: "R406: Post comment"
      description: "Posts a new comment under the specified discussion. Access: ATT, ADM, EVO"
      tags:
        - "M04: Events"
      parameters:
        - in: path
          name: event
          schema:
            type: integer
          required: true
        - in: path
          name: discussion
          schema:
            type: integer
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
      responses:
        "302":
          description: "OK; Redirect to discussion page."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "OK; Redirect to discussion page."
                  value: "/events/{event}/discussion/{discussion}"
  /comments/{comment}/toggle-vote/{voteType}:
    post:
      operationId: R407
      summary: "R406: Vote on comment"
      description: "Creates a new vote on a certain comment. Access: ATT, ADM, EVO"
      tags:
        - "M04: Events"
      parameters:
        - in: path
          name: comment
          schema:
            type: integer
          required: true
        - in: path
          name: voteType
          schema:
            type: integer
          required: true
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
      responses:
        "200":
          description: "Object containing response details."
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  newVoteType:
                    type: integer
                  voteCount:
                    type: integer
...
```

---

## A8: Vertical prototype

The Vertical Prototype for 'Tech Crafted' implements high-priority features from common and theme requirements. This validates the architecture and familiarizes stakeholders with project technologies. Utilizing the LBAW Framework, it covers UI, business logic, and data access. The prototype includes pages for viewing, inserting, editing, and removing information, with controlled access permissions and clear error/success messages.

### 1\. Implemented Features

#### 1.1. Implemented User Stories

| User Story reference | Name | Priority | Description |
|----------------------|------|----------|-------------|
| AD01 | Administrator Account | High | As an Administrator User, I aim to create an admin account, granting me privileged access to Tech Crafted data and functionalities needed to maintain the service. |
| AD02 | Administrate User-created content | High | As an administrator, I need to have privileged access to user, event, and forum information, so that I may regulate the content published onto the service. |
| US01 | View Homepage | High | As a user, I want to be able to seamlessly navigate Tech Crafted's homepage, where I can choose to what to do. |
| US02 | View events | High | As a user, I want the ability to easily access information when viewing events on Tech Crafted. |
| US04 | Search Events | High | As a user, I want to be able to search for events through text, so that I may locate specific events. |
| VS01 | Sign up | High | As a visitor, I aim to register in the system, enabling me to authenticate myself within it. |
| VS02 | Sign in | High | As a visitor, I desire to authenticate myself within the system to gain access to attendee or organize events. |
| AU01 | Create event | High | As a user, I want to be able to create my own event, so that I may promote it and give people an easy way to get admission to it. |
| EO04 | Cancel an event | High | As an event organizer, I aim to have the option to cancel events, as there are situations when unforeseen circumstances necessitate event cancellations or rescheduling. |
| AT01 | View Event's Messages | High | As an attendee, my goal is to have the ability to view and participate in forum discussions before and during the event, enhancing my engagement and interaction with other attendees. |
| AT02 | Add comments | High | As an attendee, I desire the capability to add comments during the event, fostering interactive engagement and enabling me to share insights and opinions with fellow participants. |

...

#### 1.2. Implemented Web Resources


M01: Authentication

### M01: Authentication

| Web Resource Reference | URL                    |
|------------------------|------------------------|
| R101: Login Form        | `GET /login`           |
| R102: Login Action      | `POST /login`          |
| R103: Logout Action     | `POST /logout`         |
| R104: Register Form     | `GET /register`        |
| R105: Register Action   | `POST /register`       |


### M02: User

| Web Resource Reference | URL                            |
|------------------------|--------------------------------|
| R201: View Profile      | `GET /profile/{id}`            |
| R202: Edit Profile Form | `GET /profile/{id}/edit`       |
| R203: Edit Profile Action| `POST /profile/{id}/edit`      |
| R204: Delete Profile Action | `POST /profile/{id}/destroy`  |


### M03: Administration/Static Pages

| Web Resource Reference | URL                            |
|------------------------|--------------------------------|
| R301: About             | `GET /about`                    |
| R302: Help              | `GET /help`                     |
| R303: Admin Dashboard   | `GET /admin/dashboard`          |


### M04: Event

| Web Resource Reference | URL                                      |
|------------------------|------------------------------------------|
| R401: Home - list of events and filters      | `GET /home`                          |
| R402: View Event details | `GET /event/{id}`                        |
| R403: Create Event       | `POST /event/{id}`                      |
| R404: View event's comments | `GET /events/{event_id}/discussion`    |
| R405: Comment in event's discussion | `POST /events/{event}/discussion/{discussion}/comment` |
| R406: Add vote to comment | `POST /comments/{comment}/toggle-vote/{voteType}` |
| R407: See my events      | `GET /my-events`                       |


### M05: Search

| Web Resource Reference | URL                                                   |
|------------------------|-------------------------------------------------------|
| R501: Home - list of events and filters      | `GET /home` or  `GET /events` with query parameters `eventType`, `location`, `date-filter`, `full-text-search` |



The code is available at
https://github.com/duardoliveiras/tech-crafted-events

---

Done at 20/11/2023

* Member 1 [Bernardo Brito](https://github.com/brito-bernardo)
* Member 2 [Eduardo Oliveira](https://github.com/duardoliveiras)
* Member 3 [Vicente Damasceno](https://github.com/Vicente-MD)