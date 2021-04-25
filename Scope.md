# Scope

- *Global* scope (declared outside all {}, global variables should be kept to a minimum)
- *File* or *module* scope (the value/function can only be accessed from within the file)
- *Function* scope (only visible within the function),
- *Code block* scope (only visible within a `{ ... }` codeblock)

`const` and `let` are block scoped variables

```jsx
const isLoggedIn = true;
  
if (isLoggedIn == true) {
  const statusMessage = 'User is logged in.';
}
  
console.log(statusMessage);
  
// Uncaught ReferenceError: statusMessage is not defined
```