# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
The design of the database was approached based on the ER-diagram made in the previous chapter. This section provides the complete specification for each database table with their columns, including their data types, constraints, and additional information. The tables also show foreign key relationships to demonstrate connections between entities. The database structure is also visualized in a diagram using DB Designer.

User
Represents a registered user of the system.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|user_id|INT|auto-increment |Identifier of the user|Primary Key| PK|
|name|VARCHAR(100)|Not Null|Full name of the user||| 
|email|VARCHAR(255)|Not Null|Email address|Unique|| 
|user_type|ENUM('customer', 'admin')|Not Null|Role in system|DEFAULT 'customer'||
|created_at|TIMESTAMP|Not Null|Creation time|DEFAULT CURRENT_TIMESTAMP||

Resource
Represents a facility that can be reserved.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|resource_id|INT|auto-increment|Identifier of resource|Primary Key|PK|
|name|VARCHAR(100)|Not Null|Resource name|||
|description|TEXT||Description of the resource|||
|resource_type|ENUM('pool', 'sauna', 'gym')|Not Null|Type of facility|||

Timeslot
Represents a specific time period when a resource can be reserved

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|slot_id|INT|auto-increment|Identifier of a timeslot|Primary Key|PK|
|resource_id|INT|Not Null|Related resource|Foreign key| FK -> Resource(resource_id)|
|start_time|DATETIME|Not Null|Slot start (date & time)|||
|end_time|DATETIME|Not Null|Slot end(date & time)|||

Reservation
Represents a reservation made by a user for a specific timeslot

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|reservation_id|INT|auto-increment|Identifier of a reservation|Primary Key|PK|
|user_id|INT|Not Null|User who made the reservation|Foreign key| FK -> User(user_id)|
|slot_id|INT|Not Null|Booked timeslot|Foreign key, Unique| FK -> Timeslot(slot_id)|
|status|ENUM('pending', 'confirmed', 'cancelled', 'completed')||Status of the reservation|DEFAULT 'pending'||
|created_at|DATETIME|Not Null|Time reservation as made|DEFAULT CURRENT_TIMESTAMP||


Diagram made with DB Designer.

<img width="1197" height="264" alt="image" src="https://github.com/user-attachments/assets/bb0eca71-c09c-42be-b61f-462cb98e83d2" />

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
Minna did not use AI.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design and diagram|Oliver Saari|4 h| 
|Database implementation|Janne Tuikka|1,5h| 
|Update on README file|Minna Väänänen|3h| 
|||| 
|||| 