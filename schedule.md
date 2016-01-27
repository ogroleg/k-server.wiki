<a href="#schedulemy">/schedule/my</a>,<br/>
<a href="#schedulegroup_id-get">/schedule/{group_id} (GET)</a>,<br/>

### /schedule/my
**Type:** GET<br/>
**Params:** <br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
Array:<br/>
```
[
 {
  "classes": 
   [monday_data, tuesday_data, ...]
 }
]
```
someday_data:<br/>
```
[lesson1,
 lesson2,
 lesson3,
 ...
]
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
```
{
 "id": int,
 "name": string,
 "surname": string,
 "last_name": string
}
```
classroom_data:<br/>
```
{
 "id": int,
 "faculty_name": string,
 "faculty_id": int,
 "name": string
}
```
Array example:<br/>
```
[
 {
  "classes":   [
                 [
                   {
                     "id": 1234,
                     "num": 0,
                     "week": 0,
                     "start": 520,
                     "end": 600,
                     "name": "Math",
                     "teachers": [{"id": 241, "name": "Ivan", "surname": "Ivanov", "last_name": "Ivanovich"}],
                     "classrooms": [{"id": 175, "faculty_name": "mehmat", "faculty_id": 3, "name": "209"}],
                     "type": 0,
                   },
                 ],
               ]
 }
]
```

### /schedule/{group_id} (GET)
**Type:** GET<br/>
**Params:** <br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
<a href="#schedulemy">Info about array</a>
<br/>
<br/>