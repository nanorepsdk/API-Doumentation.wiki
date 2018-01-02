Return search results based on a text.
The text could originate from user query or suggestion selected from the auto complete.

**`URL`** : `{account}.nanorep.co/api/widget/v1/q.js`

**`Query Parameters`** : 
```
sid={sessionId}
text={some text}
```

**`Method`** : GET

**`Session required`** : YES

**`Sample URL`**: https://nanorep.nanorep.co/api/widget/v1/q.js?text=how%20do%20i%20get%20help&sid= {[sessionId](Create-Session)}

## Success Responses

**`Code`** : 200 OK

**`Content`** : The search response contains articles that have scored above the NLP algorithm threshold. 
```json
{
    "requestId": "",
    "kbLanguageCode": "en",
    "detectedLanguage": "",
    "totalKeywords": 5,
    "unknownWords": 0,
    "analysis": "how|do|i|get|help*",
    "answers": [
        {
            "id": "1009688472",
            "visibility": "503",
            "rechanneling": [
                {
                    "name": "Support tickets",
                    "channel": "1",
                    "description": "Open ticket",
                    "buttonText": "OPEN TICKET TO SUPPORT",
                    "actionEsc": "0",
                    "contactForms": "962005592",
                    "showInArticle": true,
                    "ThankYouMessage": ""
                }
            ],
            "keywordsetId": "1187",
            "likes": 3,
            "title": "How do I contact support?",
            "summary": "<p>Dear customer,</p><p>Please fill out the form below to submit your issue and one of our technical support representatives will contact you shortly!</p>",
            "actions": ""
        }
    ]
}
```