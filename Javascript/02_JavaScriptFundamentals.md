## JavaScript Fundamentals

<img width="280" height="102" alt="image" src="https://github.com/user-attachments/assets/8c0c8bc8-e593-4075-9dc7-8f1d66eccc78" />


### Introduction to JavaScript

<details>
  <summary> 1. <b> What is JavaScript? </b> </summary>

JavaScript is a ***high-level, dynamically typed, interpreted (commonly JIT-compiled) programming language***
primarily ***used to make web applications interactive and dynamic***.

It can run in:
- **Browsers** - for frontend development.
- **`Node.js`** - for backend development.
- **Other JavaScript runtimes** - for different application environments.

**Example**: Imagine you are visiting an online shopping website.
| Action	                  | Technology   |
|---------------------------|--------------|
| Display product structure |	`HTML`       |
| Style product cards       | `CSS`        |
| Add product to cart	      | `JavaScript` |
| Process cart API requests	| `Node.js`    |
| Display updated cart	    | `ReactJS` (commonly)| 

JavaScript provides the programming logic behind these interactions.

---
</details>

<details>
  <summary> 2. <b> JavaScript vs HTML vs CSS </b> </summary>

<br/>

<img width="55" height="52" alt="image" src="https://github.com/user-attachments/assets/dc1be929-81c6-4770-b2e5-b98820827d41" />

> **HTML - Structure** <br/>
> Defines headings, paragraphs, buttons, forms and other elements.

<img width="55" height="52" alt="image" src="https://github.com/user-attachments/assets/e444b5e2-ae37-45f0-ba4b-ad81026c4687" />

> **CSS - Presentation** <br/>
> Controls colors, fonts, layouts, spacing and responsiveness.

<img width="55" height="52" alt="image" src="https://github.com/user-attachments/assets/e86b1e2c-0f5a-4005-9dcf-ff594a7af3cf" />

> **JavaScript - Behavior** <br/>
> Handles logic, events, calculations, API requests and dynamic updates.

---
</details>

<details>
  <summary> 3. <b> Where does JavaScript execute? </b> </summary>

JavaScript **needs a runtime environment** to be executed. 

There are two important environments:

**1. Browser environment** like `Chrome, Firefox, Edge, Brave, DuckduckGo`.
- JavaScript executes inside the browser.
- Can interact with HTML through the DOM.
- Can handle user events like clicks and keyboard input.

**2. `Node.js` environment**
- Executes JavaScript outside the browser.
- Used for backend development.
- Provides access to server-side capabilities such as file systems and networking.

> Note: **`ReactJS` is a JavaScript library, while `Node.js` is a JavaScript runtime.**

---
</details>

<details>
  <summary> 4. <b> First JavaScript program </b> </summary>

```js
console.log("Hello, World!");

let name = "Rahul";
let age = 25;

console.log(name);
console.log(age);

// Hello, World!
// Rahul
// 25
```
Let's understand the code:
- `console.log()` prints information to the console.
- `let` declares a variable.
- `"Rahul"` is a string.
- `25` is a number.

We can execute this code using the **Browser Developer Console or Node.js**.

---
</details>

<details>
  <summary> 5. <b> Important characteristics of JavaScript </b> </summary>

| Characteristic	  | Meaning                                                           |
|-------------------|-------------------------------------------------------------------|
| Dynamically typed	| Variable types are determined at runtime.                         |
| High-level	      | Developers don't manage low-level memory directly.                |
| Single-threaded execution model	| JavaScript code generally executes on one main thread per runtime context. |
| Prototype-based	  | Objects can inherit properties and methods from other objects.    |
| Multi-paradigm	  | Supports procedural, object-oriented and functional programming.  |
| JIT compilation	  | Modern engines can compile code during execution for performance. |

Example: Dynamically typed language
```js
let value = 100;

console.log(typeof value); // number

value = "Hello";

console.log(typeof value); // string
```
Here, the same variable can hold different types of values. This is called **dynamic typing**.

---
</details>

<details>
  <summary> 6. <b> JavaScript vs Java </b> </summary>

| JavaScript	                              | Java                                                         |
|-------------------------------------------|--------------------------------------------------------------|
| Dynamically typed	                        | Statically typed                                             |
| Prototype-based inheritance	              | Class-based inheritance                                      |
| Commonly runs in browsers and JS runtimes	| Runs on JVM                                                  |
| Supports JIT compilation	                | Supports JIT compilation                                     |
| Commonly used for web development	        | Used for enterprise, Android-related and backend development |

> JavaScript and Java are different programming languages despite having similar names.




Try explaining this answer in your own words rather than memorizing it.

---
</details>


<details>
  <summary> 7. <b> What is JavaScript and why do we use it? </b> </summary>

<br/>

JavaScript is a ***high-level, dynamically typed, multi-paradigm programming language used to develop interactive 
web applications***. 

It runs in browsers for frontend functionality and also outside browsers using runtimes like `Node.js` for backend 
development. 

It supports ***asynchronous programming, event handling and dynamic content updates***.

With libraries and frameworks like `ReactJS` and `Node.js`-based technologies, we can build full-stack applications 
using JavaScript.


---
</details>

<details>
  <summary> <b> JS Introduction Quiz </b> </summary>

<br/>

Q1. What is JavaScript primarily used for?
- [ ] A. Designing web page layouts
- [x] B. Making applications interactive and dynamic
- [ ] C. Managing database tables
- [ ] D. Creating HTML elements only

> JavaScript handles application logic, user interactions and dynamic behavior.

Q2. Which of the following is a JavaScript runtime?
- [ ] A. HTML
- [ ] B. CSS
- [x] C. `Node.js`
- [ ] D. ReactJS

> Node.js provides a runtime environment for executing JavaScript outside the browser.



Q3. What does dynamically typed mean?
- [ ] A. Variable types must be declared explicitly
- [x] B. A variable can hold values of different types during execution
- [ ] C. JavaScript supports only strings
- [ ] D. Variables cannot change values

> JavaScript determines types at runtime, and variables can be reassigned values of different types.

Q4. Which technology primarily handles the structure of a web page?
- [ ] A. JavaScript
- [ ] B. Node.js
- [ ] C. CSS
- [x] D. HTML

> HTML defines the structure and content of a web page.

Q5. Is ReactJS a programming language?
- [ ] A. Yes, it is a separate programming language
- [x] B. No, it is a JavaScript library
- [ ] C. Yes, it is a JavaScript runtime
- [ ] D. No, it is a database

> ReactJS is a JavaScript library for building user interfaces.

---
</details>

### JavaScript Variables - `var`, `let` and `const`.

<details>
  <summary> 1. <b> What is a variable? </b> </summary>

<br/>

***A variable is a named storage location used to hold data that a program can access and manipulate***.

Think of a variable as a container.

For example:
```js
let name = "Rahul";
let age = 25;
let salary = 30000;
```
Here:
- `name` stores `"Rahul"`.
- `age` stores `25`.
- `salary` stores `30000`.

JavaScript provides three main keywords to declare variables:
1. `var`
2. `let`
3. `const`

---
</details>

<details>
  <summary> 2. <b> <code> var </code> , <code> let </code> and <code> const </code> </b> </summary>

<br/>

> **`var` is the older way of declaring variables in JavaScript**.

```js
var name = "Rahul";

console.log(name);

// Reassignment
name = "Amit";

console.log(name);

// Output:
// Rahul
// Amit
```

We can also redeclare a variable using `var`.
```js
var age = 25;
var age = 30;

console.log(age); // 30
```


> **`let` was introduced in ES6 (2015).**

```js
let name = "Rahul";
console.log(name);  // Rahul

name = "Amit";
console.log(name); // Amit
```
However, redeclaring the same variable within the same scope is not allowed.
```js
let age = 25;

// SyntaxError
let age = 30;
```

> **`const` is used to declare variables that cannot be reassigned.**

```js
const country = "India";
console.log(country);     // India
```

Reassignment is not allowed:
```js
const age = 25;

age = 30; // TypeError
```

Also, we must initialize a `const` variable when declaring it.
```js
const name; // SyntaxError
```


---
</details>

<details>
  <summary> 3. <b> Difference between <code> var </code>, <code> let </code> and <code> const </code> </b> </summary>

<br/>

| Feature	                           | `var`	   | `let`	       | `const`       |
|------------------------------------|-----------|---------------|---------------|
| Scope	                             | Function	 | Block	       | Block         |
| Reassignment	                     | Yes	     | Yes	         | No            |
| Redeclaration in same scope	       | Yes	     | No	           | No            |
| Hoisted	                           | Yes	     | Yes	         | Yes           |
| Initial value	                     | undefined | Uninitialized | Uninitialized |
| Must initialize during declaration | No	       | No	           | Yes           |

In modern JavaScript, prefer `const` by default and use `let` when reassignment is necessary. 
Avoid `var` in most modern application code.

---
</details>

<details>
  <summary> 4. <b> Understanding Scope </b> </summary>

> **Scope** determines where a variable can be accessed in a program.

JavaScript has three important scopes:
- Global scope
- Function scope
- Block scope

**1. Global Scope**
> A variable declared outside functions and blocks generally has global scope.

```js
let name = "Rahul";

function greet() {
    console.log(name);
}

greet();           // Rahul
console.log(name); // Rahul
```
Both the function and the outer code can access variable `name`

**2. Function Scope**
> Variables declared using `var` inside a function are accessible only within that function.

```js
function display() {
    var age = 25;
    console.log(age);
}

display();        // 25
console.log(age); // ReferenceError
```
Why? <br/>
Because `age` is declared inside the function.

**3. Block Scope**
> A block is a piece of code enclosed within `{ }`.

Variables declared using `let` and `const` inside a block are accessible only within that block.

```js
if (true) {
    let age = 25;
    const name = "Rahul";

    console.log(age);  // 25
    console.log(name); // Rahul
}

console.log(age);  // ReferenceError
console.log(name); // ReferenceError
```
But look at `var`
```js
if (true) {
    var age = 25;
}

console.log(age); // 25
```
Why? <br/>
Because `var` is not block-scoped. It is function-scoped.

| Variable | Scope          |
|----------|----------------|
| `var`    | Function scope |
| `let`    | Block scope    |
| `const`  | Block scope    |

---
</details>

<details>
  <summary> 5. <b> Hoisting in JavaScript </b> </summary>

<br/>

> **Hoisting** is ***JavaScript's behavior of processing declarations before executing the code in their respective
scope.***

Let's understand it through examples.

Example 1: `var` hoisting
```js
console.log(a); // undefined
var a = 10;
console.log(a); // 10
```
Why? <br/>
Conceptually, JavaScript processes it like this:
```js
var a;
console.log(a);
a = 10;
```
The declaration is processed before execution, but the assignment happens at its original position.

Example 2: `let` hoisting
```js
console.log(a);  // ReferenceError
let a = 10;
```
Why? <br/>
`let` is also hoisted, but it remains uninitialized until its declaration is evaluated.

The period between entering the scope and executing the declaration is called the **Temporal Dead Zone (TDZ)**.

Example 3: `const` hoisting
```js
console.log(a);  // ReferenceError
const a = 10;
```
`const` also has a Temporal Dead Zone.

| Declaration	| Before declaration |
|-------------|--------------------|
| `var`	      | Returns undefined  |
| `let`	      | ReferenceError     |
| `const`	    | ReferenceError     |



---
</details>


<details>
  <summary> 6. <b> const with objects </b> </summary>

<br/>

Can we modify an object declared using `const`? <br/>
**Yes!**

```js
const user = {
    name: "Rahul",
    age: 25
};

user.age = 30;
console.log(user.age); // 30
```
But why? <br/>
Because `const` prevents reassignment of the variable, not modification of the object it references.

However
```js
const user = {
    name: "Rahul"
};

user = {
    name: "Amit"
}; // TypeError
```
This is not allowed because we are assigning a new object to the same variable.


---
</details>

<details>
  <summary> 7. <b> Common questions </b> </summary>

<br/>

Q1. What is the difference between `var`, `let` and `const`? <br/>
Ans: Explain scope, redeclaration and reassignment.

Q2. What is hoisting? <br/>
Ans: Explain how JavaScript handles declarations before code execution.

Q3. What is the Temporal Dead Zone? <br/>
Ans: Explain the period during which a `let` or `const` variable cannot be accessed before initialization.

Q4. Can we modify an object declared with const? <br/>
Ans: Yes. We can modify its properties, but cannot reassign the variable.

Q5. What is the difference between function scope and block scope? <br/>
Ans: Function-scoped variables are accessible throughout their function, whereas block-scoped variables are 
accessible only within their enclosing block.

---
</details>

<details>
  <summary> 8. <b> JS Variables Quiz </b> </summary>

<br/>

Q1. What will be the output?
```js
console.log(a);
var a = 10;
```
- [ ] A. 10
- [x] B. undefined
- [ ] C. ReferenceError
- [ ] D. null

> `var` is hoisted and initialized with undefined. Assignment occurs later.

Q2. What will happen?
```js
console.log(a);
let a = 20;
```
- [ ] A. 20
- [ ] B. undefined
- [x] C. ReferenceError
- [ ] D. null

> `let` is in its Temporal Dead Zone until its declaration is evaluated.

Q3. What will be the output?
```js
if (true) {
  var x = 10;
  let y = 20;
}
console.log(x);
```
- [x] A. 10
- [ ] B. 20
- [ ] C. undefined
- [ ] D. ReferenceError

> `var` is not block-scoped, so `x` remains accessible outside the if block.

Q4. What will be the output?
```
const user = { age: 20 };
user.age = 25;
console.log(user.age);
```
- [ ] A. 20
- [x] B. 25
- [ ] C. TypeError
- [ ] D. undefined

> `const` prevents reassignment, not modification of object properties.

Q5. Which declaration allows reassignment but not redeclaration in the same scope?
- [ ] A. var
- [x] B. let
- [ ] C. const
- [ ] D. All three

> `let` permits reassignment but does not permit redeclaration in the same scope.

---
</details>


### JavaScript Data Types and Type Coercion.

<details>
  <summary> 1. <b> What are data types in JavaScript? </b> </summary>

<br/>

> A data type ***defines the kind of value a variable can hold*** and the operations that can be performed on it.

For example:
```js
let name = "Rahul";
let age = 25;
let isDeveloper = true;
let salary = null;
```
Here:
- `name` is String
- `age` is Number
- `isDeveloper` is Boolean
- `salary` is Null

JavaScript has two major categories of data types:


**JavaScript data types**
                                                   
1. **Primitive types**             
- These represent individual values.  <br/>
String: `"Hello"`  <br/>
Number: `100`  <br/>
Boolean: `true, false`  <br/>
Undefined: `undefined`  <br/>
Null: `null` <br/>
BigInt: `100n` <br/>
Symbol: `Symbol()` <br/>

2. **Non-primitive type**
- Objects store collections of properties and values.
- Arrays and functions are also objects in JavaScript.
```js
let user = { name: "Rahul" };  // Object
 
let numbers = [10, 20, 30];    // Array

function greet() {            // Function
  console.log("Hello");
}
```

---
</details>

<details>
  <summary> 2. <b> Primitive data types </b> </summary>

<br/>

**String**
> A string represents textual data.
```js
let firstName = "Rahul";
let city = 'Patna';

console.log(typeof firstName); // string
```
Strings can be declared using single quotes, double quotes or backticks.

Backticks support template literals:
```js
let name = "Rahul";
let age = 25;

console.log(`My name is ${name} and I am ${age} years old.`);
// My name is Rahul and I am 25 years old.
```

**Number**
> JavaScript uses the number type for both `integers` and `floating-point` values
```js
let age = 25;
let price = 99.99;

console.log(typeof age);   // number
console.log(typeof price); // number
```

Special number values include:
```js
console.log(10 / 0);      // Infinity
console.log(-10 / 0);     // -Infinity
console.log("Hello" * 2); // NaN
```
**`NaN` means Not-a-Number**. Interestingly:
```js
console.log(typeof NaN); // number
```
This is a popular interview question!

**Boolean**
> A Boolean represents either `true` or `false`.
```js
let isLoggedIn = true;
let isAdmin = false;

console.log(typeof isLoggedIn); // boolean
```
Booleans are commonly used in conditional statements.


**Undefined**
> A variable declared without assigning a value contains `undefined`.
```js
let name;

console.log(name);        // undefined
console.log(typeof name); // undefined
```

**Null**
> `null` represents the intentional absence of a value.
```js
let user = null;

console.log(user);        // null
console.log(typeof user); // object
```

`Interview Trap` 

Why does `typeof null` return `"object"`? <br/>
This is a historical behavior in JavaScript that has been retained for backward compatibility. <br/>
It is not because null is actually an object.

**BigInt**
> BigInt is used to represent integers larger than the safe integer range of the Number type.
```js
let bigNumber = 123456789012345678901234567890n;

console.log(typeof bigNumber); // bigint
```
Remember the `n` suffix.

**Symbol**
> Symbol creates unique primitive values, often used as unique object property keys.
```js
let id1 = Symbol("id");
let id2 = Symbol("id");

console.log(id1 === id2); // false
```
Even though both have the same description, they are unique.

---
</details>

<details>
  <summary> 3. <b> Non-primitive data types </b> </summary>

<br/>

**Objects**
> Objects store data in key-value pairs.
```js
let employee = {
    name: "Rahul",
    age: 25,
    department: "IT"
};

console.log(employee.name);
console.log(employee.age);
```

**Arrays**
> Arrays store multiple values in an ordered collection.
```js
let numbers = [10, 20, 30, 40];

console.log(numbers[0]); // 10
console.log(typeof numbers); // object
```
Remember: `typeof an array` returns `"object"`.

To check whether a value is an array
```js
console.log(Array.isArray(numbers)); // true
```

**Functions**
> Functions are objects in JavaScript, but `typeof` returns `"function"`.
```js
function greet() {
    console.log("Hello");
}

console.log(typeof greet); // function
```

---
</details>

<details>
  <summary> 4. <b> typeof operator </b> </summary>

<br/>

The `typeof` operator returns a string indicating the type of a value.

Let's memorize these important outputs:
| Expression	          | Output       |
|-----------------------|--------------|
| `typeof "Hello"`	    | `"string"`   |
| `typeof 100`	        | `"number"`   |
| `typeof true`	        | `"boolean"`  |
| `typeof undefined`	  | `"undefined"`|
| `typeof null`	        | `"object"`   |
| `typeof 100n`	        | `"bigint"`   |
| `typeof Symbol()`	    | `"symbol"`   |
| `typeof []`	          | `"object"`   |
| `typeof {}`	          | `"object"`   |
| `typeof function(){}`	| `"function"` |

---
</details>

<details>
  <summary> 5. <b> Type coercion in JavaScript </b> </summary>

<br/>

> **Type coercion** is the process of converting a value from one data type to another.

JavaScript supports two types of conversion:
1. Implicit type coercion
2. Explicit type conversion

#### Implicit type coercion

> JavaScript automatically converts values when an operation requires it.

Example 1:
```js
console.log("5" + 2); // 52
```
Why? <br/>
Because the `+` operator performs string concatenation when one operand is a string. <br/>
The number `2` is converted into `"2"`.


Example 2:
```js
console.log("5" - 2);  // 3
```
Why? <br/>
The `-` operator performs numeric subtraction, so `"5"` is converted into `5`.

Example 3:
```js
console.log("10" * 2); // 20
console.log("20" / 2); // 10
```
JavaScript converts the strings into numbers.

Important rule:
| Operator | Common behavior                  |
|----------|----------------------------------|
| `+`	     | Addition or string concatenation |
| `-`	     | Numeric subtraction              |
| `*`	     | Numeric multiplication           |
| `/`	     | Numeric division                 |

#### Explicit type conversion

> Explicit conversion means the developer manually converts one type into another.

**`String()`**
```js
let age = 25;
let result = String(age);

console.log(result);        // "25"
console.log(typeof result); // string
```

**Number()**
```js
let value = "100";
let result = Number(value);

console.log(result);        // 100
console.log(typeof result); // number
```

**`Boolean()`**
```js
console.log(Boolean(1));        // true
console.log(Boolean(0));        // false
console.log(Boolean("Hello"));  // true
console.log(Boolean(""));       // false
```

---
</details>

<details>
  <summary> 6. <b> Truthy and Falsy values </b> </summary>

<br/>

In JavaScript, values are evaluated as either `true` or `false` when used in a Boolean context.

**Falsy values** <br/>
There are seven main falsy values:
```js
false
0
-0
0n
""
null
undefined
NaN
```
Technically, there are eight values listed above (false, positive/negative zero treated as one category, 
BigInt zero, empty string, null, undefined and NaN).

**Truthy values** <br/>
All other values are truthy, including empty arrays and empty objects.

Example:
```js
if ("Hello") {
    console.log("Truthy");  // Truthy
}

if (0) {
    console.log("Falsy");   // block does not execute.
}
```

Empty arrays and objects are truthy!
```js
console.log(Boolean([]));  // true
console.log(Boolean({}));  // true
console.log(Boolean("0")); // true
console.log(Boolean(" ")); // true
```


---
</details>


<details>
  <summary> 7. <b> <code> == </code> vs <code> === </code> </b> </summary>

<br/>

|                 `==`	                       |            `===`               |
|----------------------------------------------|--------------------------------|
| Loose equality	                             | Strict equality                |
| Performs type coercion when needed	         | Does not perform type coercion | 
| Compares values after applicable conversions | Compares type and value        |

Example
```js
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```
Why?
- `==` converts the string "5" into a number.
- `===` compares both type and value without coercing them.

> We prefer `===` in most application code to avoid unexpected type conversions.

---
</details>

<details>
  <summary> 8. <b> Real-world example of data type and type coersion </b> </summary>

<br/>

Suppose we're developing a shopping cart.

An API returns this price:
```js
let price = "500";
let quantity = 2;
```
We want to calculate the total.

Incorrect
```js
let total = price + quantity;
console.log(total);   // "5002"
```
Correct
```js
let total = Number(price) * quantity;
console.log(total); // 1000
```
This is why understanding type coercion is important when working with APIs in ReactJS and NodeJS


---
</details>

<details>
  <summary> 9. <b> Data Type Quiz </b> </summary>

<br/>

Q1. What is the output?
```js
console.log(typeof null);
```
- [ ] A. null
- [ ] B. undefined
- [x] C. object
- [ ] D. number

> `typeof null` returns object due to a historical JavaScript behavior.

Q2. What is the output?
```js
console.log("5" + 2);
console.log("5" - 2);
```
- [ ] A. 7 and 3
- [x] B. 52 and 3
- [ ] C. 52 and 52
- [ ] D. Error

> `+` performs string concatenation here, while `-` converts the string to a number.

Q3. What is the output?
```js
console.log(typeof NaN);
```
- [ ] A. NaN
- [ ] B. undefined
- [x] C. number
- [ ] D. object

> `NaN` (Not a Number) is a special value of the Number type

Q4. What is the output?
```js
console.log(Boolean([]));
console.log(Boolean({}));
```
- [ ] A. false and false
- [x] B. true and true
- [ ] C. true and false
- [ ] D. false and true

> Empty arrays and empty objects are both truthy.

Q5. What is the output?
```js
console.log(5 == "5");
console.log(5 === "5");
```
- [ ] A. true and true
- [ ] B. false and false
- [x] C. true and false
- [ ] D. false and true

> Loose equality allows coercion; strict equality checks type and value.

Q6. What is the output?
```js
console.log(typeof []);
console.log(Array.isArray([]));
```
- [ ] A. array and true
- [x] B. object and true
- [ ] C. object and false
- [ ] D. undefined and true

> Arrays are objects according to `typeof.Array.isArray()` correctly identifies arrays.

Q7. What is the output?
```js
console.log("10" * "2");
console.log("10" + "2");
```
- [ ] A. 20 and 12
- [ ] B. 102 and 102
- [x] C. 20 and 102
- [ ] D. Error and 12

> Multiplication converts both strings to numbers; addition concatenates two strings.

---
</details>

### Operators and Control Flow

- Arithmetic, assignment and comparison operators.
- Logical operators (`&&`, `||`, `!`).
- Ternary operator.
- `if`, `else if`, `else`.
- `switch` statements.
- Loops: `for`, `while`, `do...while`.
- `break` and `continue`.

<details>
  <summary> 1. <b> What are operators in JavaScript? </b> </summary>

<br/>

> Operators are ***special symbols used to perform operations on variables and values***.

Example:
```js
let a = 10;
let b = 5;
let result = a + b;
console.log(result); // 15
```
Here:
- `a` and `b` are operands.
- `+` is an operator.
- `15` is the result.

JavaScript provides several categories of operators.

---
</details>

<details>
  <summary> 2. <b> Arithmetic operators </b> </summary>

<br/>

Arithmetic operators perform mathematical calculations.

| Operator | Name	          | Example	  | Result         |
|----------|----------------|-----------|----------------|
| `+`	     | Addition	      | `10 + 5`	| 15             |
| `-`	     | Subtraction	  | `10 - 5`  | 5              |
| `*`	     | Multiplication	| `10 * 5`	| 50             |
| `/`	     | Division	      | `10 / 5`	| 2              |
| `%`	     | Modulus	      | `10 % 3`	| 1              |
| `**`	   | Exponentiation	| `2 ** 3`	| 8              |
| `++`	   | Increment	    | `a++`	    | Increases by 1 |
| `--`	   | Decrement	    | `a--`	    | Decreases by 1 |

**Modulus operator `%`** <br/>
The modulus operator returns the remainder after division.
```js
console.log(10 % 3); // 1
console.log(15 % 4); // 3
console.log(20 % 5); // 0
```

Real world use: Checking whether a number is even or odd.
```js
let number = 10;
if (number % 2 === 0) {
    console.log("Even");  // Even
} else {
    console.log("Odd");
}
```

**`++a` vs `a++`** 

Both operators increment a variable, but their return values differ.

**Pre-increment (`++a`)** <br/>
The variable is incremented first, then its value is returned.
```js
let a = 5;
console.log(++a); // 6
```

**Post-increment (`a++`)** <br/>

The original value is returned first, then the variable is incremented.
```js
let a = 5;
console.log(a++); // 5
console.log(a);   // 6
```
|       Increment and Decrement            |
|------------------------------------------|
| `++a` - Increment first.                 |
| `a++` - Use first, increment afterwards. |
| `--a` - Decrement first.                 |
| `a--` - Use first, decrement afterwards. |


---
</details>

<details>
  <summary> 3. <b> Assignment operators </b> </summary>

<br/>

Assignment operators assign values to variables.

| Operator | Example	 | Equivalent   |
|----------|-----------|--------------|
| `=`	     | `a = 10`	 | Assign 10    |
| `+=`	   | `a += 5`	 | `a = a + 5`  |
| `-=`	   | `a -= 5`	 | `a = a - 5`  |
| `*=`	   | `a *= 5`	 | `a = a * 5`  |
| `/=`	   | `a /= 5`	 | `a = a / 5`  |
| `%=`	   | `a %= 3`	 | `a = a % 3`  |
| `**=`	   | `a **= 2` | `a = a ** 2` |

Example
```js
let salary = 30000;
salary += 5000;
console.log(salary); // 35000
```

---
</details>

<details>
  <summary> 4. <b> Comparison operators </b> </summary>

<br/>

Comparison operators compare two values and return a Boolean (`true` or `false`).

| Operator | Meaning	             | Example             |
|----------|-----------------------|---------------------|
| `==`	   | Equal value	         | `5 == "5"` - true   |
| `===`	   | Strict equality	     | `5 === "5"` - false |
| `!=`	   | Not equal	           | `5 != 10` - true    |
| `!==`	   | Strict not equal	     | `5 !== "5"` - true  |
| `>`	     | Greater than	         | `10 > 5` - true     |
| `<`	     | Less than	           | `5 < 10` - true     |
| `>=`	   | Greater than or equal | `10 >= 10` - true   |
| `<=`	   | Less than or equal	   | `5 <= 10` - true    |

> We prefer strict comparison (`===` and `!==`) in normal application code.

---
</details>

<details>
  <summary> 5. <b> Logical operators </b> </summary>

<br/>

Logical operators are used to combine or reverse conditions.

There are three important logical operators.

**Logical AND (`&&`)**
> Returns true when both conditions are true.
```js
let age = 25;
let hasLicense = true;

console.log(age >= 18 && hasLicense); // true
```

Truth table:
| A	    | B	    | A && B |
|-------|-------|--------|
| true	| true	| true   |
| true	| false	| false  |
| false	| true	| false  |
| false	| false	| false  |

**Logical OR (`||`)**
> Returns true when at least one condition is true.
```js
let isAdmin = false;
let isManager = true;

console.log(isAdmin || isManager); // true
```

Truth table:
| A	    | B	    | A || B |
|-------|-------|--------|
| true	| true	| true   |
| true	| false	| true   |
| false	| true	| true   |
| false	| false	| false  |

**Logical NOT (`!`)**
> Reverses a Boolean value.
```js
let isLoggedIn = true;
console.log(!isLoggedIn); // false
```

**Short-circuit evaluation**
> JavaScript sometimes stops evaluating a logical expression once its result is determined.

```js
console.log(false && true); // false
console.log(true || false); // true
```

But there's a twist!

In JavaScript, `&&` and `||` do not necessarily return Boolean values. They return one of their operands.
```js
console.log("Hello" && "World"); // World
console.log("" || "Default");    // Default
```
Why?
- `&&` returns the first falsy operand, or the last operand if all are truthy.
- `||` returns the first truthy operand, or the last operand if all are falsy.


---
</details>

<details>
  <summary> 6. <b> Nullish coalescing operator (??) </b> </summary>

<br/>

The nullish coalescing operator returns the right-hand value only when the left-hand value is `null` or `undefined`.
```js
let username = null;
let result = username ?? "Guest";
console.log(result); // Guest
```

Compare it with OR:
```js
let count = 0;
console.log(count || 10); // 10
console.log(count ?? 10); // 0
```
Why?
- `||` considers all falsy values.
- `??` considers only null and undefined

| Value     | `value || 10` | `value ?? 10` |
|-----------|--------------:|--------------:|
| 0         | 10            | 0             |
| false     | 10            | false         |
| ""        | 10            | ""            |
| null      | 10            | 10            |
| undefined | 10            | 10            |

---
</details>

<details>
  <summary> 7. <b> Ternary operator </b> </summary>

<br/>

The ternary operator is a shorter alternative to a simple `if...else` statement.

Syntax:
```js
condition ? expressionIfTrue : expressionIfFalse;
```

Example
```js
let age = 20;
let result = age >= 18 ? "Adult" : "Minor";

console.log(result); // Adult
```
```js
let isLoggedIn = true;
let message = isLoggedIn ? "Welcome back!" : "Please log in";
console.log(message);
```

---
</details>

<details>
  <summary> 8. <b> Control flow statements </b> </summary>

<br/>

> Control flow determines the order in which statements execute.

For example, imagine a login system:
- If credentials are correct -> Login successful.
- Otherwise -> Show an error.
We use conditional statements for this.

**If statement**
```js
let age = 20;
if (age >= 18) {
    console.log("Eligible to vote");
}
```

**if...else statement**
```js
let number = 7;
if (number % 2 === 0) {
    console.log("Even");
} else {
    console.log("Odd");
}
```

**if...else if...else** <br/>
Used when multiple conditions need to be checked.
```js
let marks = 85;

if (marks >= 90) {
    console.log("Grade A");
} else if (marks >= 75) {
    console.log("Grade B");  // Grade B
} else if (marks >= 50) {
    console.log("Grade C");
} else {
    console.log("Fail");
}
```
JavaScript checks conditions from top to bottom and executes the first matching branch.


**switch statement** <br/>
A switch statement is useful when comparing one expression against multiple possible values.
```js
let day = 2;

switch (day) {
    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    case 3:
        console.log("Wednesday");
        break;

    default:
        console.log("Invalid day");
}
```

What is break? <br/>
break terminates the switch statement.

Without it, execution continues into subsequent cases. This is called fall-through.


---
</details>

<details>
  <summary> 9. <b> Loops in JavaScript </b> </summary>

<br/>

Loops allow us to execute a block of code repeatedly.

There are four common loop structures:
1. `for`
2. `while`
3. `do...while`
4. `for...of and for...in`

**for loop** <br/>
Used when the number of iterations is generally known.
```js
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```
The loop has three parts:
```js
for (initialization; condition; update) {
    // Code
}
```


---
</details>

<details>
  <summary> 4. <b>  </b> </summary>

<br/>


---
</details>
