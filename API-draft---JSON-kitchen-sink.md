This is example of valid JSON array used for input data for fittable widget.

```json
{
    "_id": 003211,
    "week": 2,
    "year": 2015,
    "prevExists": false,
    "nextExists": true,
    "events": [
        {
            "_id": 011245,
            "name": "BI-ZMA",
            "note": "Základy matematické analýzy",
            "startsAt": "2014-04-23T07:30:00Z",
            "endsAt": "2014-04-23T09:00:00Z"
        },
        {
            "_id": 011246,
            "name": "BI-PAI",
            "note": "Právo a informatika",
            "startsAt": "2014-04-23T11:00:00Z",
            "endsAt": "2014-04-23T12:30:00Z",
            "type": "lecture",
            "room": "T9:105",
            "roomId": "t9_105",
            "teacher": "Ing. Jan Novák",
            "teacherId": "novakj12",
            "students": 302,
            "flag": "exclamation-circle",
            "hasNotification": false
        },
        {
            "_id": 011246,
            "name": "BI-ZUM",
            "note": "Základy umělé inteligence",
            "startsAt": "2014-04-24T11:00:00Z",
            "endsAt": "2014-04-23T12:30:00Z",
            "type": "laboratory",
            "room": "T9:303",
            "roomId": "t9_303",
            "teacher": "Ing. Jan Novák",
            "teacherId": "novakj12",
            "students": 302,
            "flag": null,
            "hasNotification": false,
            "details": [
                {
                    "type": "map",
                    "location": "-15.132456,33.5487865",
                    "size": "small",
                    "collapsed": true
                },
                {
                    "type": "textblock",
                    "content": "Lorem ipsum dolor sit amet"
                },
                {
                    "type": "htmlblock",
                    "content": "<strong>Lorem ipsum</strong>"
                }
            ]
        }
    ]
}
```