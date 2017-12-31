
Starts a new conversation for keep this session alive you must use keepAlive process [KeepAlive](Keep-Alive) 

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

**`Content`** : In this example, the user can see the session id and store it for other apis :

```json
{
    "sessionId": "1944416179059091735",
    "timeout": 180,
    "server": "nanorep.nanorep.co"
}
```
