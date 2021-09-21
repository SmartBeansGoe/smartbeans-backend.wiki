## Other Routes

### POST `/task`



***Input***
```
{
  "taskid": <Integer>,
  "taskDescription": {
    ...
  },
  "solution": <String>,
  "lang": <String>,
  "tests": [
    ...
  ],
  "courseMetaData": [
    {
      "courseName": <String>,
      "tags": [
        {
          "name": <String>,
          "points": <Integer> (optional)
        },
        ...
      ],
      "orderBy": <Integer>,
      "prerequisites": {
        ...
      }
    },
    ...
  ]
}
```