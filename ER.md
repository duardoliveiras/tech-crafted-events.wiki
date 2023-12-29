# ER: Requirements Specification Component

*  **Project vision:** \
   The Tech Crafted project envisions creating a versatile and accessible platform that brings together universities throughout the world, offering a comprehensive solution for event organization, promotion, and participation. With easy access across various devices and an intuitive interface, we aspire to enhance the experience for organizers, attendees, and administrators, fostering active engagement and the success of academic and cultural events of every campus.


## A1: Tech Crafted

Tech Crafted is a web service developed by a small team of students targeted towards organizations looking to organize events, as well as individuals wishing to attend and comment on organized events.

The goal of this product is to act as a platform for any member of an university to organize, schedule, promote and sell tickets to upcoming events, keep track of attendance metrics and manage official forums, while also being able to be used by individuals to search for upcoming and current events, manage attendance to upcoming events and comment and participate on dedicated forums for each event.

Any account may have access to the aforementioned features, with unauthenticated users still being able to search the event database and view each event's forums. In addition to these, certain accounts may also be administrator accounts, who have access to higher privileges in order to facilitate system management, such as full control over user accounts. Additionally, event creators get access to a subset of the administration tools for managing their events' forums.

In addition to the main features stated above, Tech Crafted is to be as accessible as possible on a wide range of devices, from desktop to mobile, while providing an intuitive user interface.


---

## A2: Actors and User stories

The artifact's primary objective is to enhance communication and understanding of project requirements by defining clear actors (users) and their respective user stories. This documentation simplifies the process of specifying how individuals interact with Tech Crafted, ensuring a more efficient and focused development process.

### 1. Actors

The information following below is regarding Tech Crafted actors.

![actors](https://raw.githubusercontent.com/duardoliveiras/tech-crafted-events/main/uploads/actors.png)

Figure 1: Stackholder

<table>
<tr>
<td>

**Actors**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>
Administrator
</td>
<td>
Administrators possess the authority to delete accounts and events, particularly those deemed offensive or hateful, and look into events without attending.
</td>
</tr>

<tr>
<td>
PayPal API
</td>
<td>
PayPal API is responsible for authenticating the user, receiving and confirming payment.
</td>
</tr>

<tr>
<td>
OAuth API
</td>
<td>
External API that can be used to register and authenticate system users.
</td>
</tr>

<tr>
<td>
User
</td>
<td>
Regular users have access to visualize events in different regions and search for them.
</td>
</tr>
</tr>
<tr>
<td>
Visitor
</td>
<td>
Unauthenticated users can visualize events in different regions and also have the option to sign in and sign up.
</td>
</tr>
<tr>
<td>
Authenticated User
</td>
<td>
Authenticated users may subscribe to events, create events, report an event, be invited by an Event Organizer to attend to an event, buy a ticket and edit their own profile.
</td>
</tr>
<tr>
<td>
Event organizer
</td>
<td>
A user who initiates events and has the ability to control event details, visibility, invite authenticated users and sell tickets. Additionally, this user holds the authority to oversee their event's forum, including the deletion and addition of comments.
</td>
</tr>
<tr>
<td>
Attendee
</td>
<td>
Users attending an event have access to the event's forum and can participate by posting comments.
</td>
</tr>
</table>


### 2. User Stories

In Tech Crafted, we organize user stories by actor, presenting a structured table that includes unique identifiers, story names, priorities, and detailed descriptions, adhering to best practices for efficient project development.

#### 2.1. Administrator
<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Story name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>AD01</td>
<td>Administrator Account</td>
<td>High</td>
<td>
As an Administrator User, I aim to create an admin account, granting me privileged access to Tech Crafted data and functionalities needed to maintain the service.
</td>
</tr>
<tr>
<td>AD02</td>
<td>Administrate User-created content</td>
<td>High</td>
<td>
As an administrator, I need to have privileged access to user, event, and forum information, so that I may regulate the content published onto the service.
</td>
<tr>
<td>AD03</td>
<td>Block and unblock users</td>
<td>Medium</td>
<td>
As an administrator, I want the ability to block and unblock users, so that I may punish users improperly using the platform, while being able to rectify any unjust bans.
</td>
</tr>
<tr>
<td>AD04</td>
<td>Delete event or user</td>
<td>Medium</td>
<td>
As an administrator, I want the capability to delete both users and events, enabling me to enforce penalties for inappropriate or hateful behavior.
</td>
</tr>
<tr>
<td>AD05</td>
<td>Manage events report</td>
<td>Low</td>
<td>
As an Administrator, I want to manage event reports, so I can take action against inappropriate or hateful behavior.
</td>
</tr>
</table>

#### 2.2. User

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Story name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>US01</td>
<td>View Homepage</td>
<td>High</td>
<td>

As a user, I want to be able to seamlessly navigate Tech Crafted's homepage, where I can choose to what to do.
</td>
</tr>
<tr>
<td>US02</td>
<td>View events</td>
<td>High</td>
<td>
As a user, I want the ability to easily access information when viewing events on Tech Crafted.
</td>


<tr>
<td>US03</td>
<td>Browse Events</td>
<td>High</td>
<td>
As a user, I want to be able to browse events, so that I may find new events that interest me.
</td>
</tr>

<tr>
<td>US04</td>
<td>Search Events</td>
<td>High</td>
<td>
As a user, I want to be able to search for events through text, so that I may locate specific events.
</td>
</tr>

<tr>
<td>US05</td>
<td>Explore Events by Tag</td>
<td>Low</td>
<td>
As a user, I want to be able to search for events through the use of tags, so that I may easily find events I like based on specific preferences.
</td>
</tr>

<tr>
<td>US06</td>
<td>View About us page</td>
<td>Low</td>
<td>
As a user, I want to easily get to know more about this platform on the About Us page, including details about its development, purpose, and creators.
</td>
</tr>


<tr>
<td>US07</td>
<td>View FAQ/Help page</td>
<td>Low</td>
<td>
As a user, I desire to access useful information about Tech Crafted's FAQs and help resources to better understand the platform's functionality and how to use it effectively.
</td>
</tr>




</table>

#### 2.3. Visitor

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>VS01</td>
<td>Sign up</td>
<td>High</td>
<td>
As a visitor, I aim to register in the system, enabling me to authenticate myself within it
</td>
</tr>

<tr>
<td>VS02</td>
<td>Sign in</td>
<td>High</td>
<td>
As a visitor, I desire to authenticate myself within the system to gain access to attendee or organize events.
</td>
</tr>

<tr>
<td>VS03</td>
<td>Sign up OAuth API</td>
<td>Low</td>
<td>
As a visitor, I want to sign up using my Google account
</td>
</tr>

<tr>
<td>VS04 </td>
<td>Sign in OAuth API</td>
<td>Low</td>
<td>
As a visitor I want to authenticate with my Google account
</td>
</tr>


</table>

#### 2.4. Authenticated User

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Story name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>AU01</td>
<td>Create event</td>
<td>High</td>
<td>
As a user, I want to be able to create my own event, so that I may promote it and give people an easy way to get admission to it.
</td>
</tr>
<tr>
<td>AU02</td>
<td>Purchase Ticket to Event PayPal API</td>
<td>Medium</td>
<td>
As a user, I want to be able to buy tickets to events. Then I will be redirected to a PayPal window to make the payment.
</td>

<tr>
<td>AU03</td>
<td>View Profile</td>
<td>Medium</td>
<td>
As a user, I desire to have my information in my own account to be able to subscribe and create events.
</td>
</tr>
</tr>
<tr>
<td>AU04</td>
<td>Edit Profile</td>
<td>Medium</td>
<td>
As a user, I wish to update my information when it becomes outdated.
</td>
</tr>

<tr>
<td>AU05</td>
<td>Suporte Profile Picture</td>
<td>Low</td>
<td>
As a user, I wish to upload a picture of myself to my profile in order to have more information about myself.
</td>
</tr>

<tr>
<td>AU06</td>
<td>Manage my events</td>
<td>Low</td>
<td>
As a user, I want to easily be aware of information of the events I'm subscribed to, in order to keep myself on top of any news regarding it.
</td>
</tr>

<tr>
<td>AU07</td>
<td>View Personal Notifications</td>
<td>Low</td>
<td>
As a user, I want to be notified by Tech Crafted's platform about my events and forums, so as to be informed of any important information that concerns me.
</td>
</tr>
<tr>
<td>AU08</td>
<td>Report an event</td>
<td>Low</td>
<td>
As a user, I want to be able to report an account or an event that is against the platform guidelines, in order to help the administrators moderate the service.
</td>
</tr>
<td>AU09</td>
<td>Manage Invitations Sent/Received</td>
<td>Low</td>
<td>
As a user, I want to be able to have control over the invitations I have sent or received in Tech Crafted's platform, so that I may moderate who can attend my events.
</td>
</tr>

<tr>
<td>AU10</td>
<td>Logout</td>
<td>Low</td>
<td>
As a user, I want to be able to log out of my account by clicking on a "Logout" link in the user interface so that I can securely end my session.
</td>
</tr>
</table>

#### 2.5. Event Organizer

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>EO01</td>
<td>Edit Event Details</td>
<td>Medium</td>
<td>
As an event organizer, I would like to edit my event's information, in case some new update to it must be published.
</td>
</tr>
<tr>
<td>EO02</td>
<td>Invite Users</td>
<td>Medium</td>
<td>
As an event organizer, I desire to invite others users to attend my event.
</td>
</tr>

<tr>
<td>EO03</td>
<td>Manage Available Tickets</td>
<td>Medium</td>
<td>
As an event organizer, I seek the capability to manage the availability of tickets for my event, as there are occasions when I need to control ticket availability based on various factors.
</td>
</tr>

<tr>
<td>EO04</td>
<td>Cancel an event</td>
<td>High</td>
<td>
As an event organizer, I aim to have the option to cancel events, as there are situations when unforeseen circumstances necessitate event cancellations or rescheduling.
</td>
</tr>

<tr>
<td>EO05</td>
<td>Manage Event Participants</td>
<td>Low</td>
<td>

As an event organizer, I want to have control over who is in my event, so as to prevent undesired users from attending.
</td>
</tr>
<tr>
<td>EO06</td>
<td>Create Polls</td>
<td>Low</td>
<td>
As an event organizer, I desire to create polls to help my public interact with the event.
</td>
</tr>

<tr>
<td>EO07</td>
<td>Manage Event's Visibility</td>
<td>Low</td>
<td>
As an event organizer, I need the ability to manage my event's visibility because there are times when I want to control who can view it or keep it private for specific reasons.
</td>
</tr>

<tr>
<td>EO08</td>
<td>Access Statistics on Event</td>
<td>Low</td>
<td>
As an event organizer, I want access to statistics regarding event participation because it helps me gather insights into attendee engagement and assess the success of my events.
</td>
</tr>

</table>

#### 2.6. Attendee

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>AT01</td>
<td>View Event's Messages</td>
<td>High</td>
<td>

As an attendee, my goal is to have the ability to view and participate in forum discussions before and during  the event, enhancing my engagement and interaction with other attendees.
</td>
</tr>
<tr>
<td>AT02</td>
<td>Add comments</td>
<td>High</td>
<td>
As an attendee, I desire the capability to add comments during the event, fostering interactive engagement and enabling me to share insights and opinions with fellow participants.
</td>
</tr>


<tr>
<td>AT03</td>
<td>Upload files</td>
<td>Medium</td>
<td>
As an attendee, I wish to have the option to upload files during the event, facilitating the sharing of relevant documents and resources with other participants.
</td>
</tr>

<tr>
<td>AT04</td>
<td>Leave event</td>
<td>Medium</td>
<td>

As an attendee, I want the ability to leave an event when needed, ensuring I have control over my event participation and availability.
</td>
</tr>

<tr>
<td>AT05</td>
<td>Edit Comment</td>
<td>Medium</td>
<td>
As an attendee, I desire the ability to edit my comments during the event, enabling me to refine and update my contributions as necessary.
</td>
</tr>

<tr>
<td>AT06</td>
<td>Delet Comment</td>
<td>Medium</td>
<td>
As an attendee, I seek the option to delete my comments during the event, allowing me to manage and remove any contributions that may no longer be relevant or appropriate.
</td>
</tr>

<tr>
<td>AT07</td>
<td>Answer Polls</td>
<td>Low</td>
<td>
As an attendee, I aspire to be able to respond to polls during the event, allowing me to actively participate in interactive surveys and contribute to the event's discussions.
</td>
</tr>



</table>



### 3. Supplementary Requirements

Outlined below are the business rules, technical requirements, and restrictions for Tech Crafted:

#### 3.1. Business rules

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Name**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>BR01</td>
<td>Event Visibility Settings</td>
<td>

Events can be public or private. Private events are not shown in search results.
</td>
</tr>
<tr>
<td>BR02</td>
<td>Administrator Account Distinctiveness</td>
<td>

Administrator accounts are independent of the user accounts, i.e. they cannot create or participate in events.
</td>

</tr>
<tr>
<td>BR03</td>
<td>Data Anonymization on Account Deletion</td>
<td>
Upon account deletion, shared user data (e.g. comments, reviews, likes) is kept but is made anonymous
</td>
</tr>

</tr>
<tr>
<td>BR04</td>
<td>Edit/delete comment</td>
<td>
An authenticated user will only be able to edit or delete their own comments.
</td>
</tr>

</tr>
<tr>
<td>BR05</td>
<td>Attend an event</td>
<td>
An authenticated user will only be able to participate in an event if the current date is less than the event date and there are still places available
</td>
</tr>

</tr>
<tr>
<td>BR06</td>
<td>New event date</td>
<td>
A new event can only be created with a date later than at least 1 day from the current day.
</td>
</tr>



</table>


#### 3.2. Technical requirements

| Identifier | Type             | Description                                                                                                                                     |
|------------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| TR01       | Performance      | The system should have response times shorter than 2s to ensure the user's attention.                                                        |
| **TR02**       | **Robustness**       | **The system must be prepared to handle and continue operating when runtime errors occur.**                                                       |
| TR03       | Scalability      | The system must be prepared to deal with the growth in the number of users and their actions.                                                    |
| TR04       | Accessibility    | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use.    |
| TR05       | Development      | Tech Crafted is a web service developed by a small team of students.                                                                            |
| **TR06**   | **Usability**    | **Designed for event organizers and event attendees, providing a straightforward user experience.**                    |
| TR07       | Functionality    | Act as a platform for any member of a university to organize, schedule, promote, and sell tickets to upcoming events, track attendance metrics, and manage official forums. |
| TR08       | Functionality    | Any account may have access to the platform features, with unauthenticated users being able to search the event database.  |
| **TR09**   | **Security**     | **Certain accounts may have higher privileges, such as full control over user accounts, making them administrator accounts.**                      |
| **TR10**       | **Usability**        | **Tech Crafted should be accessible on a wide range of devices, from desktop to mobile, while providing an intuitive user interface.**             |




#### 3.3. Restrictions

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Name**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>RT01</td>
<td>Backend</td>
<td>

The backend of the system should be developed using Laravel framework.
</td>
</tr>
<tr>
<td>RT02</td>
<td>Frontend</td>
<td>

The interface of the system must be also prepared using Laravel, using Blade.
</td>
</tr>
<tr>
<td>RT03</td>
<td>Database</td>
<td>

The database must be developed using PostgreSQL.
</td>
</tr>
</table>


---


## A3: Information Architecture

The artifact goals for Tech Crafted, an event platform, are to streamline event management, enhance user engagement, and provide a secure and user-friendly experience. This includes efficient event creation, robust attendee interaction tools, and data security measures to ensure a seamless and enjoyable event hosting and participation process.


### 1. Sitemap

Tech Crafted is organized into 6 main areas. Our static pages allow you to read information about our website and also register or log in. The admin area where the administrator can access the admin panel. The event organizer area, where you can view information about the created event, such as the remaining number of tickets, the number of participants, and also analytical data. The participant area where you can see all registered events and also have the option to cancel registration. The visitor area can only search for events and view events. The user section includes various profile settings pages, event creation, notifications, PayPal payment, and access to the forum.

The following image shows the Tech Crafted application sitemap:
![sitemap](https://raw.githubusercontent.com/duardoliveiras/tech-crafted-events/main/uploads/sitemap.png)

Figure 2: Sitemap


### 2. Wireframes

The wireframes for item UI11 (create event)  and UI15 (search for events) can be seen in more detail in figure 2 and figure 3, respectively.

#### UI11: Create Event
![tela_create_event_desc](https://raw.githubusercontent.com/duardoliveiras/tech-crafted-events/main/uploads/create_event.png)

Figure 3: Create event

#### UI15: Events Page

![tela_events_desc](https://raw.githubusercontent.com/duardoliveiras/tech-crafted-events/main/uploads/events.png)

Figure 4: Events page




---
Editor: Bernardo Brito
***
GROUP2316, 01/10/2023

* Member 1 [Bernardo Brito](https://github.com/brito-bernardo)
* Member 2 [Eduardo Oliveira](https://github.com/duardoliveiras)
* Member 3 [Vicente Damasceno](https://github.com/Vicente-MD)
