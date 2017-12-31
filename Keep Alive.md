Extends the life of a session

**`URL`** : `{account}.nanorep.co/api/widget/v1/keepAlive.js`

**`Query Parameters`** : 
```
sid={sessionId}
```

**`Method`** : GET

**`Session required`** : YES

**`Sample URL`**: https://nanorep.nanorep.co/api/widget/v1/keepalive.js?Referer=app/com.nanorep.NanoDemoApp/iOS/14/app&sid=6190599395782444892

## Success Responses

**`Code`** : 200 OK

**`Content`** : In this example, the user can see the session id and store it for other apis :

```json
{}
```