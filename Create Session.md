
Starts a new conversation. 
To keep this session alive use [KeepAlive](Keep-Alive)  process.
This api returns a session id which must be included in follow up api calls for a specific session. 

**`URL`** : `{account}.nanorep.co/api/widget/v1/hello.js`

**`Query Parameters`** : 
```
nostats=false
url=mobile
kb={knowledgeBase}
context={contextName:contextValue,contextName:contextValue..}
```

**`Method`** : GET

**`Session required`** : None

**`Sample URL`**: https://nanorep.nanorep.co/api/widget/v1/hello.js?kb=English&nostats=false&url=mobile

## Success Responses

**`Code`** : 200 OK

**`Content`** : In this example, the user recieves the session id and should store it for consequtive api calls. **The keep alive frequency should be set according to the value of timeout key.** 

```json
{
    "sessionId": "1944416179059091735",
    "timeout": 180,
    "server": "nanorep.nanorep.co"
}
```
