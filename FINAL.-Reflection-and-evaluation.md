# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section. In addition you can get up to 3.0 points due to correct Project management. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

For our API and client, we could add new features that are useful. These features are listed below,

**1. Login & Registration:** In our current application, a user can answer questionnaire by only typing his/her username. This is a simple way of recognizing the user but it is not very efficient. We could create a user database and store username, password and possible several other information of the user. This also requires creating a registration phase by getting input of username, password and email. In addition, in order to enhance security of account, an email confirmation cycle can also be implemented using existing frameworks such as Firebase Authentication or Amazon Authentication Service.

**2. Session:** Also, we can use sessions in the client that can hold the user logged in to the system. This way, user's information would be stored in his browser cookies during his browsing through API calls. No re-login would be required to do further actions until the user signs out.

**3. Multiple Question Types:** In our current application, we can only create questions of type string. This is an okay approach but in some cases, it might not be enough. For example, a user might want to create a question with an image to make it more descriptive. Adding questions with multimedia is a feature that has to exist in the application. This can be implemented a multimedia database with the id of the content and the link where it is stored. Also, we need to add this object to the answer table. In addition, this feature requires implementing new functions in the API to process the incoming multimedia.

**4. Multimedia Answer Types:** Currently, a user can only respond a question by typing a string content. This is also okay but in some cases, it might be useful to get input as images, videos or even audio files. This is why we can add multimedia answer content feature into our application. A user should be able to answer a question by posting an image, video or audio file. This would require a lot of work in both API and client sides.

**5. Multiple Answer Types:** Also, we can improve our API by supporting multiple choice (TRUE / FALSE) and checkbox answers. For example, if someone is planning a trip and asking his/her friends available dates, one option might not be enough. The friends should be able to select multiple date options. Also, they can check what staff they are going to bring using the check boxes.

**6. User Interface of Client:** The user interface of the client is currently very simple. This is because, we just wanted to show that our API and client are working together successfully. But in the real world, this user interface does not look very appealing. We can design a more good looking client that can attract users to use the application. This is also valid for our Android application.


## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*
1.	It’s easy to make a complex plan about the project which includes lots of parameters and attributes, but it’s hard to achieve all the goals in the beginning. Some simple actions need many complicated steps to finish, so we should start with some simple structures.
2.	We learnt the completed structure of one software production, from the backend to the client. The first thing we learnt is the essence of ‘url’ and how to form some connections and reactions between backend and client by using ‘flask’.
3.	In terms of backend, we learnt how to build and process database by using Python and how to use unit test to check the correctness of the model of database.
4.	In terms of API design, we learnt how to determine the resources and actions according to our database and make the clear and meaningful documentation of API.
5.	We learnt about how to implement our Restful API with flask in Python and how to return relevant and correct warns if there is something wrong.
6.	The implementation of backend and client improve our familiarity of Python.
7.	In terms of client, we learnt about how to build clients by using React and Android. In the implementation of web client, we learnt about some new knowledge like CORS, which was used to solve the problems in response. In addition, we learnt about how to deploy our client.
8.	During the whole project, we learnt how to work as a team and how to solve all the obstacles we’ve met.




## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

We think our project has a clear and meaningful structure and the implementation of API and clients is correct and good. The easiest part was the design of the database, with the clear understanding of our resources, the database was formed and tested quickly. 

The design of the whole project and the API was difficult. In the beginning we planned to have a complicated project which cost us long time to figure out the correct structure of our project and the connections between the resources. 

The implementation of API was a hard work, but thanks to the guidance from exercises and examples, we finished this part without too many problems. The implementation of clients cost a lot of time, which was difficult too, but we really learnt a lot from this part and we enjoyed this process.




## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your text*

We think Programmable Web Project is overall a good course. It teaches every side of an application, in which it enhances us to become a Full-Stack Software developer.

Throughout the course, we liked the teaching material shared with us. They were a lot useful during our implementation. From the 1st until the last phase, they gave us all the clues we needed. Also, the example questions given as exercises are useful. We learnt a lot by solving them.

We think that the only problem was the meeting after the deadlines. After each deadline, there was almost 15 days of seperatation between the deadline and the meeting. This has caused some problems in the next phases because we had to fix some missing parts while doing the new phase. It could be better if we can get feedback in the first week after the deadline. In this way, we can start the next phase with a corrected version of our implementation. We wouldn't have to correct it on the way.

# Project management
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Project management</strong>
</summary>

<bloquote>
This section should not contain anything. Just be sure that meeting notes and resource allocation are up to date
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Resource allocation was filled for all deadlines: <strong>0.5</strong></li>
	<li>Good meeting notes were taken during each meeting <strong>1.5</strong></li>
	<li>Good time management during the whole course <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *You do not need to write anything here. Just be sure that your meeting notes and resource allocation are up to date*

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Future Work | everyone | 0.5 hour | 
| Lessons learnt | everyone | 0.5 hour | 
| Comments about the project | everyone | 0.5 hour | 
| Comments about the course | everyone | 0.5 hour| 
|||| 