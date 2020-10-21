## Backend coding and maintenance reference 

File structure for the backend: 

```
Project
├── Server.js
├── App.js
├── .gitignore
├── README.md
├── package.json
├── yarn.lock
├── .env
├── Routes
   └── index.js
├── Controllers
   └── index.js
├── Database
   └── index.js
├── Models
   └── index.js
├── Helpers
   └── index.js
```

- All functions will be imported to their respective `index.js` files that reside in the same folders and exported from there after
- Arrow functions will be preffered over Legacy functions style
```
For example
// This is the preffered arrow function style.
const xFunction = () => {
   // function body here.
}

// Instead of this legacy function style.
function xFunction() {
   // function body.
}

```
- Exporting function style would be preferred as below
```
// first function.
const xFunction = () => {}
// second function.
const yFunction = () => {}

... other functions

// and export functions as below
module.exports = { xFunction, yFunction, ...other functions };
```