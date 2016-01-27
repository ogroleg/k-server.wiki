<a href="#schedulemy">/schedule/my</a>,<br/>

### /schedule/my
**Type:** GET<br/>
**Params:** <br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
Array:<br/>
```json
[
 {
  "classes": 
   ["monday_data", "tuesday_data",]
 }
]
someday_data:<br/>
```json
["lesson1",
 "lesson2",
 "lesson3",]
```
somelesson_data:<br/>
```
{
 "id": int,
 "num": int,
 "week": int,
 "start": int (minutes from 00:00),
 "end": int (minutes from 00:00),
 "name": string,<br/>
 "teachers": array of teacher_data,
 "classrooms": array of classroom_data,
 "type": int
}
```
teacher_data:<br/>
{<br/>
 "id": int,<br/>
 "name": string,<br/>
 "surname": string,<br/>
 "last_name": string}<br/>
classroom_data:<br/>
{<br/>
 "id": int,<br/>
 "faculty_name": string,<br/>
 "faculty_id": int,<br/>
 "name": string}<br/>
Array example:<br/>
[<br/>
 {<br/>
  "classes":   [<br/>
                 [<br/>
                   {<br/>
                     "id": 1234,<br/>
                     "num": 0,<br/>
                     "week": 0,<br/>
                     "start": 520,<br/>
                     "end": 600,<br/>
                     "name": "Math",<br/>
                     "teachers": [{"id": 241, "name": "Ivan", "surname": "Ivanov", "last_name": "Ivanovich"}],<br/>
                     "classrooms": [{"id": 175, "faculty_name": "mehmat", "faculty_id": 3, "name": "209"}],<br/>
                     "type": 0,<br/>
                   },<br/>
                 ],<br/>
               ]<br/>
 }<br/>
]<br/>
<br/>
<br/>
<br/>