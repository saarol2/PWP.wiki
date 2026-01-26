# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

In this project, we are planning to implement a reservation API for a public swimming facility. The reservation API offers different functionalities to make reservation process easy, convenient and avoid issues like double bookings. The open and booked slots are open for everyone to see, but reservations can be made only by registered users signed in with their credentials. Managing reservations for shared and limited facilities requires a centralized and reliable system. 

This API could exist as a part of the public swimming facility’s website or application where they need a reservation system. It could have multiple reservable resources, such as pools, saunas, and gyms. The API controls the reservations for each facility, and users can choose from open slots to make a new reservation. It would allow users to change or remove bookings as well. This API would make the reservation system work optimally and smoothly.   

The API will store information about the facilities and reservations as well as of the users who made the reservations. It will return information if the user is allowed to make reservations, then provide information about available facilities and open timeslots. After that, a reservation can be created for a selected timeslot, which is then stored and updated through the API. The API focuses on managing reservation-related data and does not handle authentication, payments, or user interfaces. 

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

There are four major concepts/entities in our API: User, Reservation, Timeslot, and Resource.


Resource is a facility, which can be reserved. Resource type indicates which type of resource it is (swimming pool, sauna, gym area, etc.). It also has a name and description which are beneficial for the user that wants to reserve it. In the API, the resource is identified by a Resource ID.

A Timeslot represents a specific period, when a resource can be reserved. A timeslot must always relate to a resource. A single resource can have multiple timeslots, though single timeslot can not relate to multiple resources. Timeslot ID attribute is used to identify timeslots. It also has start time and end time attributes to determine the timeframe. If timeslot object doesn't relate to any reservation object, it means that it is not reserved.

When a timeslot is reserved, a Reservation object is created. Timeslot can have 0 or 1 reservations, but Reservation MUST relate to a timeslot in order to exist. Reservation has a Reservation ID for identifying, a timestamp to indicate when the reservation was made, and status to indicate the state of the reservation. Reservation also must belong to the user that created it.

Registered users can book multiple reservations, while single reservation can belong to only one user. Users are identified by User ID attribute. User also has name, email and user type attributes. User type is used to determine the type of the user (customer/admin). Later in the implementation, it is easy to restrict access for specific functionalities by user type. For example, a customer should not be able to post new resources and timeslots or delete them.

<img width="1328" height="648" alt="ER-diagram" src="https://github.com/user-attachments/assets/6764300e-27d6-49ce-b993-69f7f81801fc" />


---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

One human-usable client is a web-based application for customers to make and edit reservations for a public swimming facility. The client uses the API to retrieve information about open timeslots of all facilities and retrieves the user-specific reservations for users to edit and see those. The client retrieves available timeslots, creates, updates and cancels reservations, and retrieves user-specific data from the API.

One machine-to-machine service that could use the API is a notification system that notifies users about their upcoming reservations. This service retrieves reservation data about the upcoming reservations of users and sends a notification to them to remind them of their reservations. The service does not create or modify reservations and relies on the API as a source of information. 

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

Link to the APIs documentation webpage: [[Easy!Appointment](https://easyappointments.org/documentation/rest-api/)]

Easy!Appointment is an OpenSource scheluder for online booking. It's an simple API for handling appointments and has a lot of similarity to our project work. Easy!Appointment API follows REST, including CRUD requests, also providing usage of hypermedia.

What comes to REST principles, the client and the server are shown independent, communicating through requests. It's statelessness as states can be change with hypermedia. It presumably cacheable as server response can be cached (appointment verified) and layered as there can be f.e. security verification in middle of the client and the server.

As what comes to being a REST API, the API is handling all information through HTTP requests GET, POST, PUT and DELETE, where GET accepts extra parameters. Format for data transaction is JSON and giving status codes.

![searchpic](https://github.com/user-attachments/assets/b4beb545-1811-4e19-8287-73e8569deaac)

Picture: A screenshot from Easy!Appointment [github documentation page](https://github.com/alextselegidis/easyappointments/blob/main/docs/rest-api.md)


The API provides use of hypermedia in terms where client can choose time table via hyperlinks, following HATEOAS, connectedness.

![hypermedia](https://github.com/user-attachments/assets/6c243d43-4c3c-43ba-9acc-0f45aefde814)

Pictrure: A screenshot of Hypermedia usage on [Demo of Easy!Appointment](https://demo.easyappointments.org/)


In examples provided can be seen the URI design and following the stateless interaction, where request is passing the information:

**GET /api/v1/appointments[/:id]** Get all the appointments or a specific one by providing the ID in the URI [Source: documentation].




**A client using API:**

The API provides demo of the API. Here is an example of client using the Api demonstration from browsers address bar point of view and getting headers via curl to show basic information. 

![barit](https://github.com/user-attachments/assets/3168c54d-2128-4c28-a024-90a04c4dbc54)

Picture: Screenshots of browsers URIs on different part of content in [Demo of Easy!Appointment](https://demo.easyappointments.org/index.php)


![curl](https://github.com/user-attachments/assets/61c6180c-237d-4e2e-bac9-47a926e4fe62)

Picture: Screenshot when fetching headers from APIs Demo page via curl.


Sources: 

Documentation: (https://easyappointments.org/documentation/rest-api/)

Demo: (https://demo.easyappointments.org/index.php)

Github: (https://github.com/alextselegidis/easyappointments/blob/main/docs/rest-api.md)


---

# Use of AI
Minna and Oliver did not use AI in any point.
Janne, checked grammar using AI (ChatGPT) after writing the report.

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Main concepts & relations text and ER diagram|Oliver Saari|3 h| 
|Related work chapter|Minna Väänänen|4h| 
|Overview & API consumers|Janne Tuikka|3h| 
|||| 
|||| 