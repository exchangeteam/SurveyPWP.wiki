# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must design the RESTful API.The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand REST principles</li>
<li>Understand connectedness and/or hypermedia</li>
<li>Design a small API</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

<strong>The recommended step-by-step process &nbsp;is:</strong>
<ol>
<li><strong>Identify all the resources</strong>&nbsp;to be exposed by the Web API. To that end, students should make an abstraction of the concepts defined in section 1. Be aware that a one-to-one mapping between the resources and the concepts defined in section 1 is not usually the best option. Sometimes it is better to pack several concepts in the same resource.</li>
<li><strong>Establish the resource hierarchy and assign a URI to each resource.</strong></li>
<li>Establish relations and possible actions among resources.&nbsp;<strong>Create the state diagram of your API.</strong></li>
<li><strong>Expose</strong>&nbsp;each one of the resources&nbsp;<strong>to the uniform interface</strong>.</li>
<li><strong>Design the resource representation using adequate format. </strong><br />
<ol>
<li>Define the media type and its extension (if any)</li>
<li>Define the profiles (if you are using an hypermedia format). Try to reuse existing profiles as much as possible. For instance, utilize schemas defined in <a href="http://schema.org/docs/schemas.html">schemas.org</a>.
<li>Do not forget to include the format of the requests. If you are using hypermedia format and the media type does not define the format of the requests, they must be defined in the profile. Otherwise, the request formats must be defined in the documentation.</li>
<ul>
</ul>
</li></ol></li>
<li><strong>Define protocol attributes</strong>: headers, possible response codes ... must be clearly specified both for requests and responses.</li>
<li>Define the&nbsp;<strong>error conditions</strong>. When errors are triggered?
<ul>
<li>Define the format of each HTTP error response, including message body, status code and headers.&nbsp;</li>
<li>It is recommended to use a hypermedia type for the response. <a href="http://soabits.blogspot.no/2013/05/error-handling-considerations-and-best.html">This blog post</a> contains some good recommendations.</li></ul></li></ol>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API design

## Resources and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<ol>
<li>Fill the table below with a description of the API resources</li>
<li>Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image</li>
</ol>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.5 points after completing this section.

<ul>
	<li>Resource table with URLs and short descriptions is provided: <strong>0.5</strong></li>
	<li>State diagram with transitions exists (see below): <strong>0.5</strong></li>
	<li>State diagram follows relationships from DL1: <strong>0.5</strong></li>
	<li>State diagram is correct, states make sense, transitions are clear and all possible transitions documented: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *This table might serve you as a guide*

|  Resource name       | Resource url | Resource description |
|:-------------------: |:------------:|:--------------------:|
| Questionnaire collection |  /api/questionnaires/  | Get all of the questionnaires |
| Questionnaire item |  /api/questionnaires/{questionnaire_id}/ | Get one specific questionnaire |
| Questions in one questionnaire |  /api/questionnaires/{questionnaire_id}/questions/  | Get all of the questions in one specific questionnaire |
| Question item |  /api/questionnaires/{questionnaire_id}/questions/{question_id}/  | Get one specific question |
| Answers to one question|  /api/questionnaires/{questionnaire_id}/question/{question_id}/answers/  | Get all of the answers of one specific question|
| Answers of one user|  /api/answers/{username}/  | Get all of the answers of one specific users|
| Answers of one user to a specific questionnaire|  /api/questionnaires/{questionnaire_id}/answers/{username}/  | Get all of the answers of one user to one specific questionnaire|
| Answer item|  /api/questionnaires/{questionnaire_id}/question/{question_id}/answers/{answer_id}/  | Get one specific answer|



:pencil2: *Draw here your state machine diagram*

You can reach to state diagram by clicking [here](https://github.com/exchangeteam/SurveyPWP/blob/master/resources/deadline3/state_diagram.pdf).



## Uniform interface

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Fill the following table with a description of how your resources are exposed to the uniform interface (GET, PUT/PATCH, POST and DELETE methods). You must describe the action executed in each request.  For example, a GET request to the URL /messages/{message_id} "gets the body and the title of a specific message".

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1 point)</strong>
</summary>

<bloquote>
You can get a maximum of 1 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

___

:pencil2: *This table might serve you as a guide*

|         | **GET**|**PUT**|**PATCH**|**POST**|**DELETE**|
|:------: |:------:|:-----:|:-------:|:------:|:--------:|
|Questionnaire collection|Get a list of all questionnaires in the application|-|-|Create a new questionnaire |-| 
|Questionnaire item|Get a particular questionnaire instance in the application|Modify a particular questionnaire instance in the application|-|-|Remove a particular questionnaire instance from the application|  
|Questions in one questionnaire|Get a list of all questions in a questionnaire|-|-|Create a new question for a questionnaire|-| 
|Question item|Get a particular question instance in a questionnaire|Modify a particular question instance in a questionnaire|-|-|Remove a particular question instance from the questionnaire|  
|Answer to one question|Get a list of all answers given to a question|-|-|Create a new answer for a question|-|  
|Answer item|Get a particular answer instance given for a question|Modify a particular answer instance given for a question|-|-|Remove a particular answer instance from the question|   
|Answers of one user|Get all the saved answers given with a specific username|-|-|-|-| 
|Answers of one user to a specific questionnaire|Get all the saved answers given with a specific username for a specific questionnaire|-|-|-|-| 

## API design

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 2 and 3 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="https://developer.paypal.com/docs/api/">Paypal REST API</a> or <a href="http://docs.tvflix.apiary.io/">TVflix service REST API</a> (created by previous year students) as a model. 


For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 13.5 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong></li>
<li>Each request has the correct media type: <strong>0.5</strong></li>
<li>The media type is used according to its specification: <strong>1.5</strong></li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a></li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong></li>
<li>Examples are provided for each request: <strong>0.5</strong></li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong></li>
<li>Examples are provided for each response: <strong>1.0</strong></li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong></li>
<li>Examples includes error responses <strong>0.25</strong></li>
<li>Examples provided in error responses do not contain errors <strong>0.25</strong></li>
<li>Examples have correct headers: <strong>0.5</strong></li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong></li>
<li>Examples use correct status codes: <strong>1.0</strong></li>
<li>Design is coherent: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: <strong>Include here the link to the hypermedia API documentation </strong>

You can reach the hypermedia API documentation by clicking [here](https://app.apiary.io/surveypwp/editor)


## REST conformance

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in the four principles: <strong>Addressability, Uniform interface, Connectedness, Statlessness</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points in this section:
<ul>
	<li>The justification is clear and coherent, and shows an understanding of REST principles: <strong>2.0</strong></li>
	<li>The Api is addressable (no errors regarding addressability): <strong>1.0</strong></li>
	<li>The Api uses correctly the uniform interface: <strong>1.0</strong></li>
	<li>The Api does not hold state in the server: <strong>0.5</strong></li>
	<li>The different resources of the API are connected, that is there are not isolated resources: <strong>2.0</strong>
		<ul>
			<li>isolated resource is a resource that either is not linked to from anywhere, or doesn't contain links itself</li>
		</ul>
	</li>
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*   
   
Before concluding any justification, let's define these four properties of REST APIs and give meanings. [1]

 - **Addressability** : Each resource in the API can be exposed using its own unique identifier. This unique identifier is called an URI and can be copied, shared and distributed with other clients. If all the resources of an API have an identifier, then we can safely say that it is addressable.
 - **Uniform Interface** : Every API uses the same methods with the same meanings. Those methods are usually called GET, PUT, POST, DELETE and PATCH. In this way, clients wouldn't have to know how each API is expected to get and send information. Already defined methods create a uniform known interface.
 - **Statelessness** : Resource state is a representation that is exchanged between server and client. In this representation, the values of information items belonging to the resource along with the possible future states relations are kept. Statelessness means that, a server never operates based on the information of previous requests and does not store application states. It considers each client requests in isolation. In this manner, client handles the application workflow.
 - **Connectedness** :  Every resource in an API must contain link relations with other resources. There should not be an isolated state in which the client is not able to reach. Connectedness also includes information on how to access to other resources. 
 

Now, we can conclude justifications on our API following these rules.

 - Our API currently offers eight resources. Those are about collections, particular objects of an item and statistics. All of the resources of our API can be accessed using their own unique identifier. Thus, they are exposable and have all their own URIs. This makes our API have the _**addressability**_ property. Some examples are as following,
   * One can reach and see all the questionnaires through the URI, _**/api/questionnaires/**_
   * If one wants to see particular questionnaire, should follow the URI, _**api/questionnaires/{questionnaire_id}/**_
   * If one wants to see all questions of a questionnaire, can go to _**/api/questionnaires/{questionnaire_id}/questions/**_
 - In order to reach every resource, a client has to use HTTP requests. In our API, method GET is used for retrieving the resource's current state, method POST is used to create new state in collection, method PUT is used to edit a state and method DELETE is used to remove the state from collection. Our API communicates with the clients through predefined _**uniform interface**_. Some examples are as following,
   * One can use **POST** method for the questionnaire collection resources in order to create a new questionnaire.
   * One can use **DELETE** method for a question item in order to remove the question from application.
 - Our API does not store any state in its database. It deals with every requests in isolation. Neither previous actions nor possible actions do not affect the behavior of our API. Thus, our API has _**statelessness**_ property. As an example,
   * One can first delete a questionnaire and then create it as same again. Since the application does not store any state, it will be considered as new.
 - Lastly, every resource of our API is connected to other resources through link relations. This is also can be justified using our state diagram. No resources or states are kept isolated from others and one can reach to a state by using the link relations provided by our API. Thus our API also has _**connectedness**_ property. 
   * One can first see all questionnaires, then can select a specific questionnaire. Some examples of connectedness can be found as in following,
   * After selection a questionnaire, one can see all the questions and can select a specific question.
   * After all, one can create an answer for that question and can see other people's answers by typing usernames.
 
 
 
## References  
  - [1] Programmable Web Project, Lecture Notes, Spring 2019, [Slide 1](https://lovelace.oulu.fi/file-download/embedded/ohjelmoitava-web/programmable-web-project-spring-2019/pwp-lecture1-pdf/) 


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Discussion on the deadline | Everyone | 2 hour | 
| RESTful API design | Mengnanlan Peng | 1.5 hour |
| State Diagram | Mengnanlan Peng | 2 hour | 
| Uniform Interface | Berke Esmer & Zifan Xiao | 1.5 hour | 
| API Design documentation | Mengnanlan Peng & Zifan Xiao | 7 hours | 
| REST conformance | Berke Esmer | 2.5 hours |
| API Design documentation review | Everyone | 3.5 hours |
| After meeting review | Everyone | 4 hours |