Ref: https://github.com/unknowntpo/courses_manager/issues/11

# GraphQL API Specification

🚧  TODO: finish the spec

## Mutation:CourseCreate

### User Input:

- mutation:

```
mutation courseCreate($input: CourseCreateInput!) {
        courseCreate(input: $input) {
          course {
            id
            name
            lecturer
            description
            chapters {
              name
              position
              units {
                name
                description
                content
                position
              }
            }
          }
          error
        }
 }
```

- variables:

```
{
   "input":{
      "input":{
         "name":"Go",
         # "lecturer":"Rob Pike",
         "description":"hardcore!",
         "chapters":[
            {
               "name":"Setup",
               "units":[
                  {
                     # "name":"Run go build",
                     "description":"easy",
                     "content":"go build"
                  }
               ]
            },
            {
               "name":"Learn the basics",
               ## "units":
               ]
            }
         ]
      }
   }
}
```

Expected response:
- When 
- The invalid field will be shown.
- If error is inside an array, then `_index` will be noted to helper user debug the input.

```
{
   "data":{
      "courseCreate":{
         "course":null,
         "error":{
            "lecturer":"Can't be blank",
            "chapters":[
               {
                  "_index":0,
                  "units":[
                     {
                        "_index":0,
                        "name":"can't be blank"
                     }
                  ]
               },
               {
                  "_index":1,
                  "units":"can't be blank"
               }
            ]
         }
      }
   }
}
```
### Mutation:CourseUpdate
🚧  TODO: finish the spec


input:
mutation:

```
mutation courseUpdate($input: CourseUpdateInput!) {
  courseUpdate(input: $input) {
   	course {
      name
      lecturer
      description
      chapters {
        id
        courseId
        name
        position
      }
  	}
  }
}
```

variables:
```
{
   "input":{
      "id":306,
      "input":{
         "name":"Go",
         "lecturer":"Rob Pike",
         "description":"hardcore!",
         "chapters":[
            {
               "id":567,
               "name":"Good chapter",
               "courseId":306,
               "position":30
            },
            {
               "id":568,
               "name":"Marvin Willms JD",
               "courseId": 306,
               "position":0
            }
         ]
      }
   }
}
```
response data If error occured:
```
{
   "data":{
      "courseUpdate":{
         "error":{
            "course":{
               "name":[
                  "can't be blank"
               ],
               "lecturer":[
                  "can't be blank"
               ]
            }
         },
         "course":null
      }
   }
}
```
### Mutation:ChapterUpdate
🚧  TODO: finish the spec

### Mutation:ChapterReorder
🚧  Unfinished spec:
- https://github.com/unknowntpo/courses_manager/issues/9

Description:

We use a Hash whose key is the ID of chapter, and value is the position you want to order.

Input:

```
mutation {
  chapterReorder(course_id: 8, chapters_input: { "1": 3, "2": 1, "3": 2 }) {
    course {
        name
        lecturer
        description
        chapters {
          id
          courseId
          name
          position
        }
     }
  }
}
```

Output:

```
{
  "data": {
    "chapterReorder": {
      "course": {
        "name": "Miss Adelaide Dickinson",
        "lecturer": "Ruben Prohaska",
        "description": "reiciendis",
        "chapters": [
          {
            "id": "27",
            "courseId": 8,
            "name": "Erik Rolfson",
            "position": 1
          },
          {
            "id": "28",
            "courseId": 8,
            "name": "Alexandria Mayert",
            "position": 2
          },
          {
            "id": "29",
            "courseId": 8,
            "name": "Lanny O'Reilly",
            "position": 3
          },
        ]
      }
    }
  }
}
```
### Mutation:UnitUpdate
🚧  TODO: finish the spec
### Mutation:CourseDelete
🚧  TODO: finish the spec
### Query:courses
🚧  TODO: finish the spec

list courses with pagination

```
# Welcome to Altair GraphQL Client.
# You can send your request using CmdOrCtrl + Enter.

# Enter your graphQL query here.
query {
  courses(after: "Mg",first: 1) {
    edges {
      cursor
      node {
        name
        lecturer
        description
        chapters {
          name
          courseId
          units {
            chapterId
            name
            content
            description
          }
        }
      }
    }
    pageInfo {
      startCursor
      endCursor
      hasNextPage
      hasPreviousPage
    }
  }
}
```

Result:
```
{
  "data": {
    "courses": {
      "edges": [
        {
          "cursor": "Mw",
          "node": {
            "name": "Go",
            "lecturer": "asdfas",
            "description": "hardcore!",
            "chapters": [
              {
                "name": "Setup",
                "courseId": 3,
                "units": []
              },
              {
                "name": "Learn the basics",
                "courseId": 3,
                "units": []
              }
            ]
          }
        }
      ],
      "pageInfo": {
        "startCursor": "Mw",
        "endCursor": "Mw",
        "hasNextPage": true,
        "hasPreviousPage": true
      }
    }
  }
}
```
***
