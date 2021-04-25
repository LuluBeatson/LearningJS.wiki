# Strings

```jsx
let message = 'good nite'
```
## Concatenation

```jsx
let age = 7;

'Tommy is ' + age + ' years old.';
```
## Interpolation with Template Literals
Allow embedded expressions, `${expression}`. While regular strings use single `'` or double `"` quotes, template literals use backticks ` instead.
```jsx
`Tommy is ${age} years old.`;
```
## Length

```jsx
string.length
```

## String Methods
### .toUpperCase()
```jsx
'hello'.toUpperCase() // return 'HELLO'
```
### .startsWith()
```jsx
'Hey'.startsWith('H') // return true
```
### .trim()
Removes spaces from beginning and end
```jsx
'    Remove whitespace   '.trim()
```
### .split(subtring)
```jsx
'Hello World'.split(' ') // returns array ['Hello', 'World']
```