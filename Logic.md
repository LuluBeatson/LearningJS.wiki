## Basics
```jsx
true || false;        // true
10 > 5 || 10 > 20;    // true
false || false;       // false
10 > 100 || 10 > 20;  // false

true && true;      // true
1 > 2 && 2 > 1;    // false
true && false;     // false
4 === 4 && 3 > 1;  // true
```
## Negation
```jsx
let lateToWork = true;
let oppositeValue = !lateToWork;
  
console.log(oppositeValue); 
// Prints: false
```

## Comparison
- `===` strict equal
- `!==` strict not equal
- `>` greater than
- `>=` greater than or equal
- `<` less than
- `<=` less than or equal

## Ternary Operator

condition followed by a `?` operator, and then two expressions separated by a `:`

If the condition evaluates to true, the first expression is executed, otherwise, the second expression is executed.

```jsx
let price = 10.5;
let day = "Monday";
  
day === "Monday" ? price -= 1.5 : price += 1.5;
```