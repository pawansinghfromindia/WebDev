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

---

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

---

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

---

### Operators and Control Flow

<details>
  <summary> Topics </summary>

- Arithmetic, assignment and comparison operators.
- Logical operators (`&&`, `||`, `!`).
- Ternary operator.
- `if`, `else if`, `else`.
- `switch` statements.
- Loops: `for`, `while`, `do...while`.
- `break` and `continue`.

</details>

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
| A	    | B	    | `A && B` |
|-------|-------|----------|
| true	| true	| true     |
| true	| false	| false    |
| false	| true	| false    |
| false	| false	| false    |

**Logical OR (`||`)**
> Returns true when at least one condition is true.
```js
let isAdmin = false;
let isManager = true;

console.log(isAdmin || isManager); // true
```

Truth table:
| A	    | B	    | `A || B` |
|-------|-------|----------|
| true	| true	| true     |
| true	| false	| true     |
| false	| true	| true     |
| false	| false	| false    |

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

**1. `for` loop** <br/>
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
- Initialization: `let i = 1`
- Condition: `i <= 5`
- Update: `i++`


**2. `while` loop** <br/>
Executes while the condition is true.
```js
let i = 1;
while (i <= 5) {
    console.log(i);
    i++;
}
```

**3. `do...while` loop** <br/>
The important difference is that the code executes at least once, even if the condition is false.
```js
let i = 10;
do {
    console.log(i);
    i++;
} while (i <= 5);
```

Difference between `while` and `do...while`?
- `while` checks the condition before executing.
- `do...while` executes first and checks the condition afterwards.


**4. `for...of` loop** <br/>
Used to iterate over iterable values such as arrays and strings.
```js
let numbers = [10, 20, 30];
for (let num of numbers) {
    console.log(num);
}
```

**5. `for...in` loop** <br/>
Used to iterate over enumerable property keys of an object.
```js
let user = {
    name: "Rahul",
    age: 25
};

for (let key in user) {
    console.log(key, user[key]);
}

// Output:
// name Rahul
// age 25
```

**`for...in` vs `for...of`**
| `for...in`	                | `for...of`                            |
|-----------------------------|---------------------------------------|
| Iterates over property keys | Iterates over values                  |
| Commonly used with objects  | Commonly used with arrays and strings |
| Returns keys	              | Returns values                        |

---
</details>

<details>
  <summary> 10. <b> break and continue </b> </summary>

<br/>

`break` and `continue`, These are loop control statements.

`break`: Terminates the loop completely.
```js
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        break;
    }
    console.log(i);
}
/*
Output:
1
2
*/
```

`continue`: Skips the current iteration and moves to the next iteration.
```js
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }
    console.log(i);
}
/*
Output:
1
2
4
5
*/
```

---
</details>

<details>
  <summary> 11. <b> Question and Key concept </b> </summary>

<br/>


Que: Difference between `++a` and `a++`? <br/>
Ans: Pre/post increment

Que: Difference between `&&` and `||`? <br/>
Ans: Logical operations

Que: What is short-circuit evaluation? <br/>
Ans: Conditional operand evaluation

Que: Difference between `||` and `???` <br/>
Ans: Falsy vs nullish values

Que: Difference between `for...in` and `for...of`? <br/>
Ans: Keys vs values 

Que: Difference between `while` and `do...while`? <br/>
Ans: Entry vs exit controlled loop 

Que: What is fall-through in `switch`? <br/>
Ans: Missing break

Que: Difference between `break` and `continue`?  <br/>
Ans: Termination vs skipping 


---
</details>

<details>
  <summary> 12. <b> Operator and Control flow Quiz </b> </summary>

<br/>

Q1. What is the output?
```js
let a = 5;
console.log(a++);
console.log(++a);
```
- [ ] A. 5 and 6
- [x] B. 5 and 7
- [ ] C. 6 and 7
- [ ] D. 6 and 6

> `a++` prints `5` then increments to `6`.
> `++a` increments to `7` before printing.

Q2. What is the output?
```js
console.log("Hello" && "World");
console.log("" || "JavaScript");
```
- [ ] A. Hello and JavaScript
- [x] B. World and JavaScript
- [ ] C. true and true
- [ ] D. false and JavaScript

> `&&` returns the last truthy operand; `||` returns the first truthy operand.

Q3. What is the output?
```js
console.log(0 || 100);
console.log(0 ?? 100);
```
- [ ] A. 0 and 0
- [ ] B. 100 and 100
- [x] C. 100 and 0
- [ ] D. 0 and 100

> `0` is falsy, so `||` returns `100`. But `0` is not nullish, so `??` returns `0`.

Q4. What is the output?
```js
let x = 10;
if (x > 5) {
 console.log('A');
} else {
 console.log('B');
}
```
- [x] A. A
- [ ] B. B
- [ ] C. undefined
- [ ] D. Error

> `10` is greater than `5`, so the `if` block executes.

Q5. What is the output?
```js
for (let i = 1; i <= 5; i++) {
 if (i === 3) continue;
 console.log(i);
}
```
- [ ] A. 1 2 3 4 5
- [x] B. 1 2 4 5
- [ ] C. 1 2
- [ ] D. 3 4 5

> `continue` skips the iteration when `i` equals `3`.

Q6. What is the output?
```js
let i = 10;
do {
 console.log(i);
 i++;
} while (i < 5);
```
- [ ] A. No output
- [x] B. 10
- [ ] C. 11
- [ ] D. Error

> `do...while` executes its body once before checking the condition.

Q7. What is the output?
```js
let numbers = [10, 20, 30];
for (let value of numbers) {
 console.log(value);
}
```
- [ ] A. 0 1 2
- [x] B. 10 20 30
- [ ] C. undefined
- [ ] D. Error

> `for...of` iterates over array values.

Q8. What is the output?
```js
let user = { name: 'Raj', age: 25 };
for (let key in user) {
 console.log(key);
}
```
- [ ] A. Raj 25
- [x] B. name age
- [ ] C. 0 1
- [ ] D. Error

`for...in` iterates over enumerable property keys.

Q9. What is the output?
```js
let day = 2;
switch(day) {
 case 1: console.log('Mon');
 case 2: console.log('Tue');
 case 3: console.log('Wed');
 default: console.log('Invalid');
}
```
- [ ] A. Tue
- [x] B. Tue Wed Invalid
- [ ] C. Wed Invalid
- [ ] D. Invalid

> There are no `break` statements, so execution falls through from `case 2` to `case 3` and `default`.

Q10. What is the output?
```js
let x = 10;
x += 5;
x *= 2;
console.log(x);
```
- [ ] A. 20
- [ ] B. 25
- [x] C. 30
- [ ] D. 15

> `x` becomes `15` after `+= 5`, then `30` after `*= 2`.

---
</details>

---

### JavaScript Functions

<details>
  <summary> Topics </summary>

Functions are fundamental to JavaScript. 
We'll use them everywhere in ReactJS (components, event handlers, hooks) and NodeJS (API handlers, middleware, callbacks).

Our goal is not just to understand function syntax, but also to understand how functions work internally.

- Function declaration vs function expression.
- Anonymous functions.
- Arrow functions.
- Parameters vs arguments.
- Default parameters.
- Rest parameters.
- Callback functions.
- Higher-order functions.
- Return statement.
- IIFE (Immediately Invoked Function Expression).
These concepts are particularly important for ReactJS development.

</details>

<details>
  <summary> 1. <b> What is a function? </b> </summary>

<br/>

> **A function is a reusable block of code designed to perform a particular task**.

Instead of writing the same code repeatedly, we define a function once and call it whenever required.

Example:
```js
function greet() {
    console.log("Hello, Welcome!");
}

// Function call
greet();  // Hello, Welcome!
greet();  // Hello, Welcome!
```
Here:
- `function` - keyword used to declare a function.
- `greet` - function name.
- `()` - parameter list.
- `{}` - function body.
- `greet()` - `function` invocation (calling the function).

---
</details>

<details>
  <summary> 2. <b> Function declaration </b> </summary>

<br/>

A function declaration defines a named function.

```js
function add(a, b) {
    return a + b;
}

let result = add(10, 20);
console.log(result); // 30
```
Let's understand the important terms:
| Term	        | Meaning                          |
|---------------|----------------------------------|
| `a`, `b`	    | Parameters                       |
| `10`, `20`	  | Arguments                        |
| `return`	    | Sends a value back to the caller |
| `add(10, 20)`	| Function invocation              |


Que: **What is the difference between parameters and arguments?** <br/>
Ans: ***`Parameters` are variables defined in a function declaration***, whereas **`arguments` are actual values passed when calling the function**.


---
</details>

<details>
  <summary> 3. <b> Function expression </b> </summary>

<br/>

A function can also be stored inside a variable.
```js
const add = function(a, b) {
    return a + b;
};

console.log(add(10, 20)); // 30
```
Here, the function is assigned to the variable `add`. <br/>
This is called a **function expression**.

**An anonymous function is a function without its own name**.
```js
const greet = function() {
    console.log("Hello!");
};

greet();
```
The function itself is anonymous, although the variable holding it is named `greet`.

---
</details>

<details>
  <summary> 4. <b> Function declaration vs function expression </b> </summary>

<br/>

| Function declaration	                | Function expression                                                    |
|---------------------------------------|------------------------------------------------------------------------|
| Defined using a function declaration	| Function assigned to a variable                                        |
| Can be called before its declaration	| Can't be called before initialization when declared with `const` or `let`|
| Fully hoisted	                        | Variable declaration is hoisted according to `var`, `let` or `const` rules|
| Usually named	                        | Can be anonymous or named                                              |

Example
```js
// Function declaration
greet();

function greet() {
    console.log("Hello");
}

// Output:
// Hello
```

But
```js
// Function expression
greet();

const greet = function() {
    console.log("Hello");
};

// Output:
// ReferenceError
```
This produces a `ReferenceError` because `greet` is in its **Temporal Dead Zone** when the call is attempted.


---
</details>

<details>
  <summary> 5. <b> Arrow functions (ES6) </b> </summary>

<br/>

Arrow functions were introduced in ES6 (2015). <br/>
They provide a shorter syntax for writing functions.

Traditional function
```js
function add(a, b) {
    return a + b;
}
```
Arrow function
```js
const add = (a, b) => {
    return a + b;
};

console.log(add(10, 20)); // 30
```

**Shorter arrow function syntax** <br/>
When the function contains only one expression, we can omit curly braces and the `return` keyword.

```js
const add = (a, b) => a + b;

console.log(add(10, 20)); // 30
```

```js
const square = n => n * n;

console.log(square(5)); // 25
```

For a function without parameters
```js
const greet = () => "Hello";

console.log(greet()); // Hello
```

**Arrow function vs regular function**

| Regular function	                               | Arrow function                             |
|--------------------------------------------------|--------------------------------------------|
| Has its own `this` depending on how it is called | Inherits `this` lexically                  |
| Has its own `arguments` object	                 | Does not have its own `arguments`          |
| Can be used as a constructor with `new`	         | Cannot be used as a constructor            |
| Supports `prototype` for constructor functions	 | Does not have its own `prototype` property |


Example of lexical `this`
```js
const user = {
    name: "Rahul",

    greet: function() {
        console.log(this.name);
    }
};

user.greet(); // Rahul
```
Now consider an arrow function
```js
const user = {
    name: "Rahul",

    greet: () => {
        console.log(this.name);
    }
};

user.greet(); // Usually undefined in this example
```
Why? <br/>
An arrow function doesn't create its own `this`. It inherits `this` from its surrounding lexical scope.

> Arrow functions are especially useful for callbacks, but don't automatically replace regular methods when you need a method's own `this`.


---
</details>

<details>
  <summary> 6. <b> Return statement </b> </summary>

<br/>

The `return` statement sends a value back from a function and terminates that function's execution.

```js
function multiply(a, b) {
    return a * b;
}

let result = multiply(5, 4);

console.log(result); // 20
```

What happens if we don't write `return`?
```js
function add(a, b) {
    let result = a + b;
}

console.log(add(10, 20)); // undefined
```
Why? <br/>
JavaScript functions return `undefined` by default when no value is explicitly returned.

Another example
```js
function test() {
    return "Hello";

    console.log("World");
}

test();
```
`"World"` is never printed because `return` terminates the function.

---
</details>

<details>
  <summary> 7. <b> Default parameters </b> </summary>

<br/>

Default parameters allow us to assign default values to function parameters.

If the caller doesn't provide an argument, JavaScript uses the default value.

```js
function greet(name = "Guest") {
    console.log(`Hello, ${name}`);
}

greet("Rahul");  // Hello, Rahul
greet();         // Hello, Guest
```

Another example
```js
function calculateTotal(price, quantity = 1) {
    return price * quantity;
}

console.log(calculateTotal(100, 3)); // 300
console.log(calculateTotal(100));    // 100
```

Que: **When are default parameters used?** <br/>
Ans: They are useful when a function should work even if the caller doesn't provide all arguments.

---
</details>

<details>
  <summary> 8. <b> Rest parameters (<code>...args</code>) </b> </summary>

<br/>

Rest parameters allow a function to accept any number of arguments.

We use `...` before the parameter name.

```js
function add(...numbers) {
    let total = 0;

    for (let num of numbers) {
        total += num;
    }

    return total;
}

console.log(add(10, 20));       // 30
console.log(add(10, 20, 30));   // 60
console.log(add(1, 2, 3, 4));   // 10
```
Here, `numbers` becomes an array containing all the remaining arguments.

**Important rules**:
- A function can have only one rest parameter.
- The rest parameter must be the last parameter.
- It collects remaining arguments into an array.

Example
```js
function display(name, ...subjects) {
    console.log(name);
    console.log(subjects);
}

display("Rahul", "JavaScript", "React", "Node");

/*
Output:

Rahul
["JavaScript", "React", "Node"]

*/
```

#### Rest vs Spread operator

Both use `...`, but their purposes are different.

| Rest	                        | Spread                                             |
|-------------------------------|----------------------------------------------------|
| Collects multiple values	    | Expands an iterable or object                      |
| Used in function parameters	  | Used in function calls, arrays and objects         |
| Combines values into an array	| Spreads values into individual elements/properties |

Example of spread
```js
const numbers = [10, 20, 30];

console.log(...numbers);  // 10 20 30
```


---
</details>

<details>
  <summary> 9. <b> Callback functions </b> <code>Very important for ReactJS and NodeJS</code> </summary>

<br/>

> A callback is a function passed as an argument to another function, which can then be invoked by that function.

Let's understand with an example.
```js
function greet(name) {
    console.log("Hello " + name);
}

function processUser(callback) {
    let username = "Rahul";

    callback(username);
}

processUser(greet); // Hello Rahul
```
Explanation:
1. We define the `greet()` function.
2. We pass `greet` as an argument to `processUser()`.
3. `processUser()` receives it through the `callback` parameter.
4. It calls `callback(username)`.
5. The `greet()` function executes.

We can notice the difference:
```js
processUser(greet);   // Pass function reference

processUser(greet()); // Executes greet immediately
```
These are not equivalent.


**Real-world example: `setTimeout()`**
```js
function sayHello() {
    console.log("Hello!");
}

setTimeout(sayHello, 2000);
```
Output appears after approximately 2 seconds: `Hello!`  <br/>
Here, `sayHello` is passed as a callback to `setTimeout()`.


Callback in ReactJS
```js
function App() {
    function handleClick() {
        console.log("Button clicked");
    }

    return (
        <button onClick={handleClick}>
            Click Me
        </button>
    );
}
```
React receives `handleClick` as a callback and invokes it when the button is clicked.

---
</details>

<details>
  <summary> 10. <b> Higher-order functions (HOF) </b> </summary>

<br/>

A higher-order function is a function that does at least one of these:
1. Accepts another function as an argument.
2. Returns another function.

Example 1: Accepting a function.
```js
function calculate(a, b, operation) {
    return operation(a, b);
}

function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

console.log(calculate(10, 5, add));      // 15
console.log(calculate(10, 5, multiply)); // 50
```
Here, `calculate()` is a higher-order function because it accepts another function.

Example 2: Returning a function.
```js
function multiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const double = multiplier(2);

console.log(double(5));  // 10
console.log(double(10)); // 20
```
Here, `multiplier()` returns another function.


#### Built-in higher-order functions

JavaScript arrays provide several higher-order methods.

| Method	    | Purpose                                    |
|-------------|--------------------------------------------|
| `map()`	    | Transform every element                    |
| `filter()`	| Select elements based on a condition       |
| `reduce()`	| Accumulate values into one result          |
| `forEach()`	| Execute a callback for each element        |
| `find()`	  | Find the first matching element            |
| `some()`	  | Check whether at least one element matches |
| `every()`	  | Check whether all elements match           |

Example
```js
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(n => n * 2);

console.log(doubled); // [2, 4, 6, 8, 10]
```

---
</details>

<details>
  <summary> 11. <b> IIFE - Immediately Invoked Function Expression </b> </summary>

<br/>

An IIFE is a function expression that executes immediately after it is defined.

Example
```js
(function() {
    console.log("I execute immediately!");
})();

// Output:
// I execute immediately!
```

Another example with parameters
```js
(function(name) {
    console.log("Hello " + name);
})("Rahul");

// Output:
// Hello Rahul
```

**Why do we use IIFE?** <br/>
Historically, IIFEs were commonly used to:
- Create a private scope.
- Avoid polluting the global namespace.
- Execute initialization code immediately.

Modern JavaScript also provides modules and block scope, so IIFEs are less necessary for these purposes.

---
</details>

<details>
  <summary> 12. <b> Recursion </b> </summary>

<br/>

> **Recursion occurs when a function calls itself**.

Example: Factorial of a number.

Factorial of 5: `5! = 5 x 4 x 3 x 2 x 1 = 120`
```js
function factorial(n) {
    if (n === 0 || n === 1) {
        return 1;
    }

    return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```
How does it work? <br/>
Execution flow: factorial(5)
1. factorial(5) = 5 × factorial(4)
2. factorial(4) = 4 × factorial(3)
3. factorial(3) = 3 × factorial(2)
4. factorial(2) = 2 × factorial(1)
5. factorial(1) = 1 (base case)

120 is Final result after returning through the recursive calls.

> Every recursive function should have a base case to stop recursion. Without it, recursion may continue until a stack overflow occurs.

---
</details>

<details>
  <summary> 13. <b> Question and Answer: Revise all the function types together </b> </summary>

<br/>

| Function type	        | Main characteristic                          |
|-----------------------|----------------------------------------------|
| Function declaration	| Named function declaration                   |
| Function expression	  | Function assigned to a variable              |
| Anonymous function	  | Function without its own name                |
| Arrow function	      | Short syntax, lexical this                   |
| Callback function	    | Passed to another function                   |
| Higher-order function	| Accepts or returns a function                |
| IIFE(Immediately Invoked Function Expression) | Executes immediately |
| Recursive function	  | Calls itself                                 |

Que: **What is the difference between function declaration and function expression?** <br/>
Ans: A function declaration defines a named function directly, whereas a function expression assigns a function to a variable. Function declarations are fully hoisted, while function expressions depend on the variable declaration rules.

Que: **What is an arrow function?** <br/>
Ans: An arrow function is a shorter way of writing functions introduced in ES6. It also inherits this from its surrounding lexical scope.

Que: **What is a callback function?** <br/>
Ans: A callback is a function passed as an argument to another function, which can invoke it when required.

Que: **What is a higher-order function?** <br/>
Ans: A function that accepts another function as an argument or returns another function.

Que: **What is the difference between `return` and `console.log()`?** <br/>
- `return` sends a value back to the caller.
- `console.log()` displays a value in the console.
- `console.log()` does not automatically return the displayed value.

Que: **What is an IIFE?** <br/>
Ans: An Immediately Invoked Function Expression is a function expression that executes immediately after being defined.

Que: **Can arrow functions be used as constructors?** <br/>
Ans: No! Arrow functions cannot be called with the new operator because they don't have their own constructor behavior.

---
</details>

<details>
  <summary> 14. <b> Coding exercises </b> </summary>

<br/>

Problem 1: Find the largest of three numbers.
```js
function findLargest(a, b, c) {
    if (a >= b && a >= c) {
        return a;
    } else if (b >= a && b >= c) {
        return b;
    } else {
        return c;
    }
}

console.log(findLargest(10, 25, 15)); // 25
```

Problem 2: Calculate the sum of an array using a callback.
```js
function calculateSum(numbers, callback) {
    let sum = 0;
    for (let number of numbers) {
        sum += number;
    }

    callback(sum);
}

calculateSum([10, 20, 30], function(result) {
    console.log(result);
});
```

Problem 3: Create a reusable multiplier using a higher-order function.
```js
function createMultiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const triple = createMultiplier(3);

console.log(triple(5));  // 15
console.log(triple(10)); // 30
```
Notice how the returned function remembers the `factor` value. This behavior is related to **closures**.


---
</details>

<details>
  <summary> 15. <b> Functions Quiz </b> </summary>

<br/>

Q1. What will be the output?
```js
function greet() {
  return 'Hello';
}
console.log(greet());
```
- [ ] A. undefined
- [x] B. Hello
- [ ] C. Error
- [ ] D. null

> The function returns the string `Hello`.

Q2. What will be the output?
```js
function add(a, b) {
  return a + b;
}
console.log(add(5));
```
- [ ] A. 5
- [x] B. undefined
- [ ] C. NaN
- [ ] D. Error

> `b` is undefined, so `5 + undefined` produces `NaN`.

Q3. What will happen?
```js
greet();
const greet = function() {
  console.log('Hello');
};
```
- [ ] A. Hello
- [ ] B. undefined
- [x] C. ReferenceError
- [ ] D. TypeError

> `greet` is declared with `const` and is in its TDZ when the call is attempted.

Q4. What will be the output?
```js
const square = n => n * n;
console.log(square(4));
```
- [ ] A. 8
- [x] B. 16
- [ ] C. 4
- [ ] D. undefined

> The arrow function returns `4 multiplied by 4`.

Q5. What is the output?
```js
function add(a, b = 10) {
  return a + b;
}
console.log(add(5));
```
- [ ] A. 5
- [ ] B. 10
- [x] C. 15
- [ ] D. undefined

> Since `b` is omitted, its default value `10` is used.

Q6. What will be the output?
```js
function show(...values) {
  console.log(values.length);
}
show(10, 20, 30, 40);
```
- [ ] A. 3
- [x] B. 4
- [ ] C. 1
- [ ] D. undefined

> The rest parameter collects all four arguments into an array.

Q7. What will be the output?
```js
function process(callback) {
  callback();
}
process(() => console.log('Done'));
```
- [ ] A. Error
- [ ] B. undefined
- [x] C. Done
- [ ] D. callback

> The arrow function is passed as a callback and invoked inside process.

Q8. Which statement correctly describes a higher-order function?
- [ ] A. A function that only returns numbers
- [x] B. A function that accepts or returns another function
- [ ] C. A function that cannot accept arguments
- [ ] D. A function that calls itself

> Higher-order functions accept functions as `arguments` or `return` functions.

Q9. What will be the output?
```js
(function() {
  console.log('Start');
})();
```
- [ ] A. Nothing
- [x] B. Start
- [ ] C. undefined
- [ ] D. Error

> The IIFE executes immediately after its definition.

Q10. What will be the output?
```js
function test() {
  console.log('A');
  return 'B';
  console.log('C');
}
console.log(test());
```
- [ ] A. A, B, C
- [ ] B. A, C, B
- [x] C. A, B
- [ ] D. B, C

> `A` is printed inside the function, return sends `B` to the caller, and `C` is unreachable.

---
</details>

---

### Arrays and Array Methods

<details>
  <summary> 1. <b> What is an Array? </b> </summary>

<br/>

> An array is a data structure used to store multiple values in a single variable.


Without an array
```js
let student1 = "Rahul";
let student2 = "Priya";
let student3 = "Amit";
```
Using an array
```js
let students = ["Rahul", "Priya", "Amit"];
```

We can store different data types in the same JavaScript array:
```js
let data = ["Rahul", 25, true, null];
```

**JavaScript arrays are zero-indexed, meaning the first element has index `0`**

---
</details>

<details>
  <summary> 2. <b> Creating and Accessing Arrays </b> </summary>

<br/>

```js
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits[0]); // Apple
console.log(fruits[1]); // Banana
console.log(fruits[2]); // Mango

console.log(fruits.length); // 3
```

Updating an element:
```js
fruits[1] = "Orange";

console.log(fruits);
// ["Apple", "Orange", "Mango"]
```

Adding an element at a particular index:
```js
fruits[3] = "Grapes";
```

**We can also create arrays using the `Array` constructor, but array literals (`[]`) are generally preferred.**

---
</details>

<details>
  <summary> 3. <b> Basic Array Methods </b> </summary>

<br/>

**Add and remove elements**

| Method	    | Purpose	                      | Modifies original array? |
|-------------|-------------------------------|--------------------------|
| `push()`	  | Adds element at the end	      | Yes                      |
| `pop()`	    | Removes last element	        | Yes                      |
| `unshift()` | Adds element at the beginning | Yes                      |
| `shift()`	  | Removes first element	        | Yes                      |

Example
```js
let numbers = [10, 20, 30];

numbers.push(40);
console.log(numbers); // [10, 20, 30, 40]

numbers.pop();
console.log(numbers); // [10, 20, 30]

numbers.unshift(5);
console.log(numbers); // [5, 10, 20, 30]

numbers.shift();
console.log(numbers); // [10, 20, 30]
```
Remember:
- `push()` and `unshift()` return the new array length.
- `pop()` and `shift()` return the removed element.

---
</details>

<details>
  <summary> 4. <b> Iterating Through Arrays </b> </summary>

There are several ways to access array elements.

**Traditional `for` loop**
```js
let numbers = [10, 20, 30];

for (let i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}
```

**`for...of` loop** <br/>
Useful when you need the values directly.
```js
let numbers = [10, 20, 30];

for (let num of numbers) {
    console.log(num);
```

**`forEach()`** <br/>
Executes a callback function for every array element.
```js
let numbers = [10, 20, 30];

numbers.forEach(function(num) {
    console.log(num);
});
```
Using an arrow function
```js
let numbers = [10, 20, 30];

numbers.forEach(num => console.log(num));
```

`forEach()` does not create or return a new array.
```js
let result = numbers.forEach(num => num * 2);

console.log(result); // undefined
```


---
</details>

<details>
  <summary> 5. <b> Imp Array Methods: <code>  map(), filter(), reduce() </code> </b> </summary>

<br/>

These three methods are particularly important for JavaScript, ReactJS, and full-stack.

**`map()`** <br/>
Purpose: Creates a new array by transforming every element of the original array.

Example: Multiply every number by 2.
```js
let numbers = [1, 2, 3, 4];

let result = numbers.map(num => num * 2);

console.log(result);  // [2, 4, 6, 8]
console.log(numbers); // [1, 2, 3, 4]
```
Step-by-step execution:
| Original value | Operation | New value |
|----------------|-----------|-----------|
| 1	             | 1 × 2	   | 2         |
| 2	             | 2 × 2	   | 4         |
| 3	             | 3 × 2	   | 6         |
| 4	             | 4 × 2	   | 8         |

Real-world example: <br/>
Suppose we have employee records and want to extract employee names.
```js
let employees = [
    { id: 1, name: "Rahul", salary: 30000 },
    { id: 2, name: "Priya", salary: 40000 },
    { id: 3, name: "Amit", salary: 50000 }
];

let names = employees.map(emp => emp.name);

console.log(names); // ["Rahul", "Priya", "Amit"]
```

**`filter()`** <br/>
Purpose: Creates a new array containing only the elements that satisfy a condition.

Example: Get numbers greater than 20.
```js
let numbers = [10, 20, 30, 40, 50];

let result = numbers.filter(num => num > 20);

console.log(result); // [30, 40, 50]
```

Real-world example: Find employees whose salary is greater than 35,000.
```js
let highSalaryEmployees = employees.filter(
    emp => emp.salary > 35000
);

console.log(highSalaryEmployees);
```

**`reduce()`** <br/>
Purpose: Processes array elements and combines them into a single accumulated result.

Example: Calculate the sum of all numbers.
```js
let numbers = [10, 20, 30, 40];

let total = numbers.reduce((sum, num) => {
    return sum + num;
}, 0);

console.log(total); // 100
```
How does it work? <br/>
| Iteration	| Accumulator (sum)	| Current value (num)	| Result |
|-----------|-------------------|---------------------|--------|
| Initial	  | 0	                | —                	  | 0      |
| 1	        | 0	                | 10	                | 10     |
| 2	        | 10	              | 20	                | 30     |
| 3	        | 30	              | 30	                | 60     |
| 4	        | 60	              | 40	                | 100    |

The `0` at the end is the initial accumulator value.

Real-world example: Shopping cart total
```js
let cart = [
    { product: "Laptop", price: 50000 },
    { product: "Mouse", price: 1000 },
    { product: "Keyboard", price: 2000 }
];

let totalPrice = cart.reduce(
    (total, item) => total + item.price,
    0
);

console.log(totalPrice); // 53000
```

---
</details>

<details>
  <summary> 6. <b> <code> map() </code> vs <code> filter() </code> vs <code> reduce() </code> </b> </summary>

<br/>

| Feature	        | `map()`	            | `filter()`	           | `reduce()`                     |
|-----------------|---------------------|------------------------|--------------------------------|
| Purpose	        | Transform elements	| Select elements	       | Accumulate values              |
| Return	        | New array	          | New array	             | Accumulated result             |
| Callback result	| Mapped value	      | Truthy/falsy condition | Updated accumulator            |
| Original array	| Unchanged	          | Unchanged	             | Unchanged by the method itself |

Simple rule:
- `map()`  -> Transform
- `filter()` -> Select
- `reduce()` -> Combine

---
</details>

<details>
  <summary> 7. <b> Other Array Methods  </b> </summary>

<br/>

**`find()` and `findIndex()`** 

`find()` returns the first matching element.
```js
let numbers = [10, 20, 30, 40];

let result = numbers.find(num => num > 20);
console.log(result); // 30
```

`findIndex()` returns the index of the first matching element.
```js
let numbers = [10, 20, 30, 40];

let index = numbers.findIndex(num => num > 20);
console.log(index); // 2
```

If no matching element exists:
- `find()` returns undefined.
- `findIndex()` returns -1.

**`some()` and `every()`**

`some()` checks whether _at least one element satisfies a condition_.
```js
let numbers = [10, 20, 30];

console.log(numbers.some(num => num > 25));   // true
```

`every()` checks whether _all elements satisfy a condition_.
```js
console.log(numbers.every(num => num > 5));  // true
```

**`includes()`** <br/>
Checks whether an array contains a particular value.
```js
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.includes("Banana")); // true
console.log(fruits.includes("Orange")); // false
```

---
</details>

<details>
  <summary> 8. <b> <code> slice() </code> vs  <code> splice() </code> </b> </summary>

<br/>

**`slice()`** - extracts elements without modifying the original array.
```js
let numbers = [10, 20, 30, 40, 50];

let result = numbers.slice(1, 4);

console.log(result);  // [20, 30, 40]
console.log(numbers); // [10, 20, 30, 40, 50]
```
The ending index is excluded.

**`splice()` - adds, removes, or replaces elements and modifies the original array**.

Syntax:
```js
array.splice(startIndex, deleteCount, item1, item2);
```

```js
let numbers = [10, 20, 30, 40, 50];

let removed = numbers.splice(1, 2);

console.log(removed); // [20, 30]
console.log(numbers); // [10, 40, 50]
```

| Feature	           | `slice()`	      | `splice()`                 |
|--------------------|------------------|----------------------------|
| Modifies original? | No	              | Yes                        |
| Main purpose	     | Extract elements	| Add/remove/replace         |
| Returns	           | Extracted array	| Array of removed elements  |


---
</details>

<details>
  <summary> 9. <b> Sorting Arrays </b> </summary>

<br/>

JavaScript's `sort()` method sorts elements as strings by default.
```js
let numbers = [10, 5, 100, 25];
numbers.sort();
console.log(numbers);  // [10, 100, 25, 5]
```
Why? Because default sorting compares string representations.

For numerical ascending order:
```js
let numbers = [10, 5, 100, 25];
numbers.sort((a, b) => a - b);
console.log(numbers); // [5, 10, 25, 100]
```

For numerical descending order:
```js
let numbers = [10, 5, 100, 25];
numbers.sort((a, b) => b - a);

console.log(numbers); // [100, 25, 10, 5]
```

> Note: **`sort()` modifies the original array**.

---
</details>

<details>
  <summary> 10. <b> Concept for ReactJS: Mutating vs Non-mutating Methods </b> </summary>

<br/>

React developers frequently work with arrays in component state.

For example:
```js
let numbers = [10, 20, 30];

// Mutates the original array
numbers.push(40);

// Creates a new array
let updatedNumbers = [...numbers, 50];
```

In React, we generally create a new array when updating state:
```js
setNumbers(previousNumbers => [
    ...previousNumbers,
    40
]);
```
Why? <br/> 
React uses state updates and reference comparisons to determine when to re-render. Creating a new array reference helps React detect the update correctly.


| Mutating	  | Non-mutating alternative |
|-------------|--------------------------|
| `push()`	  | `[...arr, value]`        |
| `splice()`  | `filter()` or `slice()`  |
| `sort()`	  | `[...arr].sort()`        |
| `reverse()` | `[...arr].reverse()`     |

---
</details>

<details>
  <summary> 11. <b> Questions and Answers </b> </summary>

<br/>

Que 1. What is the difference between `map()` and `forEach()`? <br/>
Ans: `map()` returns a new array containing transformed values, whereas `forEach()` executes a callback for each element and returns `undefined`.


Q2. Can `map()` return objects? <br>
Ans: Yes!
```js
let numbers = [1, 2, 3];

let result = numbers.map(num => ({
    value: num
}));
```

Q3. Does `filter()` modify the original array? <br/>
Ans: No. It returns a new array.

Q4. What happens if `reduce()` is used without an initial value? <br/>
Ans: The first array element becomes the initial accumulator, and reduction starts from the second element. 
An empty array without an initial value throws a `TypeError`.


Q5. Which method checks whether at least one element satisfies a condition? <br/>
Ans: `some()`

Q6. Which method returns the first matching element? <br/>
Ans: `find()`

---
</details>


<details>
  <summary> 12. <b> Coding Practice </b> </summary>

<br/>

Exercise 1: Transform an array
```js
// Given
let numbers = [2, 4, 6, 8];
// Create a new array containing the squares of all numbers using map()
// Expected output: [4, 16, 36, 64]

// Question: Given an array, create a new array containing the square of every number.
let numbers = [2, 4, 6, 8];
let squares = numbers.map(num => num * num);
console.log(squares);  // [4, 16, 36, 64]
```
How it works:
1. `map()` visits every element in the array.
2. The callback receives the current number.
3. `num * num` calculates its square.
4. `map()` collects the returned values into a new array.

> `map()` does not modify the original array. It returns a new array.


Exercise 2: Filter employees
```js
// Given:
let employees = [
    { name: "Rahul", salary: 25000 },
    { name: "Priya", salary: 45000 },
    { name: "Amit", salary: 35000 },
    { name: "Neha", salary: 55000 }
];
// Use filter() to find employees earning more than 35,000.

// Question: Find employees earning more than ₹35,000.

let employees = [
    { name: "Rahul", salary: 25000 },
    { name: "Priya", salary: 45000 },
    { name: "Amit", salary: 35000 },
    { name: "Neha", salary: 55000 }
];

let highSalaryEmployees = employees.filter(
    emp => emp.salary > 35000
);

console.log(highSalaryEmployees);
/*
Output:
[
    { name: "Priya", salary: 45000 },
    { name: "Neha", salary: 55000 }
]
*/
```
How it works:
1. `filter()` checks every employee.
2. `emp.salary > 35000` evaluates to either `true` or `false`.
3. If `true`, the employee is included in the new array.
4. If `false`, the employee is excluded.

> `filter()` returns a new array containing elements that satisfy the condition.


Exercise 3: Calculate total
```js
// Given:
let prices = [100, 200, 300, 400];
// Use reduce() to calculate the total price.
// Expected output: 1000

// Question: Calculate the sum of all prices.

let prices = [100, 200, 300, 400];
let total = prices.reduce((sum, price) => {
    return sum + price;
}, 0);

console.log(total); // 1000
```
Syntax of `reduce()`
```js
prices.reduce((sum, price) => sum + price, 0);
```
- `sum`: Accumulator that stores the running total.
- `price`: Current array element.
- `sum + price`: New accumulator value.
- `0`: Initial accumulator value.
> `reduce()` can transform an array into a single value, such as a number, object, or even another array.

Given an array, you have to sum of the square of the odd number elements in the array.
```js
let numbers = [1, 2, 3, 4, 5];

let result = numbers
    .filter(num => num % 2 !== 0)
    .map(num => num * num)
    .reduce((sum, num) => sum + num, 0);

console.log(result); // 35
```
- `filter()` -> Select odd numbers.
- `map()` -> Square those numbers.
- `reduce()` -> Add all squared numbers.

---
</details>


<details>
  <summary> 13. <b>JavaScript Arrays Quiz </b> </summary>

<br/>

Q1. What will be the output?
```js
let arr = [1, 2, 3];
let result = arr.map(x => x * 2);
console.log(result);
```
- [ ] A. `[1, 2, 3]`
- [x] B. `[2, 4, 6]`
- [ ] C. `[1, 4, 9]`
- [ ] D. `undefined`

> Correct B. `[2, 4, 6]`, `map()` transforms every element and returns a new array.

Q2. Which method returns `undefined`?
- [ ] A. `map()`
- [ ] B. `filter()`
- [x] C. `forEach()`
- [ ] D. `reduce()`

> Correct C. `forEach()`, `forEach()` executes the callback but does not return a new array.


Q3. What is the output?
```js
let arr = [10, 20, 30, 40];
console.log(arr.slice(1, 3));
```
- [ ] A. `[10, 20]`
- [x] B. `[20, 30]`
- [ ] C. `[20, 30, 40]`
- [ ] D. `[10, 20, 30]`

> Correct B. `[20, 30]`, `slice(1, 3)` starts at index `1` and excludes index `3`.


Q4. Which method modifies the original array?
- [ ] A. `map()`
- [ ] B. `filter()`
- [ ] C. `slice()`
- [x] D. `splice()`

> `splice()` modifies the original array by adding, removing, or replacing elements.

Q5. What will be the output?
```js
let arr = [10, 20, 30];
console.log(arr.find(x => x > 15));
```
- [ ] A. 10
- [x] B. 20
- [ ] C. 30
- [ ] D. undefined

> Correct B. 20, `find()` returns the first element satisfying the condition, which is 20.

Q6. What will be the output?
```js
let arr = [1, 2, 3];
console.log(arr.some(x => x > 2));
```
- [x] A. true
- [ ] B. false
- [ ] C. undefined
- [ ] D. 3

> Correct A. `true`, `some()` returns true when at least one element satisfies the condition.

Q7. What will be the output?
```js
let arr = [1, 2, 3];
console.log(arr.every(x => x > 0));
```
- [x] A. true
- [ ] B. false
- [ ] C. 1
- [ ] D. undefined

> Correct A. `true`, All three elements are greater than zero, so `every()` returns true.


Q8. What will be the output?
```js
let arr = [10, 20, 30];
let result = arr.reduce((sum, n) => sum + n, 0);
console.log(result);
```
- [ ] A. 30
- [ ] B. 50
- [x] C. 60
- [ ] D. undefined

> Correct C. 60,  `reduce()` accumulates `10 + 20 + 30`, producing `60`.

Q9. How do you sort numbers in ascending order?
- [ ] A. `arr.sort()`
- [x] B. `arr.sort((a, b) => a - b)`
- [ ] C. `arr.sort((a, b) => b - a)`
- [ ] D. `arr.filter()`

> Correct B. `arr.sort((a, b) => a - b)`, The comparator `a - b` sorts numeric values in ascending order.

Q10. What does `push()` return?
```js
let arr = [1, 2];
let result = arr.push(3);
console.log(result);
```
- [ ] A. [1, 2, 3]
- [ ] B. 3
- [ ] C. 2
- [ ] D. undefined

> Correct answer: B. 3, `push()` returns the new length of the array, which is 3.

---
</details>

---

### JavaScript Objects and Object Methods.

<details>
  <summary> Contents </summary>

Objects are one of the most important concepts in JavaScript. They are used extensively in ReactJS, NodeJS, API development, and real-world applications.

For example, when an application stores employee information, product details, or user profiles, objects are commonly used.
  
</details>

<details>
  <summary> 1. <b> What is an Object? </b> </summary>

> An object is ***a collection of properties stored as key-value pairs***.

Example:
```js
let employee = {
    name: "Rahul",
    age: 25,
    salary: 40000,
    department: "IT"
};
```
Here:
- `name`, `age`, `salary`, and `department` are keys (property names).
- `"Rahul"`, `25`, `40000`, and `"IT"` are values.

**Object structure**

| employee     |           |
|--------------|-----------|
| **keys**     | **values**|
| `name`       | `"Rahul"` |
| `age`        | `25`      |
| `salary`     | `40000`   |
| `department` | `"IT"`    |

Note: **Unlike `arrays`, `objects` use keys to access their values rather than numerical indexes.**

---
</details>

<details>
  <summary> 2. <b> Accessing Object Properties </b> </summary>

<br/>

There are two main ways to access properties.

**1. Dot(`.`) notation**
```js
let employee = {
    name: "Rahul",
    age: 25
};

console.log(employee.name); // Rahul
console.log(employee.age);  // 25
```

**2. Bracket(`[]`) notation**
```js
let employee = {
    name: "Rahul",
    age: 25
};

console.log(employee["name"]); // Rahul
console.log(employee["age"]);  // 25
```
When should you use bracket notation? <br/>
When the property name is stored in a variable or contains spaces or special characters.
```js
let property = "name";

console.log(employee[property]); // Rahul
```

**Important difference**:
```js
console.log(employee.property);  // undefined
console.log(employee[property]); // Rahul
```
The first statement looks for a property literally named `property`. <br/>
The second uses the variable's value, `"name"`.

---
</details>

<details>
  <summary> 3. <b> Adding, Updating and Deleting Properties </b> </summary>

<br/>

**Adding a property**
```js
let employee = {
    name: "Rahul",
    age: 25
};

employee.salary = 40000;

console.log(employee);
```

**Updating a property**
```js
let employee = {
    name: "Rahul",
    age: 25
};

employee.age = 26;

console.log(employee);
```

**Deleting a property**
```js
let employee = {
    name: "Rahul",
    age: 25
};

delete employee.age;

console.log(employee);
```
The `delete` operator removes a property from an object.

---
</details>

<details>
  <summary> 4. <b> Nested Objects </b> </summary>

> An object can contain another object as its property value.

```js
let employee = {
    name: "Rahul",
    age: 25,
    address: {
        city: "Mumbai",
        state: "Maharashtra",
        country: "India"
    }
};
```

Access nested properties
```js
console.log(employee.address.city); // Mumbai
console.log(employee.address.state); // Maharashtra

// We can also use bracket notation:
console.log(employee["address"]["city"]); // Mumbai
console.log(employee["address"]["state"]); // Maharashtra
```

---
</details>

<details>
  <summary> 5. <b> Objects Containing Arrays </b> </summary>

<br/>

Objects can contain arrays, and arrays can contain objects.

This is extremely common when working with API responses.

```js
let company = {
    name: "ABC Technologies",
    employees: [
        { id: 1, name: "Rahul" },
        { id: 2, name: "Priya" },
        { id: 3, name: "Amit" }
    ]
};
```

Access the second employee:
```js
let company = {
    name: "ABC Technologies",
    employees: [
        { id: 1, name: "Rahul" },
        { id: 2, name: "Priya" },
        { id: 3, name: "Amit" }
    ]
};

console.log(company.employees[1].name); // Priya
```

Loop through employees:
```js
let company = {
    name: "ABC Technologies",
    employees: [
        { id: 1, name: "Rahul" },
        { id: 2, name: "Priya" },
        { id: 3, name: "Amit" }
    ]
};

company.employees.forEach(emp => {
    console.log(emp.name);
});
```

---
</details>


<details>
  <summary> 6. <b> Object Methods </b> </summary>

> An object can also contain functions. When a function is stored as an object property, it is commonly called a **method**.

```js
let person = {
    name: "Rahul",
    greet: function() {
        console.log("Hello!");
    }
};

person.greet(); // Hello!
```

Modern shorthand syntax:
```js
let person = {
    name: "Rahul",

    greet() {
        console.log("Hello, " + this.name);
    }
};

person.greet(); // Hello, Rahul
```

What is `this`? <br/>
In a regular method call such as `person.greet()`, this refers to the object before the dot(`.`) - here, `person`.

```js
let person = {
    name: "Rahul",

    greet() {
        return `Hello, ${this.name}`;
    }
};

console.log(person.greet());  // Hello, Rahul
```

Arrow functions do not have their own `this`. They inherit it lexically from the surrounding scope.
```js
let person = {
    name: "Rahul",

    greet: () => {
        console.log(this.name);
    }
};
```
This arrow function does not get `this` from `person`. Avoid using arrow functions as object methods when you need the object's `this`.

---
</details>


<details>
  <summary> 7. <b> Imp Object Methods: <code> Object.keys() </code>, <code> Object.values() </code>, <code> Object.entries() </code> </b> </summary>

<br/>

JavaScript provides built-in methods to work with objects.

**`Object.keys()`** 
> Returns an array containing the object's property names.
```js
let employee = {
    name: "Rahul",
    age: 25,
    salary: 40000
};

console.log(Object.keys(employee));
// Output: ["name", "age", "salary"]
```

**`Object.values()`**
> Returns an array containing the object's property values.
```js
let employee = {
    name: "Rahul",
    age: 25,
    salary: 40000
};

console.log(Object.values(employee));
// Output: ["Rahul", 25, 40000]
```

**`Object.entries()`**
> Returns an array of key-value pairs.
```js
let employee = {
    name: "Rahul",
    age: 25,
    salary: 40000
};

console.log(Object.entries(employee));
/*
Output:
[
    ["name", "Rahul"],
    ["age", 25],
    ["salary", 40000]
]
*/
```
Comparison:
| Method	           | Returns                  |
|--------------------|--------------------------|
| `Object.keys()`	   | Array of keys            |
|`Object.values()`	 | Array of values          |
| `Object.entries()` | Array of key-value pairs |


**`Object.assign()`**
> Copies enumerable own properties from one or more source objects into a target object.
```js
let employee = {
    name: "Rahul"
};

let details = {
    age: 25,
    salary: 40000
};

let result = Object.assign({}, employee, details);

console.log(result);
/*
Output:
{
    name: "Rahul",
    age: 25,
    salary: 40000
}
*/
```

**`Object.freeze()`**
> Prevents adding, deleting, or changing an object's existing properties through ordinary assignment.
```js
let user = {
    name: "Rahul",
    age: 25
};

Object.freeze(user);

user.age = 30;
user.city = "Pune";

console.log(user);
/*
Output:
{
    name: "Rahul",
    age: 25
}
*/
```
> `Object.freeze()` is shallow. Nested objects are not automatically frozen.

**`Object.seal()`**
> Prevents adding or deleting properties, but allows existing writable properties to be updated.
```js
let user = {
    name: "Rahul",
    age: 25
};

Object.seal(user);

user.age = 30;       // Allowed
user.city = "Pune"; // Not allowed
delete user.name;    // Not allowed

console.log(user);
```

**`freeze()` vs `seal()`**
| Feature	                   | `freeze()` |	`seal()`         |
| Add properties	           | No	        | No               |
| Delete properties	         | No	        | No               |
| Modify existing properties | No	        | Yes, if writable |
| Extensible	               | No	        | No               |


---
</details>


<details>
  <summary> 8. <b> Object Destructuring </b> </summary>

> Destructuring ***allows you to extract properties from objects into variables***.

Without destructuring:
```js
let employee = {
    name: "Rahul",
    age: 25,
    salary: 40000
};

let name = employee.name;
let age = employee.age;
```

With destructuring:
```js
let employee = {
    name: "Rahul",
    age: 25,
    salary: 40000
};

let { name, age } = employee;

console.log(name); // Rahul
console.log(age);  // 25
```

Renaming variables:
```js
let { name: employeeName } = employee;

console.log(employeeName); // Rahul
```

Default values:
```js
let { city = "Pune" } = employee;

console.log(city); // Pune
```

Destructuring is widely used in React:
```js
function Employee({ name, salary }) {
    return `${name} earns ${salary}`;
}
```
Here, `name` and `salary` are extracted from the function's object argument.

---
</details>


<details>
  <summary> 9. <b> Spread Operator<code>...</code> with Objects </b> </summary>

> The spread operator (`...`) copies enumerable own properties into a new object.
```js
let employee = {
    name: "Rahul",
    age: 25
};

let updatedEmployee = {
    ...employee,
    salary: 40000
};

console.log(updatedEmployee);

/*
Output:
{
    name: "Rahul",
    age: 25,
    salary: 40000
}
*/
```

Updating an existing property:
```js
let updatedEmployee = {
    ...employee,
    age: 26
};
```
The later property value wins when keys are duplicated.

Imp Note: **Spread(`...`) creates a shallow copy, not a deep copy**.


---
</details>


<details>
  <summary> 10. <b> Shallow Copy vs Deep Copy </b> </summary>

<br/>

**Shallow copy** 
> A shallow copy duplicates only the top-level structure; nested objects remain shared.

<img width="497" height="227" alt="image" src="https://github.com/user-attachments/assets/6a051045-3876-464a-a560-2bb483e3bb7c" />


```js
let original = {
    name: "Rahul",
    address: {
        city: "Patna"
    }
};

let copy = { ...original };

copy.name = "Priya";
copy.address.city = "Delhi";

console.log(original.name);          // Rahul
console.log(original.address.city);  // Delhi
```
Why did the original city change? <br/>
Because the nested `address` object is shared between `original` and `copy`.


**Deep copy**
> A deep copy duplicates nested objects as well.

For suitable data containing only structured-clone-supported values:
```js
let original = {
    name: "Rahul",
    address: {
        city: "Patna"
    }
};

let copy = structuredClone(original);

copy.address.city = "Delhi";

console.log(original.address.city); // Patna
console.log(copy.address.city);     // Delhi
```
`structuredClone()` supports many built-in types, but it cannot clone every JavaScript value, such as functions.

---
</details>


<details>
  <summary> 11. <b> Questions and Answers </b> </summary>

<br/>

Q1. What is the difference between an array and an object? <br/>
Ans: An array stores ordered elements accessed primarily through numerical indexes. <br/>
An object stores properties as key-value pairs accessed through property names.

Q2. How can you check whether a property exists in an object? <br/>
Ans: Using the `in` operator:
```js
console.log("name" in employee);
```
using `Object.hasOwn()`:
```js
Object.hasOwn(employee, "name");
```

The difference is that `in` also checks the prototype chain, whereas `Object.hasOwn()` checks only the object's own properties.

Q3. What is the difference between `Object.freeze()` and `Object.seal()`? <br/>
Ans: `freeze()` prevents adding, deleting, and modifying existing properties. <br/>
`seal()` prevents adding and deleting properties but allows modifying existing writable properties.

Q4. What is object destructuring? <br/>
Ans: It is a syntax for extracting properties from an object and assigning them to variables.


Q5. What is the difference between shallow and deep copy? <br/>
Ans: A shallow copy duplicates only the top-level structure; nested objects remain shared.
A deep copy duplicates nested structures as well.

---
</details>


<details>
  <summary> 12. <b> Coding Practice </b> </summary>

<br/>

Exercise 1: Extract object properties
```js
// Given:
let student = {
    name: "Amit",
    age: 22,
    course: "Computer Science"
};


// Expected output: Amit Computer Science
```
Use object destructuring to extract name and course into separate variables and print them.

Question: Extract name and course from the student object.
```js
let student = {
    name: "Amit",
    age: 22,
    course: "Computer Science"
};

let { name, course } = student;

console.log(name);
console.log(course);

/*
Amit
Computer Science
*/
```
`let { name, course } = student;`
- `name` receives `student.name`.
- `course` receives `student.course`.
- We don't need to write `student.name` and `student.course` separately.

> Object destructuring extracts properties into variables using their property names.

Exercise 2: Calculate total employee salary
```js
// Given:
let employees = [
    { name: "Rahul", salary: 30000 },
    { name: "Priya", salary: 40000 },
    { name: "Amit", salary: 50000 }
];

// Expected output: 120000

```
Use `reduce()` to calculate the total salary.

Question: Calculate the total salary of all employees.
```js
let employees = [
    { name: "Rahul", salary: 30000 },
    { name: "Priya", salary: 40000 },
    { name: "Amit", salary: 50000 }
];

let totalSalary = employees.reduce((total, emp) => {
    return total + emp.salary;
}, 0);

console.log(totalSalary);  // 120000
```
- `total` is the accumulator.
- `emp` represents the current employee object.
- `emp.salary` accesses the employee's salary.
- `0` is the initial accumulator value.

> `reduce()` can calculate totals from arrays of objects, not just arrays of numbers.

Exercise 3: Update an object without modifying the original
```js
// Given:
let user = {
    name: "Rahul",
    age: 25,
    city: "Patna"
};

/*
Print both objects.

Expected output:
// Original
{ name: "Rahul", age: 25, city: "Patna" }

// Updated
{ name: "Rahul", age: 26, city: "Patna", country: "India" }
*/
```
Create a new object using the spread operator, change the age to 26, and add a new property country: "India".

Question: Create a new object, update age to 26, and add a country property without modifying the original.
```js
let user = {
    name: "Rahul",
    age: 25,
    city: "Patna"
};

let updatedUser = {
    ...user,
    age: 26,
    country: "India"
};

console.log("Original:", user);
console.log("Updated:", updatedUser);

/*
Original: {
    name: "Rahul",
    age: 25,
    city: "Patna"
}

Updated: {
    name: "Rahul",
    age: 26,
    city: "Patna",
    country: "India"
}
*/
```
How does it work?
1. `...user` copies the existing properties into a new object.
2. `age: 26` overrides the copied age.
3. `country: "India"` adds a new property.
4. The original object remains unchanged.

> This is called an immutable update pattern. It is widely used in React when updating state.


| Concept	               | Method / Syntax |
|------------------------|-----------------|
| Extract properties	   | Destructuring   |
| Calculate total salary | `reduce()`      |
| Copy and update object | Spread operator |

Remember:
- Shallow copy: nested objects remain shared.
- Deep copy: nested objects are copied independently.
```js
let user = {
    name: "Rahul",
    address: {
        city: "Patna"
    }
};

let updatedUser = { ...user };
updatedUser.address.city = "Delhi";
console.log(user.address.city);   // Delhi

// -----------------------------------------

let updatedUser = {
    ...user,
    address: {
        ...user.address,
        city: "Delhi"
    }
};

console.log(user.address.city);        // Patna
console.log(updatedUser.address.city); // Delhi
```

---
</details>


<details>
  <summary> 13. <b> JavaScript - Objects Quiz </b> </summary>

<br/>

Q1. How do you access the city property of this object?
```js
let user = { city: "Patna" };
```
- [x] A. `user.city`
- [ ] B. `user[city]`
- [ ] C. `user->city`
- [ ] D. `user( city )`

> Correct A. `user.city`, Dot(`.`) notation accesses a property by its name.

Q2. What does `Object.keys()` return?
- [ ] A. Array of values
- [x] B. Array of keys
- [ ] C. Single object
- [ ] D. Array of key-value pairs

> Correct B. Array of keys, `Object.keys()` returns an array of an object's own enumerable string-keyed property names.

Q3. What is the output?
```js
let obj = { name: "Rahul" };
let key = "name";
console.log(obj[key]);
```
- [ ] A. undefined
- [ ] B. key
- [x] C. Rahul
- [ ] D. Error

> Correct C. Rahul, Bracket(`[]`) notation evaluates the variable key, whose value is name.

Q4. Which syntax is used for object destructuring?
- [ ] A. `let name = object->name`
- [x] B. `let {name} = object`
- [ ] C. `let [name] = object`
- [ ] D. `let object(name)`

> Correct B. `let {name} = object`, Object destructuring extracts properties using curly braces.

Q5. What happens when you use `Object.freeze()`?
- [ ] A. Only prevents adding properties
- [ ] B. Only prevents deleting properties
- [x] C. Prevents adding, deleting, and changing existing properties
- [ ] D. Deletes all properties

> Correct C. Prevents adding, deleting, and changing existing `propertiesfreeze()` makes the object's own properties non-configurable and data properties non-writable.

Q6. What is the output?
```js
let user = { name: "Rahul" };
let copy = { ...user };
copy.name = "Priya";
console.log(user.name);
```
- [ ] A. Priya
- [x] B. Rahul
- [ ] C. undefined
- [ ] D. Error

> Correct B. Rahul, Spread(`...`) creates a new top-level object, so changing its name does not change the original.

Q7. What does `Object.entries()` return?
- [ ] A. Only keys
- [ ] B. Only values
- [x] C. Array of key-value pairs
- [ ] D. A deep copy

> Correct C. Array of key-value pairs, Each entry is represented as a two-element array containing the key and value.

Q8. In a regular object method called as `person.greet()`, what does this usually refer to?
- [ ] A. Global object in every case
- [x] B. The person object
- [ ] C. The function itself
- [ ] D. undefined in every case

> Correct B. The `person` object, The receiver of the method call, person, is the this value.

Q9. What is the main difference between shallow and deep copy?
- [ ] A. Shallow copy always copies everything recursively
- [x] B. Deep copy duplicates nested structures too
- [ ] C. There is no difference
- [ ] D. Deep copy only copies property names

> Correct B. Deep copy duplicates nested structures tooA deep copy duplicates nested data rather than retaining shared nested references.

Q10. Which operator checks whether a property exists in an object or its prototype chain?
- [ ] A. typeof
- [ ] B. instanceof
- [x] C. in
- [ ] D. delete

> Correct C. `in`, The in operator checks for a property on the object or anywhere on its prototype chain.

---
</details>


---

### JavaScript Scope, Hoisting, and Closures.

<details>
  <summary> Contents </summary>

These three concepts are extremely important for JavaScript, especially for developers working on projects.

They also help us understand how React hooks, callbacks, and asynchronous JavaScript work.

</details>

Scope in JavaScript

<details>
  <summary> 1. <b> What is Scope? </b> </summary>

> Scope ***determines where a variable can be accessed or used in a JavaScript program***.

Consider this example:
```js
let name = "Rahul";

function greet() {
    console.log(name);
}

greet();           // Rahul
console.log(name); // Rahul
```
The variable `name` is declared outside the function, so it can be accessed inside and outside the function.

But what happens here?
```js
function greet() {
    let message = "Hello Rahul";
    console.log(message);
}

greet();               // Hello Rahul
console.log(message); // ReferenceError: message is not defined
```
Why? <br/>
Because `message` is declared inside the function and cannot be accessed outside it.

---
</details>


<details>
  <summary> 2. <b> Types of Scope </b> </summary>

<br/>

JavaScript has several scope concepts.

**Global Scope**
> A variable declared outside functions and blocks is generally available throughout its containing script or module scope.
```js
let company = "Google";

function display() {
    console.log(company);
}

display();            // Google
console.log(company); // Google
```

**Function Scope**
> Variables declared using `var`, `let`, or `const` inside a function are accessible within that function, subject to their respective scope rules.

```js
function test() {
    let x = 10;
    var y = 20;

    console.log(x);
    console.log(y);
}

test();         // 10 20

console.log(x); // ReferenceError
console.log(y); // ReferenceError
```

**Block Scope**
> A block is code enclosed within curly braces `{}`.

Variables declared using `let` and `const` are block-scoped.

```js
if (true) {
    let a = 10;
    const b = 20;
    var c = 30;
}

console.log(a); // ReferenceError
console.log(b); // ReferenceError
console.log(c); // 30
```
Why is `c` accessible? <br/>
Because `var` is function-scoped, not block-scoped.

**Scope comparison**

| Declaration	| Scope          |
|-------------|----------------|
| `var`	      | Function scope |
| `let`	      | Block scope    |
| `const`	    | Block scope    |

**Lexical Scope**
> Lexical scope means an inner function can access variables from its outer function based on where the function is defined in the source code.

Example:
```js
function outer() {
    let message = "Hello";

    function inner() {
        console.log(message);
    }

    inner();
}

outer(); // Hello
```
The inner function can access the variable declared in its outer function. <br/>
This concept is the foundation of **closures**.




---
</details>

Hoisting in JavaScript

<details>
  <summary> 3. <b> What is Hoisting? </b> </summary>

> Hoisting is JavaScript's ***behavior of processing declarations before executing the code in their scope***.

It can make some variables and functions accessible before their declaration appears in the source code, depending on how they are declared.

**Hoisting with `var`**
```js
console.log(a);
var a = 10;

// Output: undefined
```
Conceptually, JavaScript processes it somewhat like this:
```js
var a;
console.log(a);

a = 10;
```
The declaration is processed first, but the assignment remains at its original execution point.

**Hoisting with `let` and `const`**
```js
console.log(a);
let a = 10;

// Output: ReferenceError: Cannot access 'a' before initialization
```
Why? <br/>
`let` and `const` declarations are also hoisted, but they remain inaccessible until execution reaches their initialization. <br/>
This period is called the **Temporal Dead Zone (TDZ)**.

<img width="540" height="360" alt="image" src="https://github.com/user-attachments/assets/c8a8f823-e868-4bb7-909c-869cc8d3e095" />


**Function Declaration Hoisting**
> Function declarations can be called before their declaration.
```js
greet();

function greet() {
    console.log("Hello!");
}
// Output: Hello!
```

**Function Expression Hoisting**
Consider:
```js
greet();

var greet = function() {
    console.log("Hello!");
};

// Output: TypeError: greet is not a function
```
Why? <br/>
The `var` declaration is hoisted and initialized with `undefined`. The function assignment happens later. <br/>

With `let` or `const`, accessing the function variable before initialization results in a `ReferenceError`.

---
</details>


<details>
  <summary> 4. <b> Hoisting Comparison </b> </summary>

<br/>

| Declaration	                   | Hoisted?	           | Usable before declaration?             |
|--------------------------------|---------------------|----------------------------------------|
| `var`	                         | Yes	               | Yes, gives undefined before assignment |
| `let`	                         | Yes	               | No, TDZ                                |
| `const`	                       | Yes	               | No, TDZ                                |
| Function declaration	         | Yes	               | Yes                                    |
| Function expression with `var` | Variable is hoisted | No, it is initially undefined          | 

---
</details>

Closures

<details>
  <summary> 5. <b> What is a Closure? </b> </summary>

> A closure ***is a function together with its retained access to variables from its surrounding lexical scope, even after the outer function has finished executing***.

Let's understand it with a simple example.
```js
function outer() {
    let count = 0;

    function inner() {
        count++;
        console.log(count);
    }

    return inner;
}

let counter = outer();
counter();  // 1
counter();  // 2
counter();  // 3
```
But wait! <br/>
The `outer()` function has already finished executing. Then how can `inner()` still access `count`? <br/>
Because of closures. <br/>
The returned `inner` function retains access to its lexical environment, including the `count` variable.

<img width="395" height="375" alt="image" src="https://github.com/user-attachments/assets/12581e03-b7e6-400a-935c-9a8cdd1f2eaa" />


---
</details>


<details>
  <summary> 6. <b> Real-World Example of Closures: Private Variables </b> </summary>

<br/>

Closures can be used to create private state.
```js
function bankAccount(initialBalance) {
    let balance = initialBalance;

    return {
        deposit(amount) {
            balance += amount;
            return balance;
        },

        getBalance() {
            return balance;
        }
    };
}

let account = bankAccount(1000);

console.log(account.getBalance()); // 1000

account.deposit(500);

console.log(account.getBalance()); // 1500
console.log(account.balance);      // undefined
```
Here:
- `balance` is not directly accessible through the returned object.
- `deposit()` can modify it.
- `getBalance()` can read it.
- Both methods retain access to the same variable through closure.

This is useful for encapsulation and controlled access to data.

---
</details>


<details>
  <summary> 7. <b> Closure with setTimeout </b> </summary>

<br/>

```js
function displayMessage() {
    let message = "Hello JavaScript";

    setTimeout(function() {
        console.log(message);
    }, 1000);
}

displayMessage();

// Output after approximately one second: Hello JavaScript
```
Even though `displayMessage()` has finished executing, the callback retains access to `message`.

---
</details>


<details>
  <summary> 8. <b> Questions Answers </b> </summary>

<br/>

Q1. What is the **difference between scope and closure**? <br/>
Ans: Scope determines where variables can be accessed. A closure allows a function to retain access to variables from its surrounding lexical scope.

Q2. Are **`let` and `const` hoisted**? <br/>
Ans: Yes. They are hoisted but remain inaccessible in the Temporal Dead Zone until initialization.

Q3. What is the **difference between `var` and `let`**? <br/>
Ans: `var` is function-scoped and can be redeclared in the same scope. <br/> 
`let` is block-scoped and cannot be redeclared in the same scope.

Q4. **Why are closures** useful? <br/>
Ans: Closures are useful for maintaining private state, creating function factories, callbacks, and preserving data between function calls.

Q5. **Does a closure copy the outer variable's value**? <br/>
Ans: No. It retains access to the variable binding in its lexical environment.

---
</details>


<details>
  <summary> 9. <b> Coding Practice </b> </summary>

<br/>

Exercise 1: Predict the output
```js
var x = 10;

function test() {
    var x = 20;
    console.log(x);
}

test();         // 20
console.log(x); // 10
```
here are two different variables named `x`.
- Global `x` has value 10.
- Local `x` inside the `test()` function has value `20`.

When `console.log(x)` executes inside the function, JavaScript finds the local variable first. <br/>
After the function finishes, the final `console.log(x)` accesses the global variable.

Exercise 2: Find the error
```js
console.log(a);

let a = 50;

// Why the error occurs.
// ReferenceError: Cannot access 'a' before initialization
```
This happens because of the **Temporal Dead Zone (TDZ)**.

JavaScript processes the let declaration when entering its scope, but the variable cannot be accessed before its initialization.

Conceptually:
```js
// TDZ begins
console.log(a); // ReferenceError

// TDZ ends
let a = 50;

console.log(a); // 50
```
Correct Code:
```js
let a = 50;

console.log(a); // 50
```

> **`let` and `const` are hoisted, but they cannot be accessed before initialization.**

Exercise 3: Create a counter using closures

Write a function `createCounter()` that:
- Starts with `count = 0`.
- Returns an `inner` function.
- Every time the returned function is called, increases `count` by `1`.
- Returns the updated `count`.
Expected output:
```js
let counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

Question: Create a function that maintains a private counter and increments it every time the returned function is called.
```js
function createCounter() {
    let count = 0;

    return function() {
        count++;
        return count;
    };
}

let counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```
Why does `count` not reset to zero? <br/>
Because of a closure.

The returned inner function retains access to the count variable from its outer function's lexical environment, even after `createCounter()` has completed execution.

```js
function createCounter() {
    let count = 0;

    return function() {
        count++;
        return count;
    };
}


let counter1 = createCounter();
let counter2 = createCounter();

console.log(counter1()); // 1
console.log(counter1()); // 2

console.log(counter2()); // 1
console.log(counter2()); // 2
```
Each call to `createCounter()` creates a separate lexical environment, so the counters maintain independent values.

| Concept	      | Key point                                                           |
|---------------|---------------------------------------------------------------------|
| Local scope	  | Variable accessible within its function                             |
| Global scope	| Variable accessible across its containing script                    |
| TDZ	          | Accessing let or const before initialization causes ReferenceError  |
| Closure	      | Function retains access to its lexical environment                  |
| Private state	| Closures can protect variables from direct external access          |

> **Closures are frequently used in callbacks, event handlers, function factories, and React-related JavaScript code**.

---
</details>


<details>
  <summary> 10. <b> Scope, Hoisting & Closures Quiz </b> </summary>

<br/>

Q1. What is the output?
```js
var x = 10;
function test() {
  var x = 20;
  console.log(x);
}
test();
console.log(x);
```
- [ ] A. 10, 10
- [x] B. 20, 10
- [ ] C. 20, 20
- [ ] D. ReferenceError

> Correct B. 20, 10, The local `x` is `20` inside `test()`, while the `global x` remains `10`.

Q2. Which declaration is block-scoped?
- [ ] A. `var`
- [x] B. `let`
- [ ] C. Both `var` and `let`
- [ ] D. Neither

> Correct B. let, `let` and `const` is block-scoped. `var` is function-scoped.

Q3. What is the output?
```js
console.log(a);
var a = 10;
```
- [ ] A. 10
- [x] B. undefined
- [ ] C. ReferenceError
- [ ] D. null

> Correct B. `undefined`, The `var` declaration is hoisted and initialized to `undefined`; assignment happens later.

Q4. What happens when you access a `let` variable before initialization?
- [ ] A. undefined
- [ ] B. null
- [x] C. ReferenceError
- [ ] D. 0

> Correct C. ReferenceError, The variable is in its Temporal Dead Zone until initialization.

Q5. Which function can be called before its declaration?
- [x] A. Function declaration
- [ ] B. Function expression assigned to var
- [ ] C. Arrow function assigned to const
- [ ] D. All of them

>Correct A. Function declaration, **Function declarations are fully initialized during function declaration instantiation**.

Q6. What is a closure?
- [ ] A. A loop inside a function
- [x] B. A function retaining access to its lexical environment
- [ ] C. A method that closes an object
- [ ] D. A variable declared with const

> Correct B. A function retaining access to its lexical environment, A closure is a function together with its retained lexical environment.

Q7. What will this print?
```js
function outer() {
  let x = 5;
  return function() { return x; };
}
let fn = outer();
console.log(fn());
```
- [ ] A. undefined
- [x] B. 5
- [ ] C. ReferenceError
- [ ] D. null

> Correct B. 5, The **returned inner function retains access to x**.

Q8. What is the output?
```js
if (true) {
  var a = 10;
  let b = 20;
}
console.log(a);
```
- [x] A. 10
- [ ] B. 20
- [ ] C. undefined
- [ ] D. ReferenceError

> Correct A. 10, `var` is not block-scoped, so `a` is accessible outside the if block in the same function or script scope.

Q9. What is the output?
```
function counter() {
  let count = 0;
  return () => ++count;
}
let c = counter();
console.log(c(), c());
```
- [ ] A. 1 1
- [ ] B. 0 1
- [x] C. 1 2
- [ ] D. undefined undefined

> Correct C. `1 2`, Both calls use the same retained count variable: first 1, then 2.

Q10. What does a closure retain access to?
- [ ] A. Only global variables
- [ ] B. Only constants
- [x] C. Variables in its surrounding lexical environment
- [ ] D. Only function parameters

> Correct C. Variables in its surrounding lexical environment, A closure can access bindings from its surrounding lexical scopes, including local variables and parameters.


---
</details>

---

### `this`, `call()`, `apply()`, and `bind()` in JavaScript

<details>
  <summary> Contents </summary>

These are important JavaScript topics, especially when working with objects, functions, and object-oriented programming.

</details>

<details>
  <summary> 1. <b> What is <code> this </code>? </b> </summary>

> `this` is ***a special keyword that refers to the object associated with the current function call**.

The value of `this` generally depends on how a function is called, not where it is defined.

Example 1: `this` inside an object
```js
const student = {
    name: "Rahul",
    course: "JavaScript",

    display() {
        console.log(this.name);
        console.log(this.course);
    }
};

student.display();

// Output: Rahul JavaScript
```
Here:
- `student.display()` calls the function as a method of `student`.
- Therefore, `this` refers to the `student` object.
- `this.name` accesses `"Rahul"`.


Example 2: Same function, different objects
```js
const user1 = {
    name: "Amit"
};

const user2 = {
    name: "Priya"
};

function greet() {
    console.log("Hello " + this.name);
}

user1.greet = greet;
user2.greet = greet;

user1.greet();  // Hello Amit
user2.greet();  // Hello Priya
```
The same function produces different outputs because its calling object changes.

---
</details>


<details>
  <summary> 2. <b> <code> this </code> in different situations </b> </summary>

<br/>

| Situation	                                    | Value of `this`                        |
|-----------------------------------------------|----------------------------------------|
| Object method call	                          | Calling object                         |
| Regular function in strict mode	              | `undefined`                            |
| Regular function in non-strict browser script	| `window`                               |
| Constructor called with `new`	                | Newly created object                   |
| Arrow function	                              | Inherits `this` from surrounding scope |

Note: JavaScript modules execute in strict mode. Also, top-level `this` differs between environments: browser classic scripts, ES modules, and Node.js CommonJS modules do not behave identically.

---
</details>


<details>
  <summary> 3. <b> <code> this </code> Regular functions vs Arrow functions </b> </summary>

<br/>

Arrow functions do not have their own `this`. They inherit it from their surrounding lexical scope.

```js
const user = {
    name: "Rahul",

    regularFunction: function() {
        console.log(this.name);
    },

    arrowFunction: () => {
        console.log(this.name);
    }
};

user.regularFunction();
user.arrowFunction();
```
The regular function gets `this` from the method call, so it accesses `"Rahul"`.

The arrow function does not get `this` from user. It inherits this from the surrounding scope, so its output depends on that environment.

> Remember: **Use regular methods when you want `this` to refer to the calling object**.


---
</details>

<details>
  <summary> 4. <b> What are <code>call()</code>, <code>apply()</code>, and <code>bind()</code>? </b> </summary>

<br/>

These three methods allow us to explicitly set the value of `this` when working with functions.

Example:
```js
function introduce(city, country) {
    console.log(
        `My name is ${this.name}, from ${city}, ${country}`
    );
}

const person = {
    name: "Rahul"
};
```


**`call()`**
> The `call()` method invokes a function immediately and passes arguments individually.

Syntax:
```js
function.call(thisArg, arg1, arg2, ...);
```
Example:
```js
introduce.call(person, "Pune", "India");

// Output: My name is Rahul, from Pune, India
```
Here, `this` refers to person.


**`apply()`**
> The `apply()` method also invokes a function immediately, but passes arguments as an array (or array-like object).
```js
introduce.apply(person, ["Pune", "India"]);

// Output: My name is Rahul, from Pune, India
```

**`bind()`**
> The `bind()` method does not immediately invoke the function.

It returns a new function with this permanently bound to the supplied object.

```js
const boundIntroduce = introduce.bind(person);
boundIntroduce("Pune", "India");

// Output: My name is Rahul, from Pune, India
```

---
</details>


<details>
  <summary> 5. <b> Difference between <code>call()</code>, <code>apply()</code>, and <code>bind()</code> </b> </summary>

<br/>

| Feature	            | `call()`	      | `apply()`	      | `bind()`     |
|---------------------|-----------------|-----------------|--------------|
| Invokes immediately	| Yes	            | Yes	            | No           |
| Sets `this`	        | Yes	            | Yes	            | Yes          |
| Arguments	          | Individually	  | Array	          | Individually |
| Returns	            | Function result	| Function result | New function |

Remember:
- Call: Invoke with individual arguments.
- Apply: Invoke with an array of arguments.
- Bind: Create a new function for later use.

---
</details>


<details>
  <summary> 6. <b> Practical Example: Function borrowing </b> </summary>

<br/>

One object can borrow a method from another object.
```js
const employee1 = {
    name: "Amit",
    salary: 30000,

    showDetails() {
        console.log(this.name, this.salary);
    }
};

const employee2 = {
    name: "Priya",
    salary: 45000
};

employee1.showDetails.call(employee2);
// Output: Priya 45000
```
The `showDetails()` method belongs to `employee1`, but `call()` allows it to execute with `employee2` as `this`.

---
</details>


<details>
  <summary> 7. <b> <code> this </code> inside a constructor </b> </summary>

<br/>

When a function is called using `new`, JavaScript creates a new object and sets `this` to that object.
```js
function Student(name, age) {
    this.name = name;
    this.age = age;
}

const student1 = new Student("Rahul", 22);

console.log(student1.name);  // Rahul
console.log(student1.age);   // 22
```
Here, `this` refers to the newly created `student1` object.

---
</details>


<details>
  <summary> 8. <b> Questions and Answers </b> </summary>

<br/>

Q1. What is **`this` in JavaScript**? <br/>
Ans: `this` is a keyword that refers to the context associated with a function call.  <br/>
Its value depends on how the function is invoked.

Q2. What is the **difference between regular and arrow functions regarding `this`**?  <br/>
Ans: Regular functions get `this` from their invocation context, whereas arrow functions inherit `this` from their surrounding lexical scope.

Q3. What is **function borrowing**?  <br/>
Ans: Function borrowing means ***using a method belonging to one object with another object, commonly through `call()` or `apply()`***.

Q4. What is the main **difference between `call()` and `apply()`**? <br/>
Ans: Both invoke a function immediately and set `this`. <br/>
`call()` accepts individual arguments, whereas `apply()` accepts arguments as an array.

Q5. Does **`bind()` execute a function immediately**? <br/>
Ans: No. It returns a new function with a bound this value, which can be executed later.

---
</details>


<details>
  <summary> 9. <b> Coding practices </b> </summary>

<br/>

Exercise 1 - Predict the output
```js
const user = {
    name: "Amit"
};

function showName() {
    console.log(this.name);
}

showName.call(user);  // Amit
```
1. We create an object `user` with the property `name: "Amit"`.
2. The function `showName()` prints `this.name`.
3. Normally, `this` depends on how the function is called.
4. `showName.call(user)` explicitly sets `this` to the `user` object.
5. Therefore, `this.name` becomes `"Amit"`.

> Key concept: **`call()` lets us control the value of `this`**.


Exercise 2 - Understand `bind()`
```js
const person = {
    name: "Rahul"
};

function greet(city) {
    console.log(this.name + " lives in " + city);
}

const newGreet = greet.bind(person);

newGreet("Pune"); // Rahul lives in Pune
```
1. `person` contains `name: "Rahul"`.
2. `greet()` accepts one parameter: `city`.
3. `greet.bind(person)` creates a new function.
4. Inside that new function, `this` refers to `person`.
5. `newGreet("Pune")` passes `"Pune"` as the city argument.

So
```js
this.name // Rahul
city      // Pune
```

> Key concept: `bind()` creates a new function; it does not execute the original function immediately.

Exercise 3 - Function borrowing
```js
const obj1 = {
    number: 10,
    add(a, b) {
        return this.number + a + b;
    }
};

const obj2 = {
    number: 20
};

console.log(obj1.add.call(obj2, 5, 15));  // 40
```
1. `obj1` has `number: 10` and an `add()` method.
2. `obj2` has `number: 20`.
3. We call: `obj1.add.call(obj2, 5, 15);`
4. `call()` sets `this` to `obj2`.
5. The arguments are passed individually: `a = 5`, `b = 15`.

Therefore:
```js
return this.number + a + b;

return 20 + 5 + 15;

return 40;
```
> Key concept: This is called **function borrowing** because `obj2` uses a method defined inside `obj1`.

| Method	  | Purpose	               | Arguments            |
|-----------|------------------------|----------------------|
| `call()`	| Executes immediately	 | Individual arguments |
| `apply()`	| Executes immediately	 | Array of arguments   | 
| `bind()`	| Returns a new function | Individual arguments |

Remember these three points:
1. `this` in a regular function depends on how the function is called.
2. Arrow functions inherit `this` from their surrounding scope.
3. `call()`, `apply()`, and `bind()` help control the `this` value.

---
</details>


<details>
  <summary> 10. <b> Quiz: <code>this, call(), bind(), apply() </code> </b> </summary>

<br/>

Q1. What determines the value of `this` in a regular function?
- [ ] A. Where the function is defined
- [x] B. How the function is called
- [ ] C. The function name
- [ ] D. The return value

> Correct B. How the function is called, **For regular functions, the invocation pattern determines `this`**.

Q2. Which method invokes a function with arguments passed as an array?
- [ ] A. `call()`
- [ ] B. `bind()`
- [x] C. `apply()`
- [ ] D. `map()`

> Correct C. `apply()`, **`apply()` accepts arguments as an array or array-like object**.

Q3. Which method returns a new function without immediately invoking it?
- [ ] A. `call()`
- [ ] B. `apply()`
- [x] C. `bind()`
- [ ] D. `forEach()`

> Correct C. `bind()`, **`bind()` returns a new function with a bound this value.**

Q4. What does an arrow function use for `this`?
- [ ] A. Its own this
- [x] B. Lexical this from surrounding scope
- [ ] C. Always window
- [ ] D. Always undefined

> Correct B. Lexical `this` from surrounding scope, **Arrow functions do not create their own `this`**.

Q5. What is the output of `fn.call(obj, 5, 10)` in terms of arguments?
- [ ] A. Arguments are passed as an array
- [x] B. Arguments are passed individually
- [ ] C. Function is not executed
- [ ] D. A new function is returned

> Correct B. Arguments are passed individually, `call()` invokes immediately and passes arguments individually.

Q6. What does `new Student()` do to `this` inside the constructor?
- [ ] A. Sets this to window
- [ ] B. Sets this to undefined
- [x] C. Sets this to the newly created object
- [ ] D. Sets this to the prototype

> Correct C. Sets this to the newly created object, **A constructor called with new receives the newly created object as `this`**.

Q7. What is function borrowing?
- [ ] A. Copying a function's source code
- [x] B. Using one object's method with another object
- [ ] C. Creating a recursive function
- [ ] D. Returning a function

> Correct B. Using one object's method with another object, **`call()` and `apply()` are commonly used for function borrowing**.

Q8. In strict mode, what is `this` in a standalone regular function call?
- [ ] A. window
- [ ] B. global object
- [x] C. undefined
- [ ] D. null

> Correct C. `undefined`, **A standalone regular function call has `this` as `undefined` in strict mode**.

Q9. Which statement about `bind()` is correct?
- [ ] A. It immediately invokes the function
- [x] B. It returns a new bound function
- [ ] C. It converts a regular function to an arrow function
- [ ] D. It accepts only array arguments

> Correct B. It returns a new bound function, **`bind()` creates a new function that can be invoked later**.

Q10. What is the output of `Math.max.apply(null, [10, 20, 5])`?
- [ ] A. 10
- [ ] B. 5
- [x] C. 20
- [ ] D. NaN

> Correct C. 20, **`apply()` passes the array elements as individual arguments to `Math.max()`**.

---
</details>

---

### Prototypes and Prototypal Inheritance in JavaScript.

<details>
  <summary> Contents </summary>

This is an important JavaScript topic. It helps explain how JavaScript objects share properties and methods, and how inheritance works internally.

</details>

<details>
  <summary> 1. <b> What is a Prototype? </b> </summary>

<br/>

In JavaScript, every ordinary object has an internal link to another object called its **prototype**.

An object can access properties and methods from its prototype, even if they are not directly defined inside that object.

Let's understand with an example.
```js
const student = {
    name: "Rahul",
    age: 22
};

console.log(student.name);        // Rahul
console.log(student.toString());  // [object Object]
```
We can notice something interesting:
- `name` is directly defined inside student.
- `toString()` is not defined inside student.
- Still, JavaScript can access `toString()` through the prototype chain.

This is called **prototype-based inheritance**.

---
</details>


<details>
  <summary> 2. <b> How does the Prototype Chain work? </b> </summary>

<br/>

When we access a property on an object, JavaScript searches in this order:
1. First, it checks the object itself.
2. If the property is not found, it checks the object's prototype.
3. If it is still not found, it checks the next prototype.
4. This continues until the property is found or the chain ends at `null`.

<img width="637" height="315" alt="image" src="https://github.com/user-attachments/assets/41b7e92b-0a7e-433f-9cb8-281aa87efe2a" />

Example:
```js
const parent = {
    country: "India"
};

const child = {
    name: "Amit"
};

Object.setPrototypeOf(child, parent);

console.log(child.name);    // Amit
console.log(child.country); // India
```
Here:
- `child.name` is found directly inside `child`.
- `child.country` is not found inside `child`.
- JavaScript checks its prototype, `parent`.
- It finds country there.

Therefore, `child` can access the properties of `parent`.



---
</details>


<details>
  <summary> 3. <b> What is <code>__proto__</code>? </b> </summary>

<br/>

`__proto__` is a legacy accessor that exposes an object's prototype.

```js
const parent = {
    greet() {
        console.log("Hello!");
    }
};

const child = {
    name: "Rahul"
};

child.__proto__ = parent;

child.greet();    // Hello!
```
However, prefer these modern methods:
```js
Object.getPrototypeOf(child);
Object.setPrototypeOf(child, parent);
```
`Object.setPrototypeOf()` is useful for learning and occasional special cases, but changing prototypes after object creation can hurt performance. Prefer setting up the prototype when creating objects.

---
</details>


<details>
  <summary> 4. <b> What is a Constructor Function? </b> </summary>

<br/>

A constructor function is ***a regular function commonly used with the `new` keyword to create multiple objects with a shared structure***.

```js
function Student(name, age) {
    this.name = name;
    this.age = age;
}

const student1 = new Student("Rahul", 22);
const student2 = new Student("Amit", 24);

console.log(student1.name);  // Rahul
console.log(student2.name);  // Amit
```
What happens when we use `new`?
1. A new empty object is created.
2. The new object's prototype is linked to `Student.prototype`.
3. The constructor executes with this referring to the new object.
4. The new object is returned (unless the constructor explicitly returns another object).

---
</details>


<details>
  <summary> 5. <b> What is <code>prototype</code>? </b> </summary>

<br/>

Every normal constructible function has a `prototype` property.

We can use it to add methods that are shared by all objects created using that constructor.

```js
function Student(name) {
    this.name = name;
}

Student.prototype.greet = function() {
    console.log("Hello, " + this.name);
};

const student1 = new Student("Rahul");
const student2 = new Student("Amit");

student1.greet();    // Hello, Rahul
student2.greet();    // Hello, Amit
```

**Why add methods to the prototype?** <br/>
Suppose we define a method inside the constructor:
```js
function Student(name) {
    this.name = name;

    this.greet = function() {
        console.log("Hello, " + this.name);
    };
}
```
Every new student gets its own separate `greet` function.

Instead, putting `greet` on `Student.prototype` allows all student objects to share the same method.


Note: **Prototype methods help avoid creating duplicate copies of the same method for every object.**

---
</details>


<details>
  <summary> 6. <b> What is Prototypal Inheritance? </b> </summary>

<br/>

Prototypal inheritance means ***one object can inherit properties and methods from another object through the prototype chain***.

Example:
```js
const animal = {
    eat() {
        console.log("Animal is eating");
    }
};

const dog = Object.create(animal);

dog.bark = function() {
    console.log("Dog is barking");
};

dog.eat();      // Animal is eating
dog.bark();     // Dog is barking
```
Here:
- `animal` is the prototype of `dog`.
- `dog` has its own `bark()` method.
- `dog` inherits `eat()` from `animal`.


---
</details>


<details>
  <summary> 7. <b> Inheritance using ES6 Classes </b> </summary>

<br/>

JavaScript introduced the `class` syntax in ES6 to make object-oriented programming easier to write.

Classes use JavaScript's prototype-based inheritance internally.

```js
class Animal {
    constructor(name) {
        this.name = name;
    }

    eat() {
        console.log(this.name + " is eating");
    }
}

class Dog extends Animal {
    bark() {
        console.log(this.name + " is barking");
    }
}

const dog = new Dog("Tommy");

dog.eat();  // Tommy is eating
dog.bark(); // Tommy is barking
```
Here:
- `Animal` is the parent class.
- `Dog` is the child class.
- `extends` establishes inheritance.
- `Dog` inherits the `eat()` method from `Animal`.


**What is `super()`?** 
> The `super()` keyword calls the parent class constructor.

```js
class Animal {
    constructor(name) {
        this.name = name;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);
        this.breed = breed;
    }
}

const dog = new Dog("Tommy", "Labrador");

console.log(dog.name);  // Tommy
console.log(dog.breed); // Labrador
```

Imp: **In a derived class constructor, you must call `super()` before accessing `this`.**

---
</details>


<details>
  <summary> 8. <b> Difference between <code> prototype </code> and <code> __proto__ </code> </b> </summary>

<br/>

| `prototype`	                                          | `__proto__`                              |
|-------------------------------------------------------|------------------------------------------|
| Property of constructor functions	                    | Legacy accessor on objects               |
| Used to set up shared methods for constructed objects | Provides access to an object's prototype |
| Example: `Student.prototype`	                        | Example: `student1.__proto__`            |

Modern alternatives:
```js
Object.getPrototypeOf(student1);
Object.setPrototypeOf(student1, someObject);
```

---
</details>


<details>
  <summary> 9. <b> Questions Answers </b> </summary>

<br/>

Q1. **What is a prototype** in JavaScript?  </br>
Ans: A prototype is an object from which another object can inherit properties and methods through the prototype chain.

Q2. What is **prototypal inheritance**?  </br>
Ans: It is JavaScript's inheritance mechanism where objects inherit properties and methods from other objects through prototype links.

Q3. What is the **difference between `prototype` and `__proto__`**?  </br>
Ans: prototype is a property on constructor functions used when creating objects with `new`. <br/>
`__proto__` is a legacy accessor for an object's prototype.

Q4. **Why do we use prototype methods**?  </br>
Ans: To share methods among multiple objects without creating a separate method function for every instance.

Q5. **Are JavaScript classes based on prototypes**?  </br>
Ans: Yes. JavaScript classes provide a cleaner syntax over JavaScript's existing prototype-based inheritance mechanism.

Q6. What is the **purpose of `Object.create()`**? </br>
Ans: It creates a new object with the specified object as its prototype.

---
</details>


<details>
  <summary> 10. <b> Coding practice </b> </summary>

<br/>

**Exercise 1 - Prototype inheritance**
```js
const parent = {
    city: "Pune"
};

const child = Object.create(parent);

child.name = "Rahul";

console.log(child.name);  // Rahul
console.log(child.city);  // Pune 
```
1. `parent` is an object containing `city: "Pune"`.
2. `Object.create(parent)` creates a new object called `child`.
3. The prototype of `child` is set to parent.
4. `child.name = "Rahul"` adds a property directly to `child`.

Now consider:
```js
console.log(child.name);
```
JavaScript finds `name` directly inside `child`, so the output is `Rahul`.

Next:
```js
console.log(child.city);
```
JavaScript:
- First searches for city inside `child`.
- Doesn't find it.
- Searches inside its prototype, parent.
- Finds `city: "Pune"`.

Therefore, the output is `Pune`.

> Key concept: **`Object.create()` establishes prototypal inheritance**.


**Exercise 2 - Shared prototype method**
```js
function Employee(name) {
    this.name = name;
}

Employee.prototype.greet = function() {
    console.log("Hello " + this.name);
};

const emp1 = new Employee("Amit");
const emp2 = new Employee("Priya");

emp1.greet();   // Hello Amit
emp2.greet();   // Hello Priya
```
Step 1: Constructor function:
```js
function Employee(name) {
    this.name = name;
}
```
This creates employee objects with a `name` property.

Step 2: Add a method to the prototype:
```js
Employee.prototype.greet = function() {
    console.log("Hello " + this.name);
};
```
The `greet()` method is shared through the prototype.

Step 3: Create two objects:
```js
const emp1 = new Employee("Amit");
const emp2 = new Employee("Priya");
```
Now:
- `emp1.name` is `"Amit"`.
- `emp2.name` is `"Priya"`.

Step 4: Call the method:
```js
emp1.greet();
emp2.greet();
```
When `emp1.greet()` executes, this refers to `emp1`.

When `emp2.greet()` executes, this refers to `emp2`.

That's why the same shared method prints different names.

> Key concept: Prototype methods are shared, but `this` refers to the object that invokes the method.


**Exercise 3 - Class inheritance**
```js
class Vehicle {
    start() {
        console.log("Vehicle started");
    }
}

class Car extends Vehicle {
    drive() {
        console.log("Car is driving");
    }
}

const myCar = new Car();

myCar.start();  // Vehicle started
myCar.drive();  // Car is driving
```
Predict the output and explain why `myCar` can call both methods.

Step 1: Parent class:
```js
class Vehicle {
    start() {
        console.log("Vehicle started");
    }
}
```
The `Vehicle` class has a `start()` method.

Step 2: Child class:
```js
class Car extends Vehicle {
    drive() {
        console.log("Car is driving");
    }
}
```
`extends Vehicle` establishes inheritance.

The `Car` class inherits the `start()` method from `Vehicle` and defines its own `drive()` method.

Step 3: Create an object:
```js
const myCar = new Car();
```

Step 4: Call both methods:
```js
myCar.start();
myCar.drive();
```
- `start()` is inherited from `Vehicle`.
- `drive()` belongs directly to `Car`.

Therefore, `myCar` can access both methods.

> Key concept: JavaScript classes use prototype-based inheritance internally.



| Concept	                | Description                                    |
|-------------------------|------------------------------------------------|
| `Object.create()`	      | Creates an object with a specified prototype   |
| `Constructor.prototype`	| Stores methods shared by constructed instances |
| `new`	                  | Creates an object and links its prototype      |
| `extends`	              | Establishes class inheritance                  |
| `super()`	              | Calls the parent constructor                   |
| Prototype chain	        | Lookup mechanism for inherited properties      |


**What is the difference between classical inheritance and prototypal inheritance?**
- Classical inheritance organizes inheritance around classes and instances.
- Prototypal inheritance allows objects to inherit directly from other objects.
- JavaScript uses prototypal inheritance internally, while its `class` syntax provides a familiar class-based interface.

---
</details>


<details>
  <summary> 11. <b> Quiz: Prototype and Prototypal inheritance </b> </summary>

<br/>

Q1. What is a prototype in JavaScript?
- [ ] A. A type of loop
- [x] B. An object from which another object can inherit
- [ ] C. A variable declaration
- [ ] D. A callback

> Correct B. An object from which another object can inherit, **Objects can inherit properties and methods through their prototype**.

Q2. Which method creates an object with a specified prototype?
- [ ] A. `Object.assign()`
- [ ] B. `Object.freeze()`
- [x] C. `Object.create()`
- [ ] D. `Object.keys()`

> Correct C. `Object.create()`, **`Object.create(proto)` creates a new object linked to proto**.

Q3. Where should you add a method if you want instances to share it?
- [ ] A. Inside every instance
- [x] B. On the constructor's prototype
- [ ] C. Inside console
- [ ] D. On window

> Correct B. On the constructor's prototype, **Methods on the constructor's prototype are shared through inheritance**.

Q4. What does `new` do when calling a constructor function?
- [x] A. Creates a new object and links its prototype
- [ ] B. Deletes the constructor
- [ ] C. Creates an array
- [ ] D. Makes the function asynchronous

> Correct A. Creates a new object and links its prototype, **`new` creates an object, links its prototype, invokes the constructor with that object as `this`, and returns it**.

Q5. What does `extends` do in a class declaration?
- [ ] A. Creates a loop
- [x] B. Establishes inheritance
- [ ] C. Stops inheritance
- [ ] D. Declares a private variable

> Correct B. Establishes inheritance, **`extends` establishes the child-parent class inheritance relationship**.

Q6. What is the purpose of `super()` in a derived class constructor?
- [x] A. Calls the parent constructor
- [ ] B. Deletes the parent object
- [ ] C. Creates a prototype manually
- [ ] D. Calls setTimeout

> Correct A. Calls the parent constructor, **`super()` invokes the parent constructor and initializes the inherited part of the instance**.

Q7. What does `Object.getPrototypeOf(obj)` return?
- [ ] A. The object's name
- [x] B. The object's prototype
- [ ] C. The object's keys
- [ ] D. The object's constructor arguments

> Correct B. The object's prototype, **It returns the internal prototype of the specified object**.

Q8. What is the prototype of a plain object ultimately linked to?
- [ ] A. `Array.prototype`
- [ ] B. `Function.prototype`
- [ ] C. `null` directly
- [x] D. `Object.prototype`

> Correct D. `Object.prototype`, **Ordinary objects typically inherit from `Object.prototype`, whose prototype is `null`**.

Q9. Are JavaScript classes implemented using prototypes?
- [ ] A. No
- [x] B. Yes
- [ ] C. Only in Node.js
- [ ] D. Only in browsers

> Correct B. Yes! **Class syntax uses JavaScript's prototype-based inheritance**.

Q10. What happens if a property is not found on an object or anywhere in its prototype chain?
- [ ] A. JavaScript creates it automatically
- [ ] B. JavaScript throws an error immediately
- [x] C. The expression evaluates to `undefined`
- [ ] D. The program always stops

> Correct C. The expression evaluates to undefined, **A missing property access normally evaluates to `undefined`.**

---
</details>

---

### ES6+ Features - Destructuring, Spread, Rest, Template Literals, and Modules.

<details>
  <summary> Contents </summary>

Modern JavaScript features that make code cleaner, shorter, and easier to maintain. These features are frequently used in ReactJS, NodeJS, and Full Stack Development.

</details>

<details>
  <summary> 1. <b> What is ES6? </b> </summary>

> ES6 stands for **ECMAScript 2015**. <br/>
It was a major update to JavaScript that introduced several modern features.

Some important ES6+ features:
- `let` and `const`
- Arrow functions
- Template literals
- Destructuring
- Spread and Rest operators
- `Classes` and modules
- `Promises`
- Optional chaining

We've already covered variables, arrow functions, classes, and promises. 

---
</details>


<details>
  <summary> 2. <b> Template literals </b> </summary>

> Template literals ***allow us to insert variables directly into strings***.

Traditional approach:
```js
let name = "Rahul";
let age = 25;

console.log("My name is " + name + " and I am " + age + " years old.");
// Output: My name is Rahul and I am 25 years old.
```

Modern approach:
```js
let name = "Rahul";
let age = 25;

console.log(`My name is ${name} and I am ${age} years old.`);
// Output: My name is Rahul and I am 25 years old.
```

Important points:
- Use backticks (`'`), not single or double quotes.
- Use `${}` to insert variables or expressions.
- Supports multiline strings.
```js
let message = `Hello Rahul,
Welcome to JavaScript!`;
`
console.log(message);
```

---
</details>


<details>
  <summary> 3. <b> Destructuring </b> </summary>

> Destructuring ***allows us to extract values from arrays and objects and assign them to variables***.


#### a. Array destructuring

Without destructuring:
```js
let colors = ["Red", "Green", "Blue"];

let first = colors[0];
let second = colors[1];

console.log(first);    // Red
console.log(second);   // Green
```

With destructuring:
```js
let colors = ["Red", "Green", "Blue"];

let [first, second, third] = colors;

console.log(first);   // Red
console.log(second);  // Green
console.log(third);   // Blue
```

**Skipping elements**:
```js
let numbers = [10, 20, 30];

let [first, , third] = numbers;

console.log(first, third);  // 10 30
```

**Default values**:
```js
let numbers = [10];

let [a, b = 50] = numbers;

console.log(a); // 10
console.log(b); // 50
```

#### b. Object destructuring

Consider this object
```js
let student = {
    name: "Amit",
    age: 22,
    course: "Computer Science"
};
```
Traditional approach:
```js
let name = student.name;
let age = student.age;
```

Using destructuring:
```js
let { name, age, course } = student;

console.log(name);   // Amit
console.log(age);    // 22
console.log(course); // Computer Science
```

Renaming variables:
```js
let student = {
    name: "Amit",
    age: 22
};

let { name: studentName, age: studentAge } = student;

console.log(studentName); // Amit
console.log(studentAge);  // 22
```

Default values:
```js
let student = {
    name: "Amit"
};

let { name, city = "Patna" } = student;

console.log(city); // Patna
```

> **Object destructuring uses property names, while array destructuring uses positions**.

---
</details>


<details>
  <summary> 4. <b> Spread operator (<code>...</code>) </b> </summary>

<br/>

The spread operator ***expands elements of an array or properties of an object***.

#### Spread with arrays

```js
let arr1 = [10, 20, 30];
let arr2 = [...arr1, 40, 50];

console.log(arr2);   // [10, 20, 30, 40, 50]
```

#### Copying arrays

```js
let original = [1, 2, 3];

let copy = [...original];

copy.push(4);

console.log(original); // [1, 2, 3]
console.log(copy);     // [1, 2, 3, 4]
```

#### Spread with objects

```js
let user = {
    name: "Rahul",
    age: 25
};

let updatedUser = {
    ...user,
    city: "Patna"
};

console.log(updatedUser);

/*
Output:
{
    name: "Rahul",
    age: 25,
    city: "Patna"
}
*/
```

> Spread(`...`) creates a shallow copy. Nested objects are still shared unless you copy them separately.

---
</details>


<details>
  <summary> 5. <b> Rest operator (<code>...</code>) </b> </summary>

<br/>

Rest ***collects multiple values into a single array or object***.

**Rest in function parameters**
```js
function calculateTotal(...numbers) {
    return numbers.reduce((sum, num) => sum + num, 0);
}

console.log(calculateTotal(10, 20, 30, 40));  // 100
```

**Rest in array destructuring**
```js
let numbers = [10, 20, 30, 40, 50];

let [first, second, ...remaining] = numbers;

console.log(first);     // 10
console.log(second);    // 20
console.log(remaining); // [30, 40, 50]
```

**Spread vs Rest**
| Spread	                                | Rest                              |
|-----------------------------------------|-----------------------------------|
| Expands values	                        | Collects values                   |
| Used in function calls	                | Used in function parameters       |
| Used to copy/combine arrays and objects	| Used in destructuring             |
| Example: `[...arr]`	                    | Example: `function test(...args)` |


Que: **How can you distinguish spread and rest?** <br/>
Answer: They both use `...`, but ***spread expands an iterable or object***, whereas ***rest collects remaining values into an array or object***.

---
</details>


<details>
  <summary> 6. <b> JavaScript Modules </b> </summary>

<br/>

Modules allow us to divide our application into separate files and reuse code.

Imagine having two files: File 1: `math.js`, File 2: `app.js`

File 1: `math.js`
```js
export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}
```

File 2: `app.js`
```js
import { add, subtract } from "./math.js";

console.log(add(10, 5));      // 15
console.log(subtract(10, 5)); // 5
```

#### Named export vs Default export

**Named export**:
```js
export const name = "Rahul";
export const age = 25;
```
Import:
```js
import { name, age } from "./user.js";
```

**Default export**:
```js
export default function greet() {
    console.log("Hello!");
}
```
Import:
```js
import greet from "./greet.js";

greet();
```

#### Key differences

| Named export	                             | Default export                |
|--------------------------------------------|-------------------------------|
| Multiple per file	                         | One default export per module |
| Import using `{}`	                         | Import without `{}`           |
| Import name normally matches exported name | Import can use another name   |

In Node.js, ES modules can be enabled using `"type": "module"` in `package.json` or by using the `.mjs` extension. CommonJS uses `require()` and `module.exports`.

---
</details>


<details>
  <summary> 7. <b> Optional chaining (<code>?.</code>) </b> </summary>

<br/>

Optional chaining safely accesses nested object properties when an intermediate value might be `null` or `undefined`.

Without optional chaining:
```js
let user = {};

console.log(user.address.city);
```
This produces a TypeError.

With optional chaining:
```js
let user = {};

console.log(user.address?.city);  // undefined
```

This is particularly useful when handling API responses in React and NodeJS.

---
</details>


<details>
  <summary> 8. <b> Questions and Answers </b> </summary>

<br/>

Q1. What are **template literals**?  <br/>
Ans: Template literals use backticks and allow variable interpolation using `${}`.

Q2. What is **destructuring**?  <br/>
Ans: Destructuring extracts values from arrays or objects into variables.

Q3. What is the **difference between spread and rest**?  <br/>
Ans: Spread expands values; rest collects values.

Q4. **Does spread create a deep copy**?  <br/>
Ans: No. It creates a shallow copy.

Q5. What are **JavaScript modules**?  <br/>
Ans: Modules allow code to be divided into reusable files using `export` and `import`.

Q6. What is **optional chaining**?  <br/>
Ans: It allows safe access to nested properties without throwing an error when an intermediate value is nullish.

---
</details>


<details>
  <summary> 9. <b> Coding practice </b> </summary>

<br/>

**Exercise 1 - Array destructuring**
```js
let fruits = ["Apple", "Banana", "Mango"];

let [first, second, third] = fruits;

console.log(second);  // Banana
```
What will be the output? <br/>
Array destructuring assigns array elements to variables according to their positions.
| Variable | Array position |	Value  |
|----------|----------------|--------|
| first	   | 0	            | Apple  |
| second	 | 1	            | Banana |
| third	   | 2	            | Mango  |

Therefore:
```js
console.log(second); // Banana
```

Remember: **Array destructuring follows position (index)**.

**Exercise 2 - Spread operator**
```js
let a = [1, 2, 3];
let b = [4, 5, 6];

let result = [...a, ...b];

console.log(result);  // [1, 2, 3, 4, 5, 6]
```
What will be the output?
```
First:  [...a] Expands into: [1, 2, 3]
Second: [...b] Expands into: [4, 5, 6]

Combining both: let result = [1, 2, 3, 4, 5, 6];
```
Note: **Spread is commonly used to combine arrays and create shallow copies.**

**Exercise 3 - Rest operator**
```js
function showDetails(name, ...skills) {
    console.log(name);
    console.log(skills);
}

showDetails("Rahul", "HTML", "CSS", "JavaScript");

// Rahul
// ["HTML", "CSS", "JavaScript"]
```
What will be printed? <br/>
The function receives four arguments:
```js
showDetails("Rahul", "HTML", "CSS", "JavaScript");
```
Parameter assignment:
| Parameter	  | Value                           |
| `name`	    | `Rahul`                         |
| `...skills`	| `["HTML", "CSS", "JavaScript"]` |

Here, `...skills` collects all remaining arguments into an array.

Imp Note: **A rest parameter must be the last parameter in a function definition**.

#### Spread vs Rest

**Spread - Expands**
```js
let numbers = [1, 2, 3];
console.log(...numbers);

// Output: 1 2 3
```

**Rest - Collects**
```js
function test(...numbers) {
    console.log(numbers);
}
test(1, 2, 3);

// Output: [1, 2, 3]
```

---
</details>


<details>
  <summary> 10. <b> Quiz: ES6+ features  </b> </summary>

<br/>


Q1. Which **syntax is used for template literals**?
- [ ] A. Single quotes
- [ ] B. Double quotes
- [x] C. **Backticks**
- [ ] D. Parentheses

> Correct C. Backticks, ***Template literals use backticks***.

Q2. What is the output of `let [a,b] = [10,20]; console.log(b);`?
- [ ] A. 10
- [x] B. **20**
- [ ] C. undefined
- [ ] D. Error

> Correct B. 20, **Array destructuring assigns values according to their positions**.

Q3. Which **syntax is used for object destructuring**?
- [ ] A. `let [name] = user`
- [x] B. **`let {name} = user`**
- [ ] C. `let (name) = user`
- [ ] D. `let <name> = user`

> Correct  B. `let {name} = user`, **Object destructuring uses curly braces and property names**.

Q4. What does the **spread operator do**?
- [ ] A. Collects arguments
- [x] B. **Expands values**
- [ ] C. Creates a function
- [ ] D. Declares a variable

> Correct  B. Expands values, **Spread expands iterable values or object properties**.

Q5. What does the **rest parameter collect**?
- [ ] A. A string
- [ ] B. A number
- [x] C. **Arguments into an array**
- [ ] D. An object prototype

> Correct C. Arguments into an array, **Rest parameters collect remaining arguments into an array**.

Q6. What kind of copy does `[...arr]` create?
- [ ] A. Deep copy
- [x] B. **Shallow copy**
- [ ] C. No copy
- [ ] D. Reference to the same array

Correct  B. Shallow copy, **Spread creates a shallow copy of an array**.

Q7. Which **keyword is used to export a default value**?
- [x] A. **export default**
- [ ] B. import default
- [ ] C. module default
- [ ] D. return default

> Correct A. export default, **Use `export default` for a module's default export**.

Q8. What does **optional chaining `?.` help prevent**?
- [ ] A. Syntax errors
- [ ] B. All runtime errors
- [x] C. **Errors from accessing properties on nullish intermediate values**
- [ ] D. Type conversion

> Correct C. Errors from accessing properties on nullish intermediate values, **Optional chaining short-circuits when the value before `?.` is `null` or `undefined`.**

Q9. Which is a valid named import?
- [ ] A. `import add from './math.js'`
- [x] B. **`import { add } from './math.js'`**
- [ ] C. `require { add } from './math.js'`
- [ ] D. `include add from './math.js'`

Correct B. `import { add } from './math.js'`, **Named imports use curly braces**.

Q10. What is the output of `let user = {}; console.log(user.address?.city);`?
- [ ] A. `null`
- [x] B. **`undefined`**
- [ ] C. `TypeError`
- [ ] D. `false`

Correct B. `undefined`, **The optional chain returns `undefined` because address is missing**.

---
</details>

---

### JavaScript Asynchronous Programming: Callbacks, Promises, async/await, and the Event Loop.

<details>
  <summary> Contents </summary>

This is one of the most important JavaScript topics for Full Stack Development.

When working with ReactJS or NodeJS, we'll frequently perform operations that take time, such as:
- Fetching data from an API.
- Reading files from a server.
- Querying a database.
- Setting timers.
- Sending HTTP requests.
- Processing user requests.

If JavaScript had to wait for every operation to finish before doing anything else, applications would feel slow.

**Asynchronous programming allows JavaScript to start time-consuming operations and continue executing other work while waiting for their results.**

Learning roadmap:
1. Synchronous vs asynchronous JavaScript
2. Callbacks and callback hell
3. Promises and Promise states
4. Promise methods: all, allSettled, race, any
5. async and await
6. Event loop, call stack, microtasks and macrotasks


</details>

<details>
  <summary> 1. <b> Synchronous JavaScript </b> </summary>

<br/>

**Synchronous code executes one statement at a time, in order**. Each statement finishes before the next one begins.

Example:
```js
console.log("First");

console.log("Second");

console.log("Third");

/* Output:
First
Second
Third
*/
```
How does it execute? In order
1. Execute `console.log("First")`
2. Execute `console.log("Second")`
3. Execute `console.log("Third")`


---
</details>

<details>
  <summary> 2. <b> Asynchronous JavaScript </b> </summary>

<br/>

**Asynchronous operations allow JavaScript to initiate an operation and continue with other work rather than blocking until that operation completes**.

Example:
```js
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 2000);

console.log("Third");

/*
Output:
First
Third
Second
*/
```
Why?
1. `"First"` prints immediately.
2. `setTimeout()` schedules its callback to run after at least 2 seconds.
3. JavaScript continues and prints `"Third"`.
4. Once the timer has expired and the callback can be processed, `"Second"` prints.

We can notice that `setTimeout` does not pause the entire JavaScript program.

**Real-world example**: <br/>
Imagine we're ordering food at a restaurant.
- We place our order.
- The kitchen prepares our food.
- We can continue talking with our friends.
- When our food is ready, the waiter brings it.

We don't have to stand in the kitchen waiting for your food.

That is the basic idea behind asynchronous programming.

---
</details>

<details>
  <summary> 3. <b> Callbacks in JavaScript </b> </summary>

<br/>

> **A callback is a function passed as an argument to another function so that it can be called later**.

```js
Simple example
function greet(name, callback) {
    console.log("Hello " + name);

    callback();
}

function sayWelcome() {
    console.log("Welcome to JavaScript!");
}

greet("Rahul", sayWelcome);

/* Output:
Hello Rahul
Welcome to JavaScript!
*/
```
Here, Step-by-step execution:
1. `greet("Rahul", sayWelcome)` calls the `greet()` function.
2. `"Rahul"` is assigned to `name`.
3. `sayWelcome` is passed as the `callback` parameter.
4. `greet()` prints `Hello Rahul`.
5. `callback()` invokes `sayWelcome()`.
6. Welcome to JavaScript! is printed.
   
Remember: `sayWelcome` is passed without parentheses because we are passing the function itself, not immediately calling it.

#### Callback with asynchronous operation

Consider a simple simulation of fetching user data:
```js
console.log("Start");

setTimeout(() => {
    console.log("User data received");
}, 2000);

console.log("End");

/* Output:
Start
End
User data received
*/
```
The function passed to `setTimeout()` is a callback. The timer schedules it to run later.


#### Real-world NodeJS example: Reading a file

Node.js provides callback-based APIs for file operations.
```js
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log(data);
});

console.log("Reading file...");

/* Possible output:
Reading file...
Content of data.txt
*/
```
The file-reading operation happens asynchronously. The callback handles the result when the operation completes.

#### Callback Hell

When multiple asynchronous operations depend on one another, callbacks can become deeply nested.

```js
getUser(userId, (user) => {
    getOrders(user.id, (orders) => {
        getPayment(orders[0].id, (payment) => {
            console.log(payment);
        });
    });
});
```
This pattern is commonly called **Callback Hell or the Pyramid of Doom**.

Problems:
- Difficult to read.
- Difficult to maintain.
- Error handling becomes complicated.
- Deep nesting makes debugging harder.

Promises and `async/await` provide cleaner alternatives.


---
</details>


<details>
  <summary> 4. <b> Promises in JavaScript </b> </summary>

<br/>

> **A Promise is an object representing the eventual completion or failure of an asynchronous operation**.

Think of a promise as an agreement: we will eventually receive a result or an error.


<img width="872" height="262" alt="image" src="https://github.com/user-attachments/assets/72c819ba-28ec-496e-a141-133db4e6a44e" />


#### Creating a Promise

Syntax:
```
const promise = new Promise((resolve, reject) => {
    // Asynchronous operation

    if (/* operation successful */) {
        resolve("Success");
    } else {
        reject("Something went wrong");
    }
});
```
- `resolve()` fulfills the promise.
- `reject()` rejects the promise.

Example: Successful Promise
```js
const myPromise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Data fetched successfully");
    } else {
        reject("Failed to fetch data");
    }
});

myPromise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    });

// Output: Data fetched successfully
```

**Understanding `.then()` and `.catch()`**

| Method	     | Purpose                                               |
|--------------|-------------------------------------------------------|
| `.then()`	   | Handles fulfillment                                   |
| `.catch()`	 | Handles rejection                                     |
| `.finally()` | Runs after the promise settles, regardless of outcome |

Example:
```js
const promise = new Promise((resolve) => {
    resolve("Task completed");
});

promise
    .then((result) => console.log(result))
    .catch((error) => console.log(error))
    .finally(() => console.log("Task finished"));

/* Output:
Task completed
Task finished
*/
```

#### Promise chaining

One of the biggest advantages of promises is chaining.
```js
Promise.resolve(5)
    .then((num) => {
        return num * 2;
    })
    .then((num) => {
        return num + 10;
    })
    .then((result) => {
        console.log(result);
    });


// Output: 20
```
Execution:
1. Initial promise provides `5`.
2. First `.then()` returns `10`.
3. Second `.then()` returns `20`.
4. Third `.then()` prints `20`.

> `.then()` returns a new promise. Returning a value from a `.then()` callback makes it available to the next `.then()`.

---
</details>


<details>
  <summary> 5. <b> Imp Promise methods </b> </summary>

<br/>

**`Promise.all()`**
> Runs multiple promises concurrently and fulfills when all of them fulfill. If any one rejects, the returned promise rejects.
```js
const p1 = Promise.resolve("User");
const p2 = Promise.resolve("Orders");
const p3 = Promise.resolve("Payments");

Promise.all([p1, p2, p3])
    .then((results) => {
        console.log(results);
    })
    .catch((error) => {
        console.log(error);
    });

// Output: ["User", "Orders", "Payments"]
```
Use case: Fetching independent user, order, and payment data together.

**`Promise.allSettled()`**
> Waits until all promises settle, whether fulfilled or rejected.
```js
const p1 = Promise.resolve("Success");
const p2 = Promise.reject("Failed");

Promise.allSettled([p1, p2])
    .then((results) => {
        console.log(results);
    });

Output (simplified):
[
    { status: "fulfilled", value: "Success" },
    { status: "rejected", reason: "Failed" }
]
```

**`Promise.race()`**
> Returns the result of the first promise that settles, whether fulfilled or rejected.
```js
const p1 = new Promise(resolve => {
    setTimeout(() => resolve("First"), 1000);
});

const p2 = new Promise(resolve => {
    setTimeout(() => resolve("Second"), 2000);
});

Promise.race([p1, p2])
    .then(result => console.log(result));

// Output: First
```

**`Promise.any()`**
> Returns the first fulfilled result. It ignores rejections unless all promises reject, in which case it rejects with an AggregateError.
```js
const p1 = Promise.reject("Error 1");
const p2 = Promise.resolve("Success");
const p3 = Promise.resolve("Another success");

Promise.any([p1, p2, p3])
    .then(result => console.log(result));

// Output: Success
```

| Method	                | When does it settle?                       |
|-------------------------|--------------------------------------------|
| `Promise.all()`	        | All fulfill, or the first rejection occurs |
| `Promise.allSettled()`	| All promises settle                        |
| `Promise.race()`	      | First promise settles                      |
| `Promise.any()`	        | First promise fulfills, or all reject      |

---
</details>


<details>
  <summary> 6. <b> Async and Await </b> </summary>

<br/>

**`async` and `await` make asynchronous JavaScript easier to read and write**.

They allow us to write promise-based code in a style that looks similar to synchronous code.

#### The `async` keyword

> An async function always returns a Promise.
```js
async function greet() {
    return "Hello Rahul";
}

greet().then(result => {
    console.log(result);
});

// Output: Hello Rahul
```
Even though we returned a string, JavaScript wrapped it in a fulfilled Promise.

#### The `await` keyword

> `await` pauses execution of the surrounding async function until a promise settles.

Example:
```js
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Data received");
        }, 2000);
    });
}

async function displayData() {
    console.log("Start");

    const result = await getData();

    console.log(result);
    console.log("End");
}

displayData();

/* Output:
Start
Data received
End
*/
```
How does it work?
1. `displayData()` starts.
2. `"Start"` is printed.
3. `getData()` returns a pending Promise.
4. `await` suspends the rest of `displayData()`.
5. After the timer completes, the Promise fulfills.
6. The result is assigned to `result`.
7. `"Data received"` and `"End"` are printed.

Other JavaScript code can continue running while `displayData()` is suspended.


#### Error handling with `async/await`

Use `try...catch` to handle rejected promises.
```js
function fetchData() {
    return new Promise((resolve, reject) => {
        reject("Unable to fetch data");
    });
}

async function getUserData() {
    try {
        const result = await fetchData();
        console.log(result);
    } catch (error) {
        console.log("Error:", error);
    }
}

getUserData();

// Output: Error: Unable to fetch data 
```

#### Real-world ReactJS example

Fetching data from an API:
```js
async function fetchUsers() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error("Failed to fetch users");
        }

        const users = await response.json();

        console.log(users);
    } catch (error) {
        console.log(error.message);
    }
}

fetchUsers();
```
What happens?
1. `fetch()` sends an HTTP request and returns a Promise.
2. `await` waits for the response.
3. `response.json()` returns another Promise.
4. `await` waits for the parsed JSON.
5. The users are printed.
6. Errors are handled by `catch`.

In React, this logic is commonly used inside a `useEffect`-managed async function or an event handler.

Imp: `fetch()` does not automatically reject for HTTP errors such as 404 or 500. Check `response.ok`.

---
</details>


<details>
  <summary> 7. <b> Event Loop </b> </summary>

<br/>

JavaScript is often described as single-threaded because JavaScript code in a given execution context runs on one main thread. The runtime also provides mechanisms for handling asynchronous operations.

To understand the event loop, these four concepts:
1. Call Stack
2. Web APIs / Runtime APIs
3. Callback queues
4. Event Loop

#### Call Stack

The call stack keeps track of functions currently executing.

Example:
```js
function first() {
    second();
    console.log("First");
}

function second() {
    console.log("Second");
}

first();

/* Output:
Second
First
*/
```
Why? `first()` calls `second()`, so `second()` executes before `first()` continues.


#### Runtime APIs

The JavaScript runtime provides APIs for operations such as timers, networking, and file I/O.

Examples include:
- Browser: `setTimeout()`, DOM events, `fetch()`.
- Node.js: timers, networking and filesystem APIs.
These operations can be handled outside the JavaScript call stack.

####  Queues

There are two important categories of queued callbacks:

- **Microtask queue**: Promise handlers (`.then`, `.catch`, `.finally`) and `queueMicrotask()`.
- **Task queue (often called macrotask queue)**: Timer callbacks and many other event callbacks.

#### Event Loop

The event loop coordinates when queued callbacks can run.

A simplified model:

<img width="891" height="332" alt="image" src="https://github.com/user-attachments/assets/03768da3-e684-4d3b-9531-0599bb0cbb13" />

For the common browser event-loop:
1. Execute synchronous code.
2. When the current call stack is empty, process microtasks until the microtask queue is empty.
3. The runtime may then select a task, such as a timer callback.
4. Repeat the process.

Microtasks get priority over the next task in this simplified example.

#### Predict the output

```js
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```
Output:
```
A
D
C
B
```
Step-by-step explanation:
| Step	| Operation	                   | Result                    |
|-------|------------------------------|---------------------------|
| 1	    | `console.log("A")`           | A                         |
| 2	    | `setTimeout()`               | schedules a task	__       |
| 3	    | Promise `.then()`            | schedules a microtask	__ |
| 4	    | `console.log("D")`	         | D                         |
| 5	    | Microtask queue is processed | C                         |
| 6	    | Timer task runs	             | B                         |

**Synchronous code runs first, then queued microtasks are processed before the next task**.


---
</details>


<details>
  <summary> 8. <b> JavaScript vs Node.js Event Loop </b> </summary>

<br/>

| Browser JavaScript	                  | Node.js                                      |
|---------------------------------------|----------------------------------------------|
| Uses browser runtime APIs	            | Uses Node.js runtime APIs                    |
| Has browser task and microtask queues	| Has event loop phases                        |
| Handles DOM events and browser timers	| Handles filesystem, networking, timers, etc. |
| Uses browser event loop	              | Uses Node.js event loop (libuv)              |

Node.js has additional event-loop phases, including timers, pending callbacks, poll, check, and close callbacks.

**What is the difference between `setTimeout()` and `setImmediate()`?**
- `setTimeout()` schedules a callback after a minimum delay.
- `setImmediate()` schedules a callback in Node.js's check phase.
- Their relative execution order can depend on the context in which they are scheduled.

---
</details>


<details>
  <summary> 9. <b> Questions and Answers</b> </summary>

<br/>

Q1. What is **asynchronous programming**?  <br/>
Ans: Asynchronous programming allows an application to initiate operations without blocking the execution of other JavaScript code while waiting for those operations to complete.

Q2. What is a **callback function**?  <br/>
Ans: A callback is a function passed to another function to be invoked later or when a particular operation completes.

Q3. What is **callback hell**?  <br/>
Ans: Callback hell occurs when multiple dependent callbacks are nested deeply, making the code difficult to read, maintain, and debug.

Q4. What is a **Promise**?  <br/>
Ans: A Promise is an object representing the eventual fulfillment or rejection of an asynchronous operation.

Q5. What are the **three states of a Promise**?  <br/>
Ans: Pending, fulfilled, and rejected.

Q6. What is the **difference between `async` and `await`**?  <br/>
Ans: 
- `async` makes a function return a Promise.
- `await` suspends execution of the surrounding async function until a Promise settles.

Q7. Can we use `await` without `async`?  <br/>
Ans: In traditional JavaScript functions, `await` must be inside an async function. <br/>
     Modern JavaScript also supports top-level `await` in ES modules.

Q8. What is the **Event Loop**?  <br/>
Ans: The event loop coordinates the execution of synchronous code and queued asynchronous callbacks.

Q9. What is the **difference between microtasks and macrotasks**?  <br/>
Ans: Microtasks include Promise handlers and `queueMicrotask()`. <br/>
**Tasks (often called macrotasks)** include timer callbacks and other scheduled events. <br/>
Microtasks are processed before the next task in the usual event-loop model.

Q10. What is the **difference between `Promise.all()` and `Promise.allSettled()`**?  <br/>
Ans: `Promise.all()` rejects as soon as one input promise rejects. <br/>
`Promise.allSettled()` waits for every input promise to settle and reports each outcome.

---
</details>


<details>
  <summary> 10. <b> Coding practice </b> </summary>

<br/>

**Exercise 1 - Callback**


```js
function calculate(a, b, callback) {
    let result = a + b;
    callback(result);
}

function display(value) {
    console.log("Result:", value);
}

calculate(10, 20, display);
// Result: 30
```
What will be printed? <br/>
Here:
1. `calculate(10, 20, display)` calls the function.
2. `a = 10`, `b = 20`.
3. `result = 10 + 20 = 30`.
4. `callback(result)` invokes `display(30)`.
5. It prints `Result: 30`.

> Key concept: We pass `display` as a callback function and invoke it inside `calculate()`.


**Exercise 2 - Promise chaining**

```js
Promise.resolve(10)
    .then(num => num * 2)
    .then(num => num + 5)
    .then(result => console.log(result));

// 25
```
Explain how the value changes at each `.then()`.

| Step	           | Operation	            | Result |
|------------------|------------------------|--------|
| Initial Promise	 | `Promise.resolve(10)`	| 10     |
| First `.then()`	 | `10 * 2`	              | 20     |
| Second `.then()` | `20 + 5`	              | 25     |
| Third  `.then()` | `console.log(25)`	    | 25     |

> Key concept: Each `.then()` receives the value returned by the previous `.then()`.

**Exercise 3 — Async/Await**

```js
function getNumber() {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve(100);
        }, 1000);
    });
}

async function calculate() {
    console.log("Start");

    let number = await getNumber();

    console.log(number * 2);

    console.log("End");
}

calculate();
// Start
// 200
// End
```
Step-by-step execution:
1. `calculate()` starts executing.
2. Prints `Start`.
3. Calls `getNumber()`, which returns a Promise.
4. `await` suspends the remaining execution of `calculate()`.
5. After approximately one second, the Promise resolves with `100`.
6. `number = 100`.
7. `number * 2` prints `200`.
8. Prints `End`.

> Key concept: `await` suspends the surrounding async function, not the entire JavaScript application.


**Exercise 4 - Event Loop (Imp)**

```js
console.log("1");

setTimeout(() => {
    console.log("2");
}, 0);

Promise.resolve().then(() => {
    console.log("3");
});

Promise.resolve().then(() => {
    console.log("4");
});

console.log("5");

// Write the exact output in order.
/* Output
1
5
3
4
2
*/
```
Let's understand the execution order.
| Step	| Operation	                  | Queue/execution      |
|-------|-----------------------------|----------------------|
| 1	    | `console.log("1")`	        | Prints 1             |
| 2	    | `setTimeout()`	            | Schedules timer task |
| 3	    | First Promise `.then()`	    | Microtask: 3         |
| 4	    | Second Promise `.then()`	  | Microtask: 4         |
| 5	    | `console.log("5")`	        | Prints 5             |
| 6	    | First microtask executes	  | Prints 3             |
| 7	    | Second microtask executes	  | Prints 4             |
| 8	    | Timer callback executes	    | Prints 2             |

**Why does 3 print before 2?** <br/>
Because Promise callbacks are microtasks, and microtasks are processed before the next timer task in this example.

**Execution priority**

<img width="211" height="291" alt="image" src="https://github.com/user-attachments/assets/e03ae238-eaae-4d7c-9be6-d0bdc95dc5a5" />


**Exercise 5 - Promise.all**

```js
const p1 = Promise.resolve(10);
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.all([p1, p2, p3])
    .then(results => {
        const total = results.reduce((sum, num) => sum + num, 0);
        console.log(total);
    });

// 60
```
What is the output, and why does `Promise.all()` return an array?

Step-by-step execution:

First, we have three fulfilled promises:
```js
p1 = Promise.resolve(10);
p2 = Promise.resolve(20);
p3 = Promise.resolve(30);
```
`Promise.all()` collects their fulfilled values into an array, preserving the input order:
```js
results = [10, 20, 30];
```
Then `reduce()` calculates the total:
```js
const total = results.reduce((sum, num) => sum + num, 0);
```

Calculation:
```
0 + 10 = 10
10 + 20 = 30
30 + 30 = 60
Final output: 60
```

**Why does `Promise.all()` return an array?** <br/>
Because it collects the fulfillment values of all input promises into one array, in the same order as the inputs, regardless of the order in which they finish.

---
</details>


<details>
  <summary> 11. <b> Quiz: Asynchronous JavaScript </b> </summary>

<br/>

Q1. What is **asynchronous programming**?
- [ ] A. Executing everything in a fixed blocking sequence
- [x] B. **Allowing other work to continue while waiting for asynchronous operations**
- [ ] C. Executing only one function
- [ ] D. Stopping the event loop

> Correct B. Allowing other work to continue while waiting for asynchronous operations, **Asynchronous operations allow other JavaScript work to continue while waiting**.

Q2. What is a **callback function**?
- [x] A. **A function passed as an argument to another function**
- [ ] B. A function that always returns a Promise
- [ ] C. A built-in JavaScript variable
- [ ] D. A function that cannot accept parameters

> Correct A. A function passed as an argument to another function, **A callback is passed to another function to be invoked by it.**

Q3. Which is NOT a **Promise state**?
- [ ] A. **Pending**
- [ ] B. **Fulfilled**
- [ ] C. **Rejected**
- [x] D. Completed

> Correct D. Completed, **The three states are pending, fulfilled and rejected**.

Q4. **Which method handles a rejected Promise**?
- [ ] A. `then()`
- [x] B. **`catch()`**
- [ ] C. `map()`
- [ ] D. `filter()`

> Correct B. `catch()`, **`catch()` handles rejection**.

Q5. What does an **async function always return**?
- [ ] A. A string
- [ ] B. An array
- [x] C. **A Promise**
- [ ] D. undefined

> Correct C. A Promise, **An async function returns a Promise, even if it returns an ordinary value**.

Q6. Which **Promise method waits for all promises to settle**?
- [ ] A. `Promise.race()`
- [ ] B. `Promise.any()`
- [ ] C. `Promise.all()`
- [x] D. **`Promise.allSettled()`**

> Correct D. `Promise.allSettled()`, **allSettled waits for all inputs to fulfill or reject**.

Q7. Which queue is **processed before the next task in the common event-loop model**?
- [x] A. **Microtask queue**
- [ ] B. Task queue
- [ ] C. Call stack queue
- [ ] D. Timer queue

> Correct A. Microtask queue, **Microtasks are drained before the next task is selected**.

Q8. What is the output order of `console.log('A'); Promise.resolve().then(() => console.log('B')); console.log('C');`?
- [ ] A. `A B C`
- [ ] B. `B A C`
- [x] C. `A C B`
- [ ] D. `C A B`

> Correct C. `A C B`, **Synchronous logs `A` and `C` happen before the Promise microtask `B`**.

Q9. What does **`Promise.race()` return**?
- [ ] A. The first fulfilled result only
- [x] B. **The result of the first promise to settle**
- [ ] C. All promise results
- [ ] D. Only rejected results

> Correct B. The result of the first promise to settle, **race settles with the first input promise to settle, whether fulfilled or rejected**.

Q10. What is **callback hell**?
- [ ] A. Using too many variables
- [x] B. **Deeply nested callbacks**
- [ ] C. Using async/await
- [ ] D. Creating a Promise

> Correct B. Deeply nested callbacks, **Deep nesting of dependent callbacks makes code difficult to maintain**.

---
</details>


<details>
  <summary> 12. <b> Revision Sheet </b> </summary>

<br/>

| Concept	      | Remember                                   |
|---------------|--------------------------------------------|
| Callback	    | Function passed to another function        |
| Callback hell	| Deeply nested callbacks                    |
| Promise	      | Represents an eventual result              |
| `resolve()`	  | Fulfill a Promise                          |
| `reject()`	  | Reject a Promise                           |
| `.then()`	    | Handle fulfillment                         |
| `.catch()`	  | Handle rejection                           |
| `async`	      | Function returns a Promise                 |
| `await`	      | Suspends the surrounding async function    |
| Event Loop	  | Coordinates queued work                    |
| Microtask	    | Promise handlers                           |
| Task	        | Timer callbacks and other scheduled events |

---
</details>


<details>
  <summary> 13. <b> Event Loop </b> </summary>


#### Three important rules of the Event Loop

**1. Synchronous code executes first.**

**2. Microtasks execute next.**

**3. Tasks such as timer callbacks execute afterward.**

Examples:
| Type	            | Examples                             |
|-------------------|--------------------------------------|
| Synchronous	      | `console.log()`                      |
| Microtask	        | `Promise.then()`, `queueMicrotask()` |
| Task (macrotask)	| `setTimeout()`, many event callbacks |


Question 1 - Basic execution order
```js
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

console.log("C");
```
Output:
```
A
C
B
```
| Step	| Operation	                        | Output |
|-------|-----------------------------------|--------|
| 1	    | `console.log("A")`	              | A      |
| 2	    | `setTimeout()` schedules callback	| —      |
| 3	    | `console.log("C")`	              | C      |
| 4	    | Timer callback executes	          | B      |

Why doesn't `B` print immediately? <br/>
Because `setTimeout()` schedules its callback. Even with 0 milliseconds, it doesn't execute immediately.

Remember: `setTimeout(fn, 0)` means execute when the timer is eligible and the runtime can process its task, not right now.


Question 2 - Promise vs setTimeout
```js
console.log("Start");

setTimeout(() => {
    console.log("Timer");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```
Output:
```
Start
End
Promise
Timer
```
| Step	| Operation	               | Category    |
|-------|--------------------------|-------------|
| 1	    | Print Start	             | Synchronous |
| 2	    | Schedule Timer	         | Task        |
| 3	    | Schedule Promise	       | Microtask   |
| 4	    | Print End	               | Synchronous |
| 5	    | Execute Promise callback | Microtask   |
| 6	    | Execute Timer callback	 | Task        |

The Promise callback executes before the timer callback because the event loop processes pending microtasks before selecting the next task.

> Promise callbacks generally execute before `setTimeout(..., 0)` callbacks when both are scheduled during the same synchronous execution.

Question 3 - Multiple microtasks
```js
console.log(1);

Promise.resolve().then(() => {
    console.log(2);
});

Promise.resolve().then(() => {
    console.log(3);
});

console.log(4);
```
Output:
```
1
4
2
3
```
First, JavaScript executes synchronous code:
```js
console.log(1);
console.log(4);
```
Then it processes the microtask queue.
```
Microtask queue
1st callback -> console.log(2)
2nd callback -> console.log(3)

Microtasks are processed in queue order.

Therefore, output is 1, 4, 2, 3.
```

> Multiple Promise callbacks are executed in the order they were queued, assuming no other scheduling complexity.

Question 4 - Nested Promise and setTimeout
```js
console.log("A");

Promise.resolve().then(() => {
    console.log("B");

    setTimeout(() => {
        console.log("C");
    }, 0);
});

setTimeout(() => {
    console.log("D");
}, 0);

console.log("E");
```
Output:
```
A
E
B
D
C
```
Step 1: Execute synchronous code `console.log("A"); // A`

Step 2: Schedule a Promise microtask
```js
Promise.resolve().then(() => {
    // ...
});
```
The callback is added to the microtask queue.

Step 3: Schedule timer D
```js
setTimeout(() => {
    console.log("D");
}, 0);
```
Timer D is scheduled first and so on.

> **A timer scheduled inside a Promise callback does not jump ahead of an already scheduled timer.**


Question 5 - Tricky question
```js
console.log("1");

setTimeout(() => {
    console.log("2");

    Promise.resolve().then(() => {
        console.log("3");
    });
}, 0);

Promise.resolve().then(() => {
    console.log("4");

    setTimeout(() => {
        console.log("5");
    }, 0);
});

console.log("6");
```
Output:
```
1
6
4
2
3
5
```

Predict the output:
```js
console.log("Start");

setTimeout(() => {
    console.log("Timer 1");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise 1");
});

setTimeout(() => {
    console.log("Timer 2");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise 2");
});

console.log("End");
```
Which output is correct?
- [ ] A. Start, End, Timer 1, Timer 2, Promise 1, Promise 2
- [ ] B. Start, Promise 1, Promise 2, End, Timer 1, Timer 2
- [x] C. Start, End, Promise 1, Promise 2, Timer 1, Timer 2
- [ ] D. Start, End, Promise 1, Timer 1, Promise 2, Timer 2

---
</details>


---

### JavaScript Error Handling and Debugging

<details>
  <summary> 1. <b> What is an error in JavaScript? </b> </summary>

<br/>

> An error is ***an unexpected problem that occurs while executing a program***.

Example
```js
console.log("Start");
console.log(x);
console.log("End");

// Output:
// Start
// ReferenceError: x is not defined
```
The last statement doesn't execute because JavaScript encounters an error.

---

</details>

<details>
  <summary> 2. <b> Types of JavaScript errors </b> </summary>

<br/>

There are several common built-in error types.

| Error type	      | Meaning                                    |
|-------------------|--------------------------------------------|
| `SyntaxError`	    | Invalid JavaScript syntax                  |
| `ReferenceError`	| Accessing an undeclared variable           |
| `TypeError`	      | Performing an invalid operation on a value |
| `RangeError`	    | Value outside an allowed range             |
| `URIError`	      | Incorrect URI handling                     |


**1. SyntaxError**
> Occurs when JavaScript syntax is invalid.
```js
if (true {
    console.log("Hello");
}
```
The closing parenthesis is missing. So, It throw SyntaxError.

**2. ReferenceError**
> Occurs when accessing an undeclared variable.
```js
console.log(username);

// Output: ReferenceError: username is not defined
```

**3. TypeError**
> Occurs when an operation is performed on a value of an inappropriate type.
```js
let num = 10;

num.toUpperCase();

// Output: TypeError: num.toUpperCase is not a function
```

**4. RangeError**
> Occurs when a value is outside the permitted range.
```js
let arr = new Array(-5);

// Output: RangeError: Invalid array length
```

---

</details>

<details>
  <summary> 3. <b> <code>try</code>, <code>catch</code> and <code>finally</code> </b> </summary>

<br/>

JavaScript provides `try`, `catch`, and `finally` for handling runtime exceptions.

Syntax:
```js
try {
    // Code that may cause an error
} catch (error) {
    // Handle the error
} finally {
    // Executes after try/catch
}
```

Example
```js
try {
    let result = 10 / 0;

    console.log(result);

    console.log(username);

} catch (error) {
    console.log("Something went wrong!");
    console.log(error.message);

} finally {
    console.log("Execution completed");
}
```
Output:
```
Infinity
Something went wrong!
username is not defined
Execution completed
```
Why?
1. `10 / 0` evaluates to `Infinity` in JavaScript; it doesn't throw an error.
2. `console.log(username)` throws a `ReferenceError`.
3. JavaScript moves to the `catch` block.
4. The `finally` block executes afterward.

> `finally` executes whether an exception occurs or not, unless execution is interrupted in an unusual way, such as process termination.

---

</details>

<details>
  <summary> 4. <b> Throwing custom errors through <code> throw </code> keyword  </b> </summary>

<br/>

Sometimes we want to generate our own errors. In that case we use the `throw` keyword.
```js
function withdraw(balance, amount) {

    if (amount > balance) {
        throw new Error("Insufficient balance");
    }

    return balance - amount;
}

try {
    console.log(withdraw(5000, 6000));
} catch (error) {
    console.log(error.message);
}

// Output: Insufficient balance
```
Here:
- `throw` generates an exception.
- `new Error()` creates an Error object.
- `catch` handles the exception.

---

</details>

<details>
  <summary> 5. <b> Custom Error Classes </b> </summary>

<br/>

JavaScript allows us to create our own error classes using `class`.

```js
class ValidationError extends Error {
    constructor(message) {
        super(message);
        this.name = "ValidationError";
    }
}

function registerUser(age) {
    if (age < 18) {
        throw new ValidationError("Age must be 18 or above");
    }

    return "Registration successful";
}

try {
    console.log(registerUser(16));
} catch (error) {
    console.log(error.name);
    console.log(error.message);
}

// Output:
// ValidationError
// Age must be 18 or above
```

**Why use custom errors?** <br/
They help distinguish different application errors, such as:
- Validation errors
- Authentication errors
- Payment errors
- Database errors

---

</details>

<details>
  <summary> 6. <b> Error handling with async/await </b> </summary>

<br/>

This is particularly important in ReactJS and NodeJS.

```js
async function fetchData() {
    try {
        const response = await fetch(
            "https://example.com/api/users"
        );

        if (!response.ok) {
            throw new Error("Failed to fetch data");
        }

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.log("Error:", error.message);
    }
}

fetchData();
```

The `try...catch` block handles rejected promises and errors thrown inside the `try` block.

Que: **What happens if we don't use `try...catch` with `await`?**
Ans: If the awaited Promise rejects, the async function's returned Promise rejects too. If that rejection isn't handled by the caller, it may become an unhandled rejection.


---

</details>

<details>
  <summary> 7. <b> Debugging in JavaScript </b> </summary>

<br/>

> Debugging means ***finding and fixing problems in code***.

Common debugging techniques:

**1. `console.log()`**: Useful for checking variable values and execution flow.
```js
let a = 10;
let b = 20;

console.log("Value of a:", a);
console.log("Value of b:", b);

console.log("Total:", a + b);
```


**2. `console.error()`**: Displays an error message in the console.
```js
console.error("Database connection failed");
```


**3. debugger statement**
```js
let a = 10;
let b = 20;

debugger;

let result = a + b;

console.log(result);
```
When developer tools are open, execution pauses at debugger, allowing you to inspect variables and step through the code.


**4. Browser Developer Tools**

Important panels:
- Console - inspect errors and logs.
- Sources - debug JavaScript.
- Network - inspect API requests and responses.
- Elements - inspect HTML and CSS.

| Image 1          | Image 2          | Image 3          | Image 4          |
| :--------------: | :--------------: | :--------------: | :--------------: |
| <img width="1022" height="665" alt="image" src="https://github.com/user-attachments/assets/4ce772a2-4406-440c-9f56-fed23ee07409" /> | <img width="977" height="627" alt="image" src="https://github.com/user-attachments/assets/21a2f70b-e5dd-4b41-a944-2f9ced5a759d" /> | <img width="1107" height="785" alt="image" src="https://github.com/user-attachments/assets/aa55b28b-d323-4ab4-b6ed-b4620cff57f4" /> | <img width="1020" height="665" alt="image" src="https://github.com/user-attachments/assets/3f353c23-c903-4ac6-a3d4-1f3f46a1a160" /> |


---

</details>

<details>
  <summary> 8. <b> NodeJS Error Handling </b> </summary>

<br/>

In NodeJS, error handling is essential when working with files, APIs, and databases.

Example using asynchronous file reading:
```js
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {

    if (err) {
        console.error("Error:", err.message);
        return;
    }

    console.log(data);
});
```
Here, Node.js follows the error-first callback pattern:
```js
(err, data) => {}
```
- First argument: error, if any.
- Second argument: result, if successful.



#### ExpressJS error-handling middleware

In Express, error-handling middleware has four parameters:

```js
app.use((err, req, res, next) => {
    console.error(err);

    res.status(500).json({
        message: "Internal Server Error"
    });
});
```
The four parameters are:
1. `err`
2. `req`
3. `res`
4. `next`


---

</details>

<details>
  <summary> 9. <b> Questions and Answers </b> </summary>

<br/>

Q1. What is the **difference between an `error` and an `exception`**?  <br/>
Ans: An `error` is a problem represented by an Error object or another thrown value. <br/>
An `exception` is a value thrown during execution that interrupts normal control flow.

Q2. What is the **purpose of `try...catch`**?  <br/>
Ans: It allows us to handle exceptions without allowing them to propagate unchecked.

Q3. What is the **purpose of `finally`**?  <br/>
Ans: It provides a cleanup section that executes after the `try` and `catch` flow.

Q4. What is the **difference between `throw` and `return`**?   <br/>
Ans: 
- `return` exits a function and optionally provides a value.
- `throw` raises an exception and transfers control to an exception handler.

Q5. What is an **unhandled Promise rejection**?  <br/>
Ans: It occurs when a Promise rejects without an appropriate rejection handler being attached.

Q6. What is **error-first callback**?  <br/>
Ans: A NodeJS convention where the first callback argument represents an error, usually `null` on success.

Q7. What is the **purpose of custom errors**?  <br/>
Ans: They allow applications to represent specific failure conditions and handle them appropriately.

---

</details>

<details>
  <summary> 10. <b> Coding practice </b> </summary>

<br/>

**Exercise 1 - Try/Catch**
```js
try {
    let result = 10;

    console.log(result);

    console.log(userName);

} catch (error) {
    console.log("Error occurred");
}

/* Output:
10
Error occurred  // ReferenceError: userName not defined.
*/
```
Here:
1. `result` is declared and initialized with `10`.
2. `console.log(result)` prints `10`.
3. `userName` has not been declared, so JavaScript throws a `ReferenceError`.
4. The `catch` block catches the error and prints `"Error occurred"`.

> The `catch` block handles errors thrown inside its corresponding `try` block.


**Exercise 2 - Throw**
```js
function checkAge(age) {

    if (age < 18) {
        throw new Error("Not eligible");
    }

    return "Eligible";
}

try {
    console.log(checkAge(16));
} catch (error) {
    console.log(error.message);
}

/* Output:
Not eligible
*/
```
Here:
1. `checkAge(16)` is called.
2. Since `16 < 18`, the condition is `true`.
3. `throw new Error("Not eligible")` creates and throws an error.
4. JavaScript immediately stops executing the remaining statements in the `try` block.
5. The `catch` block receives the error.
6. `error.message` prints `"Not eligible"`.

> Use `throw` when you want to generate an error deliberately, such as when input validation fails.

**Exercise 3 - Finally**
```js
try {
    console.log("Try block");
    throw new Error("Something went wrong");
} catch (error) {
    console.log("Catch block");
} finally {
    console.log("Finally block");
}

/* Output
Try block
Catch block
Finally block
*/
```
Here:
- `try`: Executes the main code.
- `throw`: Generates an error.
- `catch`: Handles the generated error.
- `finally`: Executes after the `try/catch` processing, whether an error occurred or not (with some control-flow caveats).

> `finally` is commonly used for cleanup operations, such as closing resources.


**Exercise 4 - Async error handling**
```js
async function getData() {
    try {
        return await Promise.reject("API Failed");
    } catch (error) {
        return "Handled: " + error;
    }
}

getData().then(result => console.log(result));

/* Output:
Handled: API Failed
*/
```
Here:
1. `getData()` is called.
2. `Promise.reject("API Failed")` creates a rejected Promise.
3. `await` waits for the Promise and throws its rejection reason inside the async function.
4. The `catch` block handles that rejection.
5. It returns `"Handled: API Failed"`.
6. Since an `async` function always returns a Promise, `.then()` receives the returned value and prints it.

> Use `try...catch` with `async/await` to handle errors from asynchronous operations such as API calls.

| Concept	         | Purpose                               |
|------------------|---------------------------------------|
| `try`	           | Executes code that may throw an error |
| `catch`  	       | Handles an error                      |
| `finally`	       | Performs cleanup                      |
| `throw`	         | Manually generates an error           |
| `new Error()`	   | Creates an Error object               |
| `error.message`	 | Retrieves the error message           |
| `debugger`	     | Pauses execution for debugging        |

**What is the difference between `throw` and `try...catch`?**
- `throw` generates an error.
- `try...catch` handles an error.
- They are often used together to validate input and handle invalid conditions safely.

---

</details>

<details>
  <summary> 11. <b> Quiz: JS Error Handling </b> </summary>

<br/>

Q1. Which **error occurs when accessing an undeclared variable**?
- [ ] A. `TypeError`
- [x] B. **`ReferenceError`**
- [ ] C. `SyntaxError`
- [ ] D. `RangeError`

> Correct B. `ReferenceError`

Q2. **Which block handles an exception**?
- [ ] A. `try`
- [ ] B. `finally`
- [x] C. **`catch`**
- [ ] D. `throw`

> Correct C. `catch`

Q3. Which **keyword is used to generate a custom exception**?
- [ ] A. `return`
- [x] B. **`throw`**
- [ ] C. `break`
- [ ] D. `continue`

> Correct B. `throw`

Q4. What is the **purpose of `finally`**?
- [ ] A. Runs only when an error occurs
- [ ] B. Runs only when no error occurs
- [x] C. **Runs after try/catch flow**
- [ ] D. Creates an exception

> Correct C. Runs after `try/catch` flow

Q5. Which **method displays an error in the console**?
- [ ] A. `console.log()`
- [x] B. **`console.error()`**
- [ ] C. `console.write()`
- [ ] D. `console.print()`

> Correct B. `console.error()`

Q6. What is **the first argument in Node.js error-first callbacks**?
- [ ] A. Result
- [x] B. **Error**
- [ ] C. Request
- [ ] D. Response

> Correct B. `Error`

Q7. **How many parameters does Express error-handling middleware have**?
- [ ] A. 2
- [ ] B. 3
- [x] C. **4**
- [ ] D. 5

> Correct C. 4

Q8. **What happens when an awaited Promise rejects inside `try`**?
- [ ] A. It is ignored
- [x] B. **Control moves to `catch` if one applies**
- [ ] C. The process always exits
- [ ] D. It becomes fulfilled

> Correct B. Control moves to catch if one applies

Q9. Which **keyword creates an error object**?
- [x] A. **`new Error()`**
- [ ] B. `new Exception()`
- [ ] C. `hrow ErrorClass()`
- [ ] D. `error.create()`

> Correct A. `new Error()`

Q10. What does **debugger do**?
- [ ] A. Deletes errors
- [x] B. **Pauses execution when debugging tools are active**
- [ ] C. Automatically fixes code
- [ ] D. Restarts JavaScript

> Correct B. Pauses execution when debugging tools are active

---

</details>


---

### JavaScript DOM, Browser APIs, and JSON

<details>
  <summary> Contents </summary>

These topics are important for frontend because JavaScript uses the DOM to interact with HTML elements, respond to user actions, and update web pages dynamically.

</details>

<details>
  <summary> 1. <b> What is the DOM? </b> </summary>

<br/>

> DOM stands for **Document Object Model**.

The browser converts an HTML document into a tree-like structure of objects. <br/>
JavaScript can access and modify these objects.

Consider this HTML:
```html
<!DOCTYPE html>
<html>
      <head>
            <title> My Website </title>
      </head>
      <body>
            <h1 id="heading"> Hello World </h1>
            <p> Welcome to JavaScript. </p>
      </body>
</html>
```

The browser represents it approximately like this:

<img width="372" height="220" alt="image" src="https://github.com/user-attachments/assets/73df883b-f823-4427-8401-c6c1c4a8a9fd" />


JavaScript can use the DOM to:
- Change HTML content.
- Change CSS styles.
- Add or remove elements.
- Respond to clicks and keyboard input.

> The DOM is a programming interface that represents an HTML document as a tree of objects, allowing JavaScript to dynamically access and modify webpage content and structure.

---

</details>

<details>
  <summary> 2. <b> Selecting HTML Elements </b> </summary>

<br/>

JavaScript provides several methods to select HTML elements.

Suppose we have:
```html
<h1 id="title"> Hello </h1>

<p class="message"> Welcome </p>
<p class="message"> Learn JavaScript </p>
```

Important selection methods
| Method	                   | Purpose                                 |
|----------------------------|-----------------------------------------|
| `getElementById()`	       | Selects an element by ID                |
| `getElementsByClassName()` | Selects elements by class               |
| `getElementsByTagName()`	 | Selects elements by tag                 |
| `querySelector()`	         | Selects the first matching CSS selector |
| `querySelectorAll()`	     | Selects all matching CSS selectors      |

Examples:
```js
// Select by ID
let title = document.getElementById("title");

// Select by class
let messages = document.getElementsByClassName("message");

// Select by tag
let paragraphs = document.getElementsByTagName("p");

// Select first matching CSS selector
let firstMessage = document.querySelector(".message");

// Select all matching CSS selectors
let allMessages = document.querySelectorAll(".message");
```

Important distinction:
- `querySelector()` returns the first matching element.
- `querySelectorAll()` returns a static NodeList of all matching elements.
- `getElementsByClassName()` returns a live HTMLCollection.

---

</details>

<details>
  <summary> 3. <b> Changing HTML Content </b> </summary>

<br/>

Two commonly used properties are `innerHTML` and `textContent`.

```html
<h1 id="heading"> Hello World </h1>
```
```js
let heading = document.getElementById("heading");

heading.textContent = "Welcome to JavaScript";
```
Output on webpage:
```
Welcome to JavaScript
```

#### Difference between `innerHTML` and `textContent`:

```js
heading.innerHTML = "<span> Hello </span>";
```
This interprets the string as HTML.

```js
heading.textContent = "<span> Hello </span>";
```
This displays the literal text: 
`<span> Hello </span>`


`Security tip` <br/>
Avoid inserting untrusted user input through `innerHTML`, because it can introduce Cross-Site Scripting (XSS) vulnerabilities. Prefer `textContent` for plain text.

---

</details>

<details>
  <summary> 4. <b> Changing CSS Using JavaScript </b> </summary>

<br/>

We can dynamically change the style of an HTML element.

```html
<h1 id="heading"> Hello World </h1>
```

```js
let heading = document.getElementById("heading");

heading.style.color = "blue";
heading.style.backgroundColor = "yellow";
heading.style.fontSize = "30px";
```
We can also manage CSS classes:
```js
heading.classList.add("active");
heading.classList.remove("active");
heading.classList.toggle("active");
heading.classList.contains("active");
```

**What is the difference between `className` and `classList`?**
- `className` accesses or replaces the complete class attribute string.
- `classList` provides methods to add, remove, toggle and check individual classes.

---

</details>

<details>
  <summary> 5. <b> Creating and Removing HTML Elements </b> </summary>

<br/>

JavaScript can create HTML elements dynamically.
```js
let newParagraph = document.createElement("p");

newParagraph.textContent = "This is a new paragraph.";

document.body.appendChild(newParagraph);
```

To remove an element:
```js
let element = document.getElementById("heading");

element.remove();
```

Other useful methods:
- `append()` - adds nodes or text at the end.
- `prepend()` - adds nodes or text at the beginning.
- `appendChild()` - adds a node at the end.
- `remove()` - removes an element.


---

</details>

<details>
  <summary> 6. <b> JavaScript Events </b> </summary>

<br/>

An event is an action that happens in the browser.

Examples:
- Mouse click
- Keyboard press
- Form submission
- Input change
- Page loading

Using `addEventListener()`
```html
<button id="btn"> Click Me </button>
```
```js
let button = document.getElementById("btn");

button.addEventListener("click", function() {
    console.log("Button clicked!");
});
```
The function executes when the button is clicked.

Common events
| Event	     |   Description                     |
|------------|-----------------------------------|
| click	     | Mouse click                       |
| dblclick	 | Double click                      |
| mouseover	 | Mouse enters an element           |
| mouseout	 | Mouse leaves an element           |
| keydown	   | Key is pressed                    |
| keyup	     | Key is released                   |
| input	     | Input value changes               |
| change	   | A value is committed/changed      |
| submit	   | Form is submitted                 |
| load	     | Resource or page finishes loading |


#### Event Object

```js
button.addEventListener("click", function(event) {
    console.log(event.target);
    console.log(event.type);
});
```
- `event.target` identifies the element where the event originated.
- `event.type` identifies the event type.


#### Event Bubbling

When an event occurs on a child element, it normally propagates upward through its parent elements.

<img width="442" height="132" alt="image" src="https://github.com/user-attachments/assets/dd55fd94-bf99-4255-9bbb-b4d7590f8fa6" />

Example:
```js
document.getElementById("parent")
    .addEventListener("click", () => {
        console.log("Parent clicked");
    });

document.getElementById("child")
    .addEventListener("click", () => {
        console.log("Child clicked");
    });
```

Clicking the child normally produces:
```
Child clicked
Parent clicked
```

To stop propagation:
```js
event.stopPropagation();
```

---

</details>

<details>
  <summary> 7. <b> Event Delegation </b> </summary>

<br/>

Event delegation means attaching one event listener to a parent element instead of attaching separate listeners to every child.

```html
<ul id="list">
    <li> Apple </li>
    <li> Banana </li>
    <li> Mango </li>
</ul>
```
```js
document.getElementById("list")
    .addEventListener("click", function(event) {

        if (event.target.matches("li")) {
            console.log(event.target.textContent);
        }
    });
```
This technique is particularly useful when elements are added dynamically.

**Why use event delegation?** <br/>
Because it reduces the number of event listeners and can handle dynamically added child elements.


---

</details>

<details>
  <summary> 8. <b> Preventing Default Browser Behavior </b> </summary>

<br/>

Some HTML elements have default browser behavior.

For example:
- Clicking a link navigates to another page.
- Submitting a form may reload the page.

Use `event.preventDefault()` to stop the default behavior.
```js
form.addEventListener("submit", function(event) {
    event.preventDefault();

    console.log("Form submitted without page reload");
});
```

Remember:
- `preventDefault()` stops the default browser action.
- `stopPropagation()` stops event propagation.

---

</details>

<details>
  <summary> 9. <b> What is JSON? </b> </summary>

<br/>

> JSON stands for **JavaScript Object Notation**.

It is a lightweight text format used to exchange data between applications, especially between frontend and backend systems.

Example:
```json
{
    "name": "Rahul",
    "age": 25,
    "city": "Patna",
    "skills": ["HTML", "CSS", "JavaScript"]
}
```
JSON looks similar to a JavaScript object, but it is a text-based data format.


#### `JSON.stringify()`

Converts a JavaScript value into a JSON string.
```js
let student = {
    name: "Rahul",
    age: 25
};

let jsonData = JSON.stringify(student);

console.log(jsonData);
console.log(typeof jsonData);

/* Output:
{"name":"Rahul","age":25}
string
*/
```

#### `JSON.parse()`

Converts a valid JSON string into a JavaScript value.
```js
let jsonData = '{"name":"Rahul","age":25}';

let student = JSON.parse(jsonData);

console.log(student.name);
console.log(student.age);

/* Output:
Rahul
25
*/
```

#### Difference between JSON and JavaScript Objects

| JavaScript Object	                | JavaScript JSON                  |
|-----------------------------------|----------------------------------|
| JavaScript data structure	        | Text-based data format           |
| Keys can be unquoted identifiers	| Keys must use double quotes      |
| Can contain functions	            | Cannot represent functions       |
| Can contain undefined	            | No undefined value               |
| Can contain Date objects	        | Dates are represented as strings |

---

</details>

<details>
  <summary> 10. <b> Browser Storage APIs </b> </summary>

<br/>

Browsers provide storage mechanisms to save information on the client side.

Three important concepts:
| Feature	                              | localStorage	  | sessionStorage	       | Cookies                       |
|---------------------------------------|-----------------|------------------------|-------------------------------|
| Lifetime	                            | Until cleared	  | Until tab session ends | Depends on expiry             |
| Storage	                              | Browser origin	| Browser tab/session	   | Browser                       |
| Sent automatically with HTTP requests	| No	            | No	                   | Yes, depending on domain/path |
| Typical use	        | Persistent preferences	Temporary session data	           | Session/authentication data   |


**localStorage**
```js
localStorage.setItem("username", "Rahul");

let name = localStorage.getItem("username");

console.log(name);

localStorage.removeItem("username");

// Clear all local storage for this origin
localStorage.clear();
```


**sessionStorage**
```js
sessionStorage.setItem("course", "JavaScript");

console.log(sessionStorage.getItem("course"));
```

**Important: Store Objects**

Storage APIs store strings. Convert objects using JSON:
```js
let user = {
    name: "Rahul",
    age: 25
};

// Store
localStorage.setItem("user", JSON.stringify(user));

// Retrieve
let savedUser = JSON.parse(localStorage.getItem("user"));

console.log(savedUser.name);
```

**Security point**: <br/>
Do not store sensitive authentication tokens in localStorage without understanding the XSS risks. <br/> 
Cookies with appropriate `HttpOnly`, `Secure`, and `SameSite` settings are often preferred for session credentials.

---

</details>

<details>
  <summary> 11. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is the DOM**?  <br/>
Ans: The DOM is a tree-like representation of an HTML document that allows JavaScript to access and modify webpage elements.

Q2. **Difference between `innerHTML` and `textContent`?**  <br/>
Ans: `innerHTML` parses HTML markup, whereas `textContent` treats content as plain text.

Q3. **Difference between `querySelector()` and `querySelectorAll()`?**  <br/>
Ans: `querySelector()` returns the first matching element. <br/>
`querySelectorAll()` returns a static NodeList containing all matching elements.

Q4. What is **event bubbling**?  <br/>
Ans: Event bubbling is the propagation of an event from the target element upward through its ancestors.

Q5. What is **event delegation**?  <br/>
Ans: It is a technique where a parent element handles events originating from its child elements.

Q6. **Difference between `JSON.stringify()` and `JSON.parse()`?**   <br/>
Ans: `stringify()` converts JavaScript data into a JSON string. <br/>
`parse()` converts JSON text into a JavaScript value.

Q7. **Difference between localStorage and sessionStorage**?   <br/>
Ans: localStorage persists until cleared, while sessionStorage is generally limited to the lifetime of a page session in a tab.

---

</details>

<details>
  <summary> 12. <b> Coding Practice </b> </summary>

<br/>

**Exercise 1 - DOM Selection**

Given:
```html
<h1 id="heading"> Hello World </h1>
```
Write JavaScript to:
1. Select the heading.
2. Change its text to `"Welcome to JavaScript"`.
3. Change its color to blue.

```js
let heading = document.getElementById("heading");

heading.textContent = "Welcome to JavaScript";

heading.style.color = "blue";
```
Here:
1. `getElementById("heading")` selects the heading element.
2. `textContent` changes its text.
3. `style.color` changes its text color to blue.

Result on webpage:

<img width="337" height="57" alt="image" src="https://github.com/user-attachments/assets/79788691-7d4c-499a-b288-59c4c70b4d15" />


**Exercise 2 - Events**

Given:
```html
<button id="btn"> Click Me </button>
```
Write JavaScript to display `"Button clicked!"` in the console whenever the button is clicked.
```js
let button = document.getElementById("btn");

button.addEventListener("click", function() {
    console.log("Button clicked!");
});
```
Output when the button is clicked:
```
Button clicked!
```
Here:
- `getElementById()` selects the button.
- `addEventListener()` attaches a click event.
- The callback function executes whenever the button is clicked.

**Exercise 3 - JSON**

Convert this JavaScript object into a JSON string and then convert it back into a JavaScript object.
```js
let student = {
    name: "Amit",
    age: 22,
    course: "Computer Science"
};
```
Solution:
```js
// Convert JavaScript object into JSON string
let jsonData = JSON.stringify(student);

console.log(jsonData);
console.log(typeof jsonData);

// Convert JSON string back into JavaScript object
let newStudent = JSON.parse(jsonData);

console.log(newStudent.name);
console.log(newStudent.age);
console.log(newStudent.course);
```
```
{"name":"Amit","age":22,"course":"Computer Science"}
string
Amit
22
Computer Science
```
Remember:
- `JSON.stringify()` -> Object to JSON string.
- `JSON.parse()` -> JSON string to JavaScript value.


**Exercise 4 - localStorage**

Write JavaScript to:
1. Store username `"Rahul"` in localStorage.
2. Retrieve the username.
3. Print it in the console.

```js
// Store username
localStorage.setItem("username", "Rahul");

// Retrieve username
let username = localStorage.getItem("username");

// Print username
console.log(username);
```
Output:
```
Rahul
```
Here:
| Method	        | Purpose                          |
|-----------------|----------------------------------|
| `setItem()`	    | Stores data                      |
| `getItem()`	    | Retrieves data                   |
| `removeItem()`	| Removes a particular item        |
| `clear()`	      | Removes all data for that origin |

> Note: This code must run in a browser environment, not directly in Node.js.



**Exercise 5 - Output-Based Question**

What will be the output?
```js
let parent = document.createElement("div");
let child = document.createElement("button");

parent.appendChild(child);

parent.addEventListener("click", () => {
    console.log("Parent");
});

child.addEventListener("click", () => {
    console.log("Child");
});

child.click();
```
Output:
```
Child
Parent
```
Step-by-step explanation:
1. A `div` element is created as the parent.
2. A `button` element is created as the child.
3. `appendChild() `places the button inside the div.
4. A click listener is attached to the parent.
5. Another click listener is attached to the child.
6. `child.click()` triggers a click event on the button.
7. The child's listener executes first.
8. The event bubbles upward to the parent, so its listener executes next.


**Event Bubbling**

<img width="132" height="157" alt="image" src="https://github.com/user-attachments/assets/ca3968fb-2966-4d6f-879f-a05f8693c3b7" />


---

</details>


<details>
  <summary> 13. <b> Quiz: Javascript DOM </b> </summary>

<br/>


Q1. What does **DOM stand for**?
- [ ] A. Data Object Model
- [x] B. **Document Object Model**
- [ ] C. Document Oriented Model
- [ ] D. Data Oriented Method

> ***DOM stands for Document Object Model***.

Q2. Which **method selects the first matching CSS selector**?
- [ ] A. `querySelectorAll()`
- [ ] B. `getElementsByClassName()`
- [x] C. **`querySelector()`**
- [ ] D. `getElementById()`

> ***`querySelector()` returns the first matching element**.

Q3. Which **property inserts and parses HTML markup**?
- [ ] A. `textContent`
- [x] B. **`innerHTML`**
- [ ] C. `innerText`
- [ ] D. `value`

> ***`innerHTML` parses the assigned string as HTML***.

Q4. Which **method adds an event listener**?
- [ ] A. `attachEventOnly()`
- [x] B. **`addEventListener()`**
- [ ] C. `eventAdd()`
- [ ] D. `onEvent()`

> ***`addEventListener()` registers an event handler***.

Q5. What is **event bubbling**?
- [ ] A. Event moves from parent to child
- [x] B. **Event moves from target to ancestors**
- [ ] C. Event is deleted
- [ ] D. Event is prevented

> ***Bubbling propagates from the event target upward through ancestors***.

Q6. Which **method prevents default browser behavior**?
- [ ] A. `stopPropagation()`
- [x] B. **`preventDefault()`**
- [ ] C. `stopEvent()`
- [ ] D. `cancelBubble()`

> **`preventDefault()` cancels the default action**.

Q7. What does **`JSON.stringify()` do**?
- [ ] A. Converts JSON string into object
- [x] B. **Converts JavaScript value into JSON string**
- [ ] C. Deletes an object
- [ ] D. Creates an HTML element

> ***`JSON.stringify()` serializes a JavaScript value into JSON text***.

Q8. Which **storage persists until explicitly cleared or otherwise removed**?
- [ ] A. sessionStorage
- [x] B. **localStorage**
- [ ] C. Temporary storage
- [ ] D. DOM storage only

> ***localStorage persists across browser sessions until cleared or removed***.

Q9. What does **`querySelectorAll()` return**?
- [ ] A. A single element
- [ ] B. An array
- [x] C. **A static NodeList**
- [ ] D. A string

> `querySelectorAll()` returns a static NodeList.

Q10. What is event delegation?
- [ ] A. Adding listeners to every child
- [x] B. **Using a parent listener to handle child events**
- [ ] C. Removing all event listeners
- [ ] D. Stopping event bubbling

> ***A parent listener can handle bubbled events from matching descendants***.

---

</details>

---



