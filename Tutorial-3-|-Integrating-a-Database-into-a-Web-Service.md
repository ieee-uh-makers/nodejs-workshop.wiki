# Extending the Web Service with a Database Module

You created a database and a table. You also created a module with functions to insert, update, select, and delete rows of the table. In this tutorial, you'll integrate the functions into a web service.

## Setup

At the top of _app.js_ file, require the MemberDao module you created earlier like this:

```
const MemberDao = require('./MemberDao.js');
```

## Selecting Data

### Selecting One Row

In the _app.js_ file, use [app.get](https://expressjs.com/en/api.html#app.get.method) to process a GET request at the path _/getMember_.

You must be able to process the request for a [query string](https://en.wikipedia.org/wiki/Query_string). The you must process the string a query parameter called _id_. This is the member id to select from the database.

The server should return a JSON formatted response with the structure below

```js
{
  resource: { ... }, // possible values are the row object or null on failure
  status: "good",    // possible values are 'good' or 'bad'
  statusDetails: "Row found."
}
```

The code should look like this:

```js
app.get('/getMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    MemberDao.select(req.query.id).then(function(row) {
        if (row) {
            result.resource = row;
            result.statusDetails = "Row found."
        } else {
            result.resource = null;
            result.statusDetails = "Row not found."
        }

        res.send(result);
    });
});
```

You can test the API method by opening [http://localhost:3000/getMember?id=1](http://localhost:3000/getMember?id=1) in a web browser. You may changed the _id_ query parameter to whatever you want it to be.