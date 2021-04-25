## array.reduce()
a callback function that iterates through an array and returns a single value

- `(accumulator, currentValue)` as arguments
    - `accumulator` value returned by last iteration
    - `currentValue` current element being read

```jsx
const arrayOfNumbers = [1, 2, 3, 4];
  
const sum = arrayOfNumbers.reduce((accumulator, currentValue) => {  
  return accumulator + currentValue;
});
  
console.log(sum); // 10
```

## array.forEach()
executes a callback function on each of the elements
```jsx
const fruits = ['mango', 'papaya', 'pineapple', 'apple'];

// Iterate over fruits below
fruits.forEach(fruit => {console.log(`I want to eat a ${fruit}`)})ere, the callback function containing console.log() will be executed 5 times
```

## array.filter()
```jsx
const randomNumbers = [4, 11, 42, 14, 39];
const filteredArray = randomNumbers.filter(n => {  
  return n > 5;
});
```

## array.map()

like list comprehension, takes an arrow function as an argument

```jsx
const finalParticipants = ['Taylor', 'Donald', 'Don', 'Natasha', 'Bobby'];
  
const announcements = finalParticipants.map(member => {
  return member + ' joined the contest.';
})
```