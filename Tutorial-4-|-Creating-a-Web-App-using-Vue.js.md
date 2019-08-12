# Creating a Web App using Vue.js

You created an web API for inserting, selecting, updating, and deleting data from a database. In this tutorial, you will create a web app that uses the API you created.

## Designing the user interface

Design the user interface using a framework called Vue.js and a set of [responsive](https://www.smashingmagazine.com/2011/01/guidelines-for-responsive-web-design/) components from [BootstrapVue](https://bootstrap-vue.js.org/).

## Installing Vue.js

In WebStorm, right-click the _root folder_ of your project and click _Open in Terminal_.

Create a new Vue.js project in the directory _www_.

```sh
npx @vue/cli create wwww
```

If prompted for a _preset_, select the default one (for babel/eslint).

This will install a Vue.js template app in the _www_ directory that you can customize and extend.

To see what the app looks like, enter these commands into the terminal:

```sh
cd www
npm run server
```