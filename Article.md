Fetch article content by article id.
The body of the article is in html.
Additional information such as attachments and channeling maybe returned as well.

**`URL`** : `{account}.nanorep.co/api/faq/v1/answer.js`

**`Query Parameters`** : 
```
id={answerId}
referer=app/{app name}
account={account name}
```

**`Method`** : GET

**`Session required`** : NO

**`Sample URL`**: https://nanorep.nanorep.co/api/faq/v1/answer.js?id={articleId}&referer=app/com.nanorep.CustomViewComponents/iOS/1/iOS&account=nanorep&kb=English

## Success Responses

**`Code`** : 200 OK

**`Content`** : contains the article paramters for presentation in json.

```json
{
  "title": "Where can I use 4G calling?",
  "body": "<p>Vodafone 4G calling is currently available in London, Glasgow, Edinburgh, Leeds, Reading, Slough, Maidenhead, Aberdeen, Newbury and the M4 corridor. We&rsquo;re adding new locations over time to ensure the best experience for our customers.</p>",
  "attachments": "",
  "likesCount": 4,
  "titleAndBodyHash": -1450487034,
  "rechanneling": [
    {
      "name": "Chat to us online",
      "channel": "3",
      "description": "Chat to us Online",
      "buttonText": "Chat to us online",
      "actionEsc": "0",
      "chatProvider": "LiveEngage",
      "accountNum": "46409899",
      "engagementId": "380293732",
      "engagementDivId": "LivePersonChat"
    }
  ]
}
```