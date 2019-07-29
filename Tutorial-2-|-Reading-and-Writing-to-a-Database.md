# Reading and Writing to a Database

## Setup

Install SQLite using the npm command. You may use the WebStorm terminal for this.

`npm install sqlite3 --save`

In the _node_modules_ folder of your project, you should see a _sqlite3_ folder.

## Designing the Database

Lets design an app that lists members in UH Makers. To make the app, we'll need to design a database. Our database will have a _members_ table with test data as shown below:

### members

| id | name | email |
| - | - | - |
| 1| Clark | clark@uh.edu |
| 2 | Goku | goku@uh.edu |
| 3 | Saitama | saitama@uh.edu |

## Creating the Database

Lets create a [class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) that has [methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions) for creating and managing the database. The code for managing the database can get very long if we extend the database with more tables in the future so we will name the class after the members table and make the class primarily responsible for that table.