Extends the life of a session. Should be triggered based on the frequency time out returned in the create session api response.

**`URL`** : `{account}.nanorep.co/api/widget/v1/keepAlive.js`

**`Query Parameters`** : 
```
sid={sessionId}
```

**`Method`** : GET

**`Session required`** : YES

**`Sample URL`**: https://nanorep.nanorep.co/api/widget/v1/keepalive.js?Referer=app/com.nanorep.NanoDemoApp/iOS/14/app&sid= {[sessionId](Create-Session)}

## Success Responses

**`Code`** : 200 OK

**`Content`** : In this example, the user can extend the life of the session id.

```json
{}
```

