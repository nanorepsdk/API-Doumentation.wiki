Auto complete for text

**`URL`** : `{account}.nanorep.co/api/kb/v1/autoComplete`

**`Query Parameters`** : 
```
sid={sessionId}
text={some text for auto complete}
stemming=true
```

**`Method`** : GET

**`Session required`** : YES

**`Sample URL`**: https://nanorep.nanorep.co/api/kb/v1/autoComplete?text=H&stemming=true&sid= {[sessionId](Create-Session)}

## Success Responses

**`Code`** : 200 OK

**`Content`** : In this example, the user can extend the life of the session id.

```json
{
    "c": 3,
    "rid": "",
    "lc": "en",
    "q": "h",
    "a": [
        "how|to|add*|a|hyperlink*|the|no*|search*|result*|message*",
        "when|i|deselect*|active*|from|a|user*|profile*|what|exactly,exact*|happens,happen*",
        "do|you|have|agents,agent*|kpi*|stats,stat*"
    ]
}
```