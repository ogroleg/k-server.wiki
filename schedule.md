## /schedule

<a href="#schedulemy">/schedule/my</a>,<br/>
<a href="#schedulegroup_id-get">/schedule/{group_id} (GET)</a>,<br/>
<a href="#schedulegroup_id-post">/schedule/{group_id} (POST)</a>,<br/>
<a href="#schedulegroup_idclass_id-post">/schedule/{group_id}/{class_id} (POST)</a>,<br/>
<a href="#schedulefaculties">/schedule/faculties</a>,<br/>
<a href="#schedulegroups">/schedule/groups</a><br/>

<a name="array">Array:</a><br/>
```
[
 {
  "weeks": 
   {
    "0":
     [monday_data, tuesday_data, ...],
    "1":
     [monday_data, tuesday_data, ...],
    ...
   }
 }
]
```
someday_data:<br/>
```
[class1,
 class2,
 class3,
 ...
]
```
<a name="class">someclass_data:</a><br/>
```
{
 "id": int,
 "num": int,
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
 "middle_name": string
}
```
classroom_data:<br/>
```
{
 "id": int,
 "faculty": string,
 "faculty_id": int,
 "name": string
}
```
Array example:<br/>
```
[
 {
  "weeks":
     {
        "1":   
               [
                 [],  # monday_data
                 [],  # tuesday_data
                 [],
                 [
                   {
                     "id": 1234,
                     "num": 0,
                     "start": 520,
                     "end": 600,
                     "name": "Math",
                     "teachers": [{"id": 241, "name": "Ivan", "surname": "Ivanov", "middle_name": "Ivanovich"}],
                     "classrooms": [{"id": 175, "faculty_name": "mehmat", "faculty_id": 3, "name": "209"}],
                     "type": 0,
                   },
                 ],
                 [],
                 [],
                 [],  # sunday_data
               ]
     }
 }
]
```

### /schedule/{group_id} (GET)
**Type:** GET<br/>
**Params:** <br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
<a href="#array">Info about array</a>

### /schedule/{group_id} (POST)
**Type:** POST<br/>
**Params:** data - json, <a href="#array">see info</a><br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
replace schedule with data parameter<br/>
data - словник, який має виглядати аналогічно тому розкладу, який отримується через GET запит.<br/>
але є певні обмеження на поля конкретних занять:<br/>
* num, week, type - типу int, при цьому >=0
* start, end - типу int, при цьому >=0 && <=60*24
* day - типу int, при цьому >=0 && <=6
* teachers, classrooms варто передавати як масиви id
приклад параметру data:<br/>
```
{"weeks":
 {"1":
  [
   [
    {
     "classrooms": [1, 2, 3, 4],
     "end": 1,
     "name": "math",
     "start": 1,
     "num": 1,
     "teachers": [1, 2, 3],
     "type": 2
    }
   ],
   [],
   [],
   [],
   [],
   [],
   []
  ]
 }
}
```


### /schedule/{group_id}/{class_id} (POST)
**Type:** POST<br/>
**Params:** data - json, <a href="#class">see info</a><br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
replace class schedule with data parameter<br/>
допускає зміну окремих полів без необхідності передавати всі дані заняття<br/>
допустимі поля: num, week, type, day, start, end, name, teachers, classrooms<br/>
приклад data (конкретні обмеження читай у попередньому методі):<br/>
```
{"teachers": [1, 2]}
```
при цьому на кожне передане поле (із допустимих) у словнику, що знаходиться у result буде знаходитися булева відповідь успішності на зразок:<br/>
```
{"status": 1, "result": [{"teachers": true}], "error": 0}
```
Всі поля, позначені як true будуть успішно збережені, натомість всі поля з false будуть проігноровані і не оновлені.


### /schedule/faculties
**Type:** GET<br/>
**Params:** <br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
Array:<br/>
```
[
 {
   "id": int,
   "name": string,
   ...
 }, ...
]
```

### /schedule/groups
**Type:** GET<br/>
**Params:** faculty - int<br/>
**Response:** json {"status": int_code, "result": array, "error": int_code}<br/>
Array:<br/>
```
[
 {"1 bachelor":
   [
    {
    "id": int,
    "name": string
    }
    ,...
   ],
  "2 bachelor":
   ...
 }, ...
]
```