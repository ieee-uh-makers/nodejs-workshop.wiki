# Creating a Data Editor

# Displaying a List

Display all the members in the database when the web browser loads the page at http://localhost:3000/. This is the _home_ page.

In WebStorm, navigate to _/www/components_. Right-click the _/www/components_ node and click _New > Vue Component_. When prompted for a name, call the component _Members_.

You should have a new component like this:

```js
<template>
    
</template>

<script>
    export default {
        name: "Members"
    }
</script>

<style scoped>

</style>
```

## List members with v-for

In the template section of the new component, make the following changes:

* Add a &lt;h2&gt; at the top
* Below it add an HTML unordered list &lt;ul&gt;)
* Insert an &lt;li&gt; within the &lt;ul&gt; that displays properties of a member.
* Add CSS classes for styling (you'll add the CSS styles soon).

Make it look like this:

```js
<template>
    <h2>Our Members</h2>

    <ul>
        <li>
            <span class="badge">{{ member.id }}</span> {{ member.name }}
        </li>
    </ul>
</template>

<script>
    export default {
        name: "Members"
    }
</script>

<style scoped>
    .badge { }
</style>
```

That shows one member. To list them all add a `v-for` to the `<li>` to iterate through the list of members:

```js
<li v-for="member in members">
```

The [v-for](https://vuejs.org/v2/guide/list.html) is a View.js directive for rendering a list of items based on an array.

The syntax is as follows:

* `li` is the host element
* `members` holds the members list from the _script_ section of the component.
* `member` holds the current member object for each iteration through the list.