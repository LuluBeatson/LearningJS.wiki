# Introduction

## Comments
```jsx
// This is a comment

/*  
This is a
multiline
comment
*/
```

## Print messages

```jsx
console.log('Hi there!')
// Prints: Hi there!
```

## Typeof

```jsx
let newVariable = 'Playing around with typeof.'

console.log(typeof newVariable)
// pints "string"
```

## Declaring Variables
- `var` is used in pre-ES6 versions of JavaScript.

    ```jsx
    var favoriteFood = 'pizza'
    ```

- `let` is the preferred way to declare a variable when it can be reassigned. A let variable will contain `undefined` if nothing is assigned to it.

    ```jsx
    let count; 
    console.log(count); // Prints: undefined
    count = 10;
    console.log(count); // Prints: 10
    ```

- `const` is the preferred way to declare a variable with a constant value. Any attempt of re-assigning a `const` variable will result in JavaScript runtime error.

## Library.method

```jsx
// Returns a number between 0 and 1
Math.random()
```

## Numbers

```jsx
let amount = 6
let price = 4.99
```

## Booleans

```jsx
let lateToWork = true
```

## Null & Undefined

```jsx
let x = null
let y= undefined
```
