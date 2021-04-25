
```jsx
// The parameter is name
function sayHello(name) {
return `Hello, ${name}!`;
}
```

## Arrow Functions

```jsx
// Arrow function with two arguments 
const sum = (a, b) => { 
  return a + b; 
}; 
console.log(sum(2,5)); // Prints: 7

// Arrow functions with a single argument 
const checkWeight = weight => { 
  console.log(`Baggage weight : ${weight} kilograms.`); 
}; 
checkWeight(25); // Prints: Baggage weight : 25 kilograms.
```

## Functions as variables

```jsx
let plusFive = (number) => {
  return number + 5;  
};
// f is assigned the value of plusFive
let f = plusFive;
  
plusFive(3); // 8
// Since f has a function value, it can be invoked. 
f(9); // 14
```

## Callback Function

a function passed into another as an argument

```jsx
const isEven = (n) => {
  return n % 2 == 0;
}
  
let printMsg = (evenFunc, num) => {
  const isNumEven = evenFunc(num);
  console.log(`The number ${num} is an even number: ${isNumEven}.`)
}
  
// Pass in isEven as the callback function
printMsg(isEven, 4); 
// Prints: The number 4 is an even number: True.
```

## Higher Order Functions

a function that accepts functions as parameters and/or returns a function

## Varying number of arguments
Using the `arguments` keyword, push them into an array

```jsx
function sym() {
  var args = [];
  for (var i = 0; i < arguments.length; i++) {
    args.push(arguments[i]);
  }

  function symDiff(arrayOne, arrayTwo) {
    var result = [];

    arrayOne.forEach(function(item) {
      if (arrayTwo.indexOf(item) < 0 && result.indexOf(item) < 0) {
        result.push(item);
      }
    });

    arrayTwo.forEach(function(item) {
      if (arrayOne.indexOf(item) < 0 && result.indexOf(item) < 0) {
        result.push(item);
      }
    });

    return result;
  }

  // Apply reduce method to args array, using the symDiff function
  return args.reduce(symDiff);
}
```

