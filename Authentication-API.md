#Authentication API

### Steps
*  Get a new session token
*  Register client 
*  Make Requests with token and clientId 

# API Documentation 

## Get Session Tokens

Url: http://localhost:9000/api/auth/token?username=name&password=uyiuihkj

Action : Get

Response : 

```
{
token: "FwpiNIEfGuwMe9iQV4wVfDMyJJdkiMltvqh7R6wJgzGhftHpbrt703aP9l5kQBCLIia2DEzFiKvt5k03SJbeofjTMRmtmP6Q8PlmVA4UqkprDrsVBAaXNuijQerczxlx6vov8dPKS8uavi3a148OUnYMqQ0OOB0UuxomUpf3kWbnGnDIlQsBPxNpKYslJpWPtrsQDtO9m6Jb3VGaWZetUuqhzyBlWyG8PD3KOFYoyQyCDEq7dbo2PkcLvBQzGWSP"
}
```

## Client Tracking 
* **Register a client** 

url: http://localhost:9000/document/mongo/client/create

action : Post

Request:

```

  { 
    "query":"create",
    "record":{
           "clientId" : "kjasdhfkjdshfkjhdsk4732948234",
           "clientSecret" : "the secret324",
           "redirectUri" : "hgfkjdhgkjh21323234",
           "secret" : "kgkjewgrkjewgr54342334234",
           "userId" : "jhfkjsdhfjk213123"
        }
}

```

Response:

```
{
  inserted: {
    record: {
      clientId: "kjasdhfkjdshfkjhdsk4732948234"
      clientSecret: "the secret324"
      redirectUri: "hgfkjdhgkjh21323234"
      secret: "kgkjewgrkjewgr54342334234"
      userId: "jhfkjsdhfjk213123"
     }
    }
}
```



* **get a client** 

url: http://localhost:9000/document/mongo/client/findOne

action : Post

Request:

```
 {
    "query":"findOne",
     "params":{
        "_id":"554a7b942eb755f72d1a7bb4"
      }
}

```

Response:

```
{"result":
    {
     "_id":"554a7b942eb755f72d1a7bb4",
     "clientId":"kjasdhfkjdshfkjhdsk4732948234",
     "clientSecret":"thesecret324",
     "redirectUri":"hgfkjdhgkjh21323234",
     "secret":"kgkjewgrkjewgr54342334234",
     "userId":"jhfkjsdhfjk213123","__v":0
   }
}
```

