# Loops
## Increment & Decrement
```jsx
let a = 10;
a++;
console.log(a); // Output: 11

let b = 20;
b--;
console.log(b); // Output: 19
```

## While
```jsx
let i = 0;
while (i < 5) {        
   console.log(i);
   i++;
}
```       
## Do ... While ...
Executes a block of code once, checks if a condition is true, and then repeats the loop as long as the condition is true

Always executes at least once
```jsx
x = 0
i = 0
  
do {
  x = x + i;
  console.log(x)
  i++;
} while (i < 5);
  
// Prints: 0 1 3 6 10

## Break
exits loop immediately

```jsx
for (let i = 0; i < 99; i += 1) {
  if (i > 5) {
      break;
  }
  console.log(i)
}
  
// Output: 0 1 2 3 4 5
```

## Array Loops
```jsx
for (let i = 0; i < array.length; i++){
  console.log(array[i]);
}
  
// Output: Every item in the array
```

## Reverse Loops
```jsx
const items = ['apricot', 'banana', 'cherry'];
  
for (let i = items.length - 1; i >= 0; i -= 1) {
  console.log(`${i}. ${items[i]}`);
}
  
// Prints: 2. cherry
// Prints: 1. banana
// Prints: 0. apricot
```