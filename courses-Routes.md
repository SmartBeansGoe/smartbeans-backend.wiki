## `/courses`-Routes

### GET `/courses/<course>/meta`

***Output***
```
{
  "name": <String>,
  "title": <String>,
  "config": {
    ...
  }
}
```

***Errors***
- 404: Invalid course

### GET `/courses/<course>/progress`

Returns all solved tasks as a list of taskids. Requires header `Authorization: Bearer <valid (session) token>`.

***Output***
```
[<Integer>, ...]
```

***Errors***
400: Invalid header format
401: Invalid token
403: Course does not correspond with session course

### GET `/courses/<course>/tasks`

Returns a list of all tasks for the given course.

***Output***
```
[
  {
    "taskid": <Integer>,
    "task_description": <String>,
    "lang": <String>,
    "tags": <String>,
    "order_by": <Integer>,
    "prerequisites": <String>
  },
  ...
]
```

***Errors***
- 404: Invalid course

### GET `/courses/<course>/tasks/<taskid>`

Returns a single task.

***Output***
```
{
  "taskid": <Integer>,
  "task_description": <String>,
  "lang": <String>,
  "tags": <String>,
  "order_by": <Integer>,
  "prerequisites": <String>
}
```

***Errors***
- 404: Invalid course or task id
