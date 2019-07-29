# Reading and Writing to a Database

## Setup

Install SQLite using the npm command. You may use the WebStorm terminal for this.

`npm install sqlite3 --save`

In the _node_modules_ folder of your project, you should see a _sqlite3_ folder.

## Designing the Database

Lets design an app that lists members in UH Makers and what courses each one has took. To make the app, we'll need the design a database. Our database will a _members_ table, a _memberCourses_ table and a _courses_ table. Our tables will have test data in it.

### members

| id | name | email |
| - | - | - |
| 1| Clark | clark@uh.edu |
| 2 | Goku | goku@uh.edu |
| 3 | Saitama | saitama@uh.edu |

### memberCourses

| memberId | courseId | courseName | isCompleted |
| - | - | - | - |

### courses

| id | name |
| - | - |
| 1 | Raspberry Pi  |
| 2 | Arduino |
| 3 |  |
