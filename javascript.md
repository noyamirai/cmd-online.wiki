# Javascript ES5 to ES6 :eyes:

During our first year of school we learned the ES5 way of Javascript, however that's not the standard anymore. JS ES6 has new syntax and other features that modernizes your code and makes it more readable.

There are a few key changes to the syntax that you should know of. For example, in ES6 you no longer declare variables with `var`. Instead, we now use `const` and `let`. The `let` keyword has the same meaning as `var`, the `const` keyword however is slightly different. Once you declare a `const` it becomes an immutable variable.

```javascript
// ES5
var bodyElement = document.querySelector("body");

// ES6
const bodyElement = document.querySelector(`body`);
```

Another key change to the syntax is the way we write our functions. In ES6 we use arrow functions. Using arrow functions makes your code more readable and provides structure.

```javascript
// ES5
function myFunction() {
    console.log("ES5 function");
}

// ES6
const myFunction = () => {
    console.log(`ES6 function!`);
}
```

Lastly, in ES6 we use template literals or template strings. Instead of using the `+` operator in a string to add variables, we can now use backticks and add `${...}` with a variable inside.

```javascript
// ES5
function callMe(name) {
    return "Hello " + name "! Welcome to ES5";
}

const callMe = (name) => {
    return `Hello ${name}! Welcome to ES6!`;
}
```

For me, these were the biggest and most noticable changes I had to remember. There are several other syntax changes, but you can read about those [here](https://www.freecodecamp.org/news/write-less-do-more-with-javascript-es6-5fd4a8e50ee2/).
