## Lab Title

### Writing Modular JavaScript with ES6 Features

---

## Lab Overview

In this lab, you will practice writing **modular JavaScript** using **ES6 features**, focusing on:

* Creating and exporting functions from modules
* Importing functions into other files
* Using **arrow functions**
* Structuring a small back-end–style utility project

This lab reinforces modern JavaScript practices commonly used in Node.js applications.

---

## Learning Objectives

By the end of this lab, you will be able to:

1. Explain the purpose of JavaScript modules
2. Use `export` and `import` statements correctly
3. Write functions using arrow function syntax
4. Organize JavaScript code into reusable modules
5. Run a modular JavaScript program using Node.js

---

## Prerequisites

Students should already be familiar with:

* Basic JavaScript syntax
* Functions and variables
* Running JavaScript files with Node.js

---

## Lab Setup

### Step 1: Project Structure

Create a new project folder:

```bash
mkdir es6-modules-lab
cd es6-modules-lab
```

Initialize the project:

```bash
npm init -y
```

Edit `package.json` and add:

```json
{
  "type": "module"
}
```

Create the following file structure:

```
es6-modules-lab/
├── mathUtils.js
├── stringUtils.js
└── app.js
```

---

## Lab Tasks

### Task 1: Create a Math Utility Module

In `mathUtils.js`, create and export the following arrow functions:

* `add(a, b)`
* `subtract(a, b)`
* `multiply(a, b)`

**Requirements:**

* Use arrow function syntax
* Export each function using **named exports**

**Example behavior:**

```js
add(5, 3) // 8
```

---

### Task 2: Create a String Utility Module

In `stringUtils.js`, create and export:

* `toUpperCase(str)`
* `toLowerCase(str)`
* `getLength(str)`

**Requirements:**

* Use arrow functions
* Export functions using named exports

---

### Task 3: Import and Use Modules

In `app.js`:

1. Import all required functions from both modules
2. Call each function with sample data
3. Print the results to the console

**Example output:**

```
Add: 10
Subtract: 4
Multiply: 12
Uppercase: HELLO
Lowercase: world
Length: 5
```

Run the app:

```bash
node app.js
```

---

## Bonus Challenge (Optional)

If time allows:

* Create a **default export** in one module
* Import it alongside named exports
* Refactor one function to use implicit return

---

## Deliverables

Students should submit:

* `mathUtils.js`
* `stringUtils.js`
* `app.js`

All files should:

* Use ES6 `import/export`
* Use arrow functions
* Run without errors

---

## Reflection Questions (Wrap-Up)

1. Why are ES6 modules useful in back-end development?
2. What is the difference between named exports and default exports?
3. How does modular code improve maintainability?
