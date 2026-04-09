# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


https://pwp.fly.dev/apidocs


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: 


<img width="1521" height="528" alt="PWP drawio" src="https://github.com/user-attachments/assets/b6356026-81bb-414b-9c68-d827a8945efe" />



---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: 

Components used: 

Fly.io is used to host the API in the cloud, and makes the application accessible through a public URL. It uses HTTP(S) requests and routes them to application container. The platform provides built-in monitoring metrics, such as HTTP status codes, response times, memory usage, and CPU load accessible via fly logs command and the web dashboard. Alternative platforms could be Render or Azure App Service.

Fly Proxy is Fly.io's built-in edge proxy layer. It forwards incoming traffic to Gunicorn on port 8080 inside the app container. No separate Nginx or Apache is required in this deployment because Fly Proxy already provides the public web/reverse-proxy layer for the service.

The development environment uses Flask to run the API locally. Dependencies are managed in pyproject.toml, and the application is tested with pytest.

Gunicorn (Green Unicorn), Python Web Server Gateway server that can be used to run Flask app.    
Wraps HTTP requests by workers and can handle multiple requests at the same time. 
Alternative would be using plain Flask server, where only one request would go through.  

Database, SQLite database handled with SQLAlchemy.  
Database is necessary for the project itself. Alterative would be different type of database. Db was validated in beginning of the project.  

Docker, container for for the application and dependencies. 
As alternative, in different solutions could be used Virtual Machines.

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

Oliver: Used AI (GPT-5.3-Codex) for debugging some Dockerfile problems that occurred while deploying the API to Fly.io

Minna: Used lots of AI trying to assemble deployment, but it's not with the project itself. 

Janne: No AI used

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API Documentation and deployment|Oliver Saari|~12 h| 
|Documentation*|Minna Väänänen| 8-12 h| 
|Architecture diagram, testing the API deployment **|Janne Tuikka|~4 h| 
|||| 

*note: Minna: My skillset did not reach close where should and I did not get the API running correctly, so Oliver S. made most of the work in short time period.

**note: The distribution of work in this part did not went as planned so Janne was left with little work.

