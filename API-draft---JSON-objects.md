The "kitchen sink" of JSON data can be found **[here](https://github.com/cvut/fittable/wiki/API-draft---JSON-kitchen-sink)**.  
Individual parts of data are explained below.

Json data are divided to tree primary objects. These objects can be used as children of previous object. The objects are: **week, event, detail**. 

## Week object

```json
{
    "_id": 003211,
    "week": 2,
    "year": 2015,
    "prevExists": false,
    "nextExists": true,
    "events": [ ... ]
}
```

            |                      |                     |
----------: | -------------------- | ------------------- |
*number*    | **week**             | week number of year (e.g. 42) |
*number*    | **year**             | year |
*boolean*   | **prevExists**         | set true, if there are any data for previous weeks (prevents switching to previous week) *(optional)* |
*boolean*   | **nextExists**           | set true, if there are any data for next weeks (prevents switching to next week) *(optional)* |
*array*     | **events**           | array of event objects in this week |

## Event object

```json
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
    "details": [ ... ]
}
```

            |                      |                     |
----------: | -------------------- | ------------------- |
*string*    | **name**             | short name of event |
*string*    | **note**             | long name of event *(optional)* |
*date*      | **startsAt**         | start date of event |
*date*      | **endsAt**           | end date of event |
*string*    | **type**             | type of event (valid types are lecture, laboratory and other) *(optional)* |
*string*    | **room**             | event location (e.g. T9:105) *(optional)* |
*string*    | **roomId**           | ID of room, used for creating link to room view *(optional)* |
*string*    | **teacher**          | event teacher's full name *(optional)* |
*string*    | **teacherId**        | teacher's ID (username) *(optional)* |
*number*    | **students**         | count of students registered on this event *(optional)* |
*string*    | **flag**             | user event flag, customized icon shown in event box *(optional)* |
*boolean*   | **hasNotification**  | set true, if event has any new important information in details *(optional)* |
*array*     |  **details**         | array of detail objects *(optional)* |

## Detail object

Details are more specific and diverse object. Their structures are closely connected to specified type. Each object acts as block, and each of this blocks are rendered into details area of calendar event.

Common parameters for all types

            |                      |                     |
----------: | -------------------- | ------------------- |
*string*    | **name**             | short name of event |

### Button type

```json
{
    "type": "button",
    "label": "Zobrazit stránky fauklty",
    "url": "http://fit.cvut.cz",
    "secondaryStyle": false
}
```

Shows expanded button. Button inserted through JSON data can have only URL target. If you want to specify callback action, you have to insert this button through relevant functions. For more information see <http://todo.todo/dkaopkdfoakspdf>. TODO

            |                      |                     |
----------: | -------------------- | ------------------- |
*string*    | **label**             | label shown on button |
*string*    | **url**             | button target URL |
*boolean*    | **secondaryStyle**             | use secondary style for rendering this button |

### Map type

```json
{
    "type": "map",
    "location": "-15.132456,33.5487865",
    "size": "small",
    "zoom": 3,
    "collapsed": true
}
```

Shows Google Maps widget of location at specified coordinations.

            |                      |                     |
----------: | -------------------- | ------------------- |
*string*    | **location**             | default location of showed map |
*string*    | **size**             | size of showed Google Maps widget |
*number*    | **zoom**             | default map zoom |
*boolean*    | **collapsed**             | the map can be collapsible, if set true, there will be reveal button instead of map |

### Text block type

```json
{
    "type": "textblock",
    "content": "Lorem ipsum dolor sit amet"
}
```

Simple piece of text

            |                      |                     |
----------: | -------------------- | ------------------- |
*string*    | **content**             | content, html is ignored |

### HTML block type

```json
{
    "type": "htmlblock",
    "content": "Lorem ipsum dolor <strong>sit amet</strong>"
}
```

Simple piece of HTML code

            |                      |                     |
----------: | -------------------- | ------------------- |
*string*    | **content**             | html content |