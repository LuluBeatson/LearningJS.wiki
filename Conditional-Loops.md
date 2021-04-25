## Else/else if

```jsx
const size = 10;
  
if (size > 100) {
  console.log('Big');
} else if (size > 20) {
  console.log('Medium');
} else if (size > 4) {
  console.log('Small');
} else {
  console.log('Tiny');
}
// Print: Small
```

## Switch

checking an expression against multiple `case` clauses (executing code after `:`, finishing with `break`)

```jsx
const food = 'salad';
  
switch (food) {
  case 'oyster':
    console.log('The taste of the sea 🦪');
    break;
  case 'pizza':
    console.log('A delicious pie 🍕');
    break;
  default:
    console.log('Enjoy your meal');
}
  
// Prints: Enjoy your meal
```