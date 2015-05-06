##User API

* **create a user** 

url: http://localhost:9000/document/mongo/user/create

action : Post

Request:

```
  {"query":"create",
    "record": {
      "username":"name",
      "password":"uyiuihkj",
      "firstname":"user",
      "lastname":"name",
      "email":"trd@gmail.com"
      }
}
```

Response:

```
{
"inserted":{
   "record":{      
     "username":"name",
     "password":"uyiuihkj",
     "firstname":"user",
     "lastname":"name",
     "email":"trd@gmail.com"
     }
   }
}
```



* **get a client** 

url: http://localhost:9000/document/mongo/user/findOne

action : Post

Request:

```
 {
    "query":"findOne",
     "params":{
        "_id":"554a8f57d3de51573fa4e967"
      }
}

```

Response:

```
{
"result":{
    "_id":"554a8f57d3de51573fa4e967",
    "username":"name",
    "password":"uyiuihkj",
    "firstname":"user",
    "lastname":"name",
    "__v":0,
   "email":"trd@gmail.com"
  }
}
```
