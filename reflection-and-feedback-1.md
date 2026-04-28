# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



Oliver Saari

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

The API contains mostly simple CRUD operations for all resources. Adding some more efficient functionality would come handy, especially if the system grows. For example, each new timeslot needs to be posted independently, while there could be an endpoint that would allow creating multiple new timeslots for specific time period. Similarly, there could be a GET endpoint to fetch all timeslots from specific time period, instead of fetching either a specific timeslot or every timeslot in the database.

Since the client is only for the customers, one thing that could be improved in it would be to add some sort of admin portal, which would allow staff members to manage resources, timeslots, reservations, etc. The functionality already exists in the API and that would help admins in their work if the API would be in actual use.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


I would choose a different technology stack instead of Python based API. After spending last summer working with FastAPI backends and having used Python in multiple school projects and exercises, it has become very familiar. If I started this course again, I would like to work with something that I don't have much experience with, for example C# with .NET or Java with Spring Boot. Even though Flask was new to me, trying to create an API with another technology and programming language would help me broaden my skills even more.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

I think the main difficulties were trying to split the work evenly across group members. In some tasks, there just weren't any good way to split the work equally, and in some cases the work distribution didn't go as planned. For example in deliverable 4, we initially agreed that I would make the API docs, Minna would deploy the API, and Janne would handle the reports. However, after I had already finished my part, it turned out that deploying is much easier for the repository owner (me). So I ended up doing the deployment as well, leaving Minna with less work. In practice, Minna and Janne focused on reporting and further testing the deployed API, while I handled the documentation and deployment. For that, we split the work of the deliverable 5 in a way that I would take lesser role.

In terms of the actual work, I don't think there were many hard technical challenges. Implementing or documenting the API was pretty straight forward, when following what we had done in the exercises. There were some points in the planning part which required some considering. For example, designing the database required some thinking on how the entities should be related to each other, like what happens if we delete the timeslot, that is related to a reservation.

The only real technical challenge that I encountered in my parts of the work, was getting SQLite to work persistently in Fly.io, but that was more about understanding the platform than writing code. There was an issue that the Docker container would reset on every deploy, so the database kept getting wiped. Fixing that required creating a Fly Volume (a persistent storage) and mounting the database to it.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

I think the exercises were a great way to get introduced to the topic of the next deliverable. After completing the exercises, it was easy to apply it to your own project.

If I had to change something, I would maybe combine deliverable 1 and 2 into one deliverable. I think that both deliverables were relatively light and combining them would leave more time for the actual implementation.

---

# Use of AI

**AI is forbidden in this section**

