Fetches the FAQs for a specific label and the title as defined under the FAQ tab on the floating widget personalization of the knowledge base.

**`URL`** : `{account}.nanorep.co/api/kb/v1/faq`

**`Query Parameters`** : 
```
account={account}
kb={knowledgeBase}
allContextsMandatory={true/false}
items={int value}
labelId={labelID in hex}
```

**`Method`** : GET

**`Session required`** : NO

**`Sample URL`**: https://nanorep.nanorep.co/api/kb/v1/faq?account=nanorep&labelId=368BBF8A&kb=English&allContextsMandatory=false&items=1000

## Success Responses

**`Code`** : 200 OK

**`Content`** : The response contains a faq group object in json format.

```json
{
  "instanceId": 0,
  "cacheVar": 636503987944967000,
  "lang": "en",
  "supportCenterDomain": "support.vodafone.co.uk",
  "mainSiteURL": "http://support.vodafone.co.uk",
  "data": [
    {
      "id": 0,
      "data": [
        {
          "label": "Why is my phone not going back to 4G when I return to a 4G coverage area?",
          "data": 0,
          "objectId": "1020759282",
          "count": 0,
          "percent": 0,
          "likes": 7,
          "titleAndBodyHash": 1319481226,
          "visibility": 767
        },
        {
          "label": "Where can I use 4G calling?",
          "data": 0,
          "objectId": "1020759242",
          "count": 0,
          "percent": 0,
          "likes": 4,
          "titleAndBodyHash": -1450487034,
          "visibility": 767
        },
        {
          "label": "How do I activate 4G calling?",
          "data": 0,
          "objectId": "1020759202",
          "count": 0,
          "percent": 0,
          "likes": 9,
          "titleAndBodyHash": -612091467,
          "visibility": 767
        },
        {
          "label": "Who can get 4G calling?",
          "data": 0,
          "objectId": "1020759162",
          "count": 0,
          "percent": 0,
          "likes": 3,
          "titleAndBodyHash": 1261258832,
          "visibility": 767
        },
        {
          "label": "What is 4G calling?",
          "data": 0,
          "objectId": "1020759092",
          "count": 0,
          "percent": 0,
          "likes": 2,
          "titleAndBodyHash": -1399563074,
          "visibility": 767
        },
        {
          "label": "What is 4G calling?",
          "data": 0,
          "objectId": "1020758862",
          "count": 0,
          "percent": 0,
          "likes": 5,
          "titleAndBodyHash": -1399563074,
          "visibility": 767
        },
        {
          "label": "Can I use 4G abroad?",
          "data": 0,
          "objectId": "38909463",
          "count": 0,
          "percent": 0,
          "likes": 182,
          "titleAndBodyHash": -847981256,
          "visibility": 767
        },
        {
          "label": "What will a Red or Red Value bundle cost me?",
          "data": 0,
          "objectId": "38909473",
          "count": 0,
          "percent": 0,
          "likes": 42,
          "titleAndBodyHash": -1181796596,
          "visibility": 767
        },
        {
          "label": "Why can’t I make calls or texts?",
          "data": 0,
          "objectId": "38910571",
          "count": 0,
          "percent": 0,
          "likes": 258,
          "titleAndBodyHash": -353691105,
          "visibility": 767
        },
        {
          "label": "My phone has no signal. What should I do?",
          "data": 0,
          "objectId": "38910670",
          "count": 0,
          "percent": 0,
          "likes": 773,
          "titleAndBodyHash": -1791046675,
          "visibility": 767
        }
      ]
    }
  ],
  "integrate_ga": true
}
```