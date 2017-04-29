# 1. Description

In many classes, the lectures are plain in the way that the form of the instruction is simply having the teacher render the course material. However, there has been plenty of researches conducted on instruction methodology and interactive classroom was upheld for better teaching quality. Therefore, our team come up with the idea to make a virtual classroom platform. In comparison to iClicker, a tool, the virtual classroom is a far more comprehensive platform. And in contrast to Piazza®  and Blackboard®, this virtual classroom emphasizes on complementing real-life lecture and providing activities along with an on-going lecture. 

Therefore, we aim at creating instant classroom session and providing chatting and quiz features. We set up two user types, instructor and students. Instructors can create classroom session (successful creation returns a valid room code). Students will join in the classroom via room code. Once join in the classroom, students can send message to ask question, discuss and communicate with classmates. They also have options to chat anonymously. We believe this option ensures participation with less pressure. Another significant part of the website is the quiz section. Instructors can create quiz that are visible by students in the classroom. After polling students’ answers, the system generates statistics of multiple-choice questions to the instructor. The quiz creation, however, is not limited to multiple-choice format, it can be text form, too.


# 2. Process

We utilized the methodology of Extreme Programming (short as XP). Extreme Programming is a software process methodology that is used to enhance software quality and responsiveness to a changing customer. It aims at modularizing units and urging frequent iterations to integrate units. XP is extremely useful because it splits up the development into short cycles, and builds bottom up. It starts with the most critical functionality, building up to additional and peripheral features. This avoids programming of features until they are actually needed. This improves productivity and often guarantees that so far the project works. It also enables the client to check the progress frequently. If any change is proposed, the team can quickly adjust the code base, without wasting too much of the progress. In practice, XP is realized as pair programming, in doing extensive code reviews, and unit test. 

The properties and advantages of XP fit with the condition of our team. We have time and ability constraints. Employing XP helps us in making feasible progress and meet project requirements. We set up bi-week iterations and plan for each iteration. We meet every week to ensure the goal  for the iteration will be met by the end. At each iteration meeting, we evaluate our progress. If we face any issue, or decide to change our plan, we update plan for future iterations. In practice, we cut some of the irrelevant features and focused on messaging and quiz features in the classroom platform. This rendered clearer theme. And we enriched the two parts with more manipulations. As a result, we used Extreme Programming to produce a workable web application. Under its help, we built the software bottom up and refined the proposal to a plan with clear user stories and concrete theme. 


# 3. Requirement/Specification

Specifically, we expect our platform to enable account creation and login. User type determines permissions. Only instructors can create classroom. And the instructor(s) will become the admin of the classroom, in the way that they can post quizzes and end the class session.

When creating an account, a user goes to the Relink homepage. He/She can click on the create account button. This will then redirect him to another page in which he/she will enter information like email address, password and name. He/She will also specify the status of this account, i.e., an instructor or a student. After successful account creation, the user can login as an instructor or a student.

If an user login as instructor, he/she can create a virtual classroom session. The backend will generate a unique Id of the classroom. This will be used to identify the classroom. Our database saves data of each room session by its Id. And the Id allows students to join in the classroom. Instructors and students can enter the Id in blank for “join classroom” to be added in the room and forwarded to the classroom page.

Once in the classroom session, instructors and students can send public message. This message can be question, reply, comment or announcement. The real-time chatting service will broadcast this message to all the participants in the virtual classroom, including the instructors. Other students who know the answer can choose to answer the question, or to discuss the question. So they can do online chatting classroom-wide. For the same contents, students can choose to send message anonymously. We make this feature to protect privacy and reduce participation pressure for students to post what they actually care about or have confusion on. The “anonymous” option is a button that can be clicked by the side of the “submit” button. Once the option is selected, message sender will appear as “Student Anonymous”.

So far, we have introduced a partial structure of the website platform. Essentially, the classroom is a chatting board if the instructor haven’t posted quiz (finished feature) or anything else (to be expected). In the virtual classroom, instructor can post quiz at anytime. Once the instructor decides to make a quiz. He/She clicks the “create quiz” button and get to a web page form. The form acts as a template where instructor can fill in with questions and choices (if a multiple-choice or true-false 	question). Instructor can add more choices to a question and add questions of a quiz to be posted. Once the instructor finish entering information, he/she can click “submit” to post the quiz visible to students in the classroom. 

The backend will collect students’ response and generate statistics. The quiz feature is relatively independent from the classroom session. Instructors can create quizzes before the classroom session on live and save it. Students can save quizzes for later review, so the quizzes stay valid even after the classroom session ends. 


# 4. Architecture/Design

We divide this project in 3 major parts: frontend, backend and chat-service. The python to implement backend, that also incorporates Node.js and Socket.io. The chat-service heavily uses socket.io to receive messages from individual users and broadcast to the classroom. The front end uses React to design the webpage. 

The structure of the classes are plotted as below. We have the classes of the users, instructor and student. We also define the class of the message and quiz, that inherits the class of questions.   

# Code Documentation
```
Backend:
Accounts/apps.py

Class AccountConfig(AppConfig):
	Attributes:
		name 
Accounts/models.py
Classes:
Class VirtualClassroom(models.Model)
	Attributes:
		Date (models.DateTimeField)
		Name (models.CharField)
		instructorId (models.IntergetField)
	Methods:
		__str__(self)
			Returns Name + instructorId
Accounts/views.py
Methods:
	index(request)
		Returns HttpResponse
	register_view(request)
		Returns HttpResponse
	login_view(request)
		Returns HttpResponse
	logout_view(request)
		Returns HttpResponse
	delete_user(request)
		Returns HttpResponse
	insert_room_to_mongo(room, instructor_id)
		Returns None
	create_classroom(request)
		Returns HttpResponse or HttpResponseServerError
	join_room_view(request, room_id)
		Returns HttpResponse or HttpResponseServerError
	send_message(request)
		Returns HttpResponse or HttpResponseServerError
	ensure_dir(file_path)
		Returns None
	create_quiz(request)
		Returns HttpResponse or HttpResponseServerError
	send_quiz(request)
		Returns HttpResponse or HttpResponseServerError
	posts_quiz(request)
		Returns HttpResponse
	list_all_quiz(request)
		Returns HttpResponse
	post_topic(request)
		Returns HttpResponseServerError

Polls/apps.py
	Classes:
		PollsConfig(AppConfig):
		Attributes:
			Name
Polls/view.py
	Methods:
		index(request):
			Returns HttpRepsonse


Chat_Service
database/room_apis.js
	Methods:
		existUserInRoom(data,cb)
			Returns None
		joinRoom(data,cb)
			Returns None
		leaveRoom(data,cb)
			Returns None
database/room_data.js
	Methods:
		add_room(room_name, socketid)
			Returns None
		join_room(room_name, socketid)
			Returns None
		check_room(room_name)
			Returns None

utility/data_generator.js
	Methods:
		callback(err,res)
			Returns None
utility/utils.js
	Methods:
		resMsg(status,data)
			Returns status, data
App.js
	Methods:
		allowCrossDomain(req, res, next)
			Returns None
		dbJoinRoom(duser, drid, cb)
			Returns None		dbCheckRoom(data, cb)
			Return None
		onError(error)
			Return None
		onListening()
			Return None
```
















