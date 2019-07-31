# Extending the Web Service with a Database Module

You created a database and a table. You also created a module with functions to insert, update, select, and delete rows of the table. In this tutorial, you'll integrate the functions into a web service.

## Selecting Data

### Selecting One Row

In the _app.js_ file, use [app.get](https://expressjs.com/en/api.html#app.get.method) to service a GET request at the path _/select_.
