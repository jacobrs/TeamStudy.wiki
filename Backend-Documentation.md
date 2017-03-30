## Table of Contents
- [User API](https://github.com/jacobrs/SOEN341/wiki/Backend-Documentation#user-api)   
- [StudyGroup API](https://github.com/jacobrs/SOEN341/wiki/Backend-Documentation#studygroup-api)  
- [Chat API](https://github.com/jacobrs/SOEN341/wiki/Backend-Documentation#chat-api)   
- [Database](https://github.com/jacobrs/SOEN341/wiki/Backend-Documentation#database) 
- [Testing](https://github.com/jacobrs/SOEN341/wiki/Backend-Documentation#testing)   

### User API

**/api/users**  
(GET) returns all users

**/api/users/:cuid**  
(GET) returns a specific user  
example: 
`/api/users/cj0efky0x00008hgaz5sqw82p` returns  
```
{
  "user": {
    "_id": "58cc6b477889846b81af73d0",
    "cuid": "cj0efky0x00008hgaz5sqw82p",
    "firstName": "abe",
    "lastName": "aa",
    "studentId": 12345678,
    "email": "abe@abe.abe",
    "__v": 1,
    "studyGroups": [
      "cj0fb797c0000t4gamzrfc77k"
    ],
    "lastLogin": null,
    "dateAdded": "2017-03-17T23:03:35.728Z"
  }
}
```

**/api/users**   
(POST) create an user   
example: 
submitting  
`{ "user" : {"firstName":"Harry", "lastName":"Potter","email":"harry@gmail.com", "password":"hermayoni", "studentId":"15675334"}}`  
returns
```
{
  "user": {
    "__v": 0,
    "cuid": "cj0fddc1u00002agawx5yvm2w",
    "firstName": "Harry",
    "lastName": "Potter",
    "email": "harry@gmail.com",
    "password": "9171ad1004e86fbda3975a14ad827231f869c3588c30e681adeedc7b71472731fd4",
    "studentId": 15675334,
    "_id": "58cd48f785bf9b19a286fd04",
    "studyGroups": [],
    "lastLogin": null,
    "dateAdded": "2017-03-18T14:49:27.607Z"
  }
}
```  

**/api/

### StudyGroup API

### Chat API

### Database

_User Model_
```
const userSchema = new Schema({
  cuid: { type: 'String', required: true },
  firstName: { type: 'String', required: true },
  lastName: { type: 'String', required: true },
  studentId: { type: 'Number', required: true },
  password: { type: 'String', required: true },
  email: { type: 'String', required: true },
  dateAdded: { type: 'Date', default: Date.now, required: true },
  lastLogin: { type: 'Date', default: null, required: false },
  studyGroups: ['studyGroup']
});
```

_Study Group Model_
```
const studyGroupSchema = new Schema({
  guid: { type: 'String', required: true },
  groupName: { type: 'String', required: true },
  course: { type: 'String', required: true },
  teacher: { type: 'String', required: true },
  description: { type: 'String', required: true },
  dateAdded: { type: 'Date', default: Date.now, required: true },
  chatMessages: ['message']
});
```

_Message Model_
```
const messageSchema = new Schema({
  cuid: { type: 'String', required: true },
  dateSent: { type: 'Date', default: Date.now, required: true },
  messageContent: { type: 'String', required: true },
  author: { type: 'String', required: true },
  studyGroup: { type: 'String', required: true },
});
```

### Testing