# Report documentation
#final_project

*Documentation*
Student controller
1. Register 
	/student/register
Request : 
```
{
    "email": "bok@1.com",
    "password": "123"
}
```
Response:
```
{
    "status": 0,
    "msg": "Success",
}
```

2. Login
	/student/login
Request:
String: email
String: password
Response
```
{
    "status": 0,
    "msg": "Success",
    "data": {
        "studentId": 2,
        "email": "1@1.com",
        "fullName": "candy",
        "phone": "123",
        "enrollDate": null
    }
}
```

3. Update information
	/student/updateinfomation
Request
```
{
    "fullName": "hi",
    "phone": 123
}
```

Response 
```
{
    "status": 0,
    "msg": "updated",
    "data": {
        "studentId": 2,
        "email": "1@1.com",
        "fullName": "hi",
        "phone": "123",
        "enrollDate": null
    }
}
```
	
4. Get course 
	/student/mycourse
Request
Student session id 
Response 
```
{
    "status": 0,
    "msg": "here is list",
    "data": "beginer"
}
```

5. Get feedback 
	/student/mynewfeedback
Request
Student session id
Response
```
{
    "status": 0,
    "msg": "get feedback",
    "data": "good"
}
```

6. Get feedback list
	/student/myfeedbacklist
Request 
Student session id
Response 
```
{
    "status": 0,
    "msg": "list of feedback",
    "data": [
        "good",
        "ok",
        "good"
    ]
}
```

7. Get teacher info 
	 /student/myteacher
Request
Student session id
Response 
```
{
    "status": 0,
    "msg": "list of feedback",
    "data": "Ane_teacher"
}
```

Teacher controller
1. Login 
	/teacher/login
Request:
String: email
Int: password
Response
```
{
    "status": 0,
    "msg": "Success log in as teacher",
    "data": {
        "teacherId": 1,
        "email": "1@1.com",
        "fullName": "Ane_teacher",
        "phone": null
    }
}
```

2. Get student information
	/teacher/getstudentinfo
Request 
Teacher id session
Response
```
{
    "status": 0,
    "msg": "success",
    "data": [
        {
            "fullName": "hi",
            "feedBack": "nice"
        },
        {
            "fullName": "hi",
            "feedBack": "nice twice"
        },
        {
            "fullName": "hi",
            "feedBack": "good enough"
        }
}
```

4. Search feedback 
 	/teacher/feedback/{id}
Request
Teacher session id
Int: student id
Response:
```
{
    "status": 0,
    "msg": "success",
    "data": [
        {
            "courseId": "1",
            "fullName": "hi",
            "studentId": "2",
            "feedback": "nice"
        },
        {
            "courseId": "1",
            "fullName": "hi",
            "studentId": "2",
            "feedback": "nice twice"
        }
}
```


5. Latest feedback
	/teacher/newfeedback
Request
Teacher session id
Response
```
{
    "status": 0,
    "msg": "student nanme get",
    "data": "react good"
}
```

6. Get student list
	/teacher/getstudentlist
Request 
Teacher session id
Response
```
{
    "status": 0,
    "msg": "Student list",
    "data": [
        {
            "fullName": "hi",
            "studentId": "2"
        },
        {
            "fullName": "jmmy",
            "studentId": "3"
        },
        {
            "fullName": "ancy",
            "studentId": "5"
        },
        {
            "fullName": "cready",
            "studentId": "6"
        }
    ]
}
```

7. Make feedback
	/teacher/makefeedback
Request
X-www-form-unlencoded
Int: student id
String: feedback
Response 
```
{
    "status": 0,
    "msg": "success add feedback",
    "data": null
}
```
