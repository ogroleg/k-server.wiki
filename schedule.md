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
   ["monday_data", ..., "sunday_data"]
 }
]
```
[{
    "classes": [monday_data, ..., sunday_data]
}]
someday_data:<br/>
[lesson1,<br/>
 lesson2,<br/>
 lesson3, ...]<br/>
somelesson_data:<br/>
{<br/>
 "id": int,<br/>
 "num": int,<br/>
 "week": int,<br/>
 "start": int (minutes from 00:00),<br/>
 "end": int (minutes from 00:00),<br/>
 "name": string,<br/>
 "teachers": array of teacher_data,<br/>
 "classrooms": array of classroom_data,<br/>
 "type": int<br/>
}<br/>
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