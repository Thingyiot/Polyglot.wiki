#Authentication API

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

