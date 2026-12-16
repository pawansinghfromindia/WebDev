
## React - Frontend Development

<img width="230" height="70" alt="image" src="https://github.com/user-attachments/assets/aff8686e-5212-41c5-b2f8-8e74c4ceabe8" />


### 1. Introduction to React and How It Works

<details>
  <summary> Contents </summary>

> JavaScript knowledge is important and prerequisite here because React uses JavaScript to build interactive user
 interfaces.

- What React is and why it is used.
- What components are.
- What JSX is and its rules.
- What the Virtual DOM is.
- What reconciliation means.
- The difference between React and ReactDOM.

</details>

<details>
  <summary> 1. <b> What is ReactJS? </b> </summary>

<br/>

> ReactJS is ***a JavaScript library used to build user interfaces (UI), especially for web applications***.

It was developed by **Meta (formerly Facebook)**.

React **helps developers build reusable UI components and manage changing data efficiently**.

Examples of applications that use React include:
- Facebook
- Instagram
- Netflix
- Airbnb


| <img width="431" height="252" alt="image" src="https://github.com/user-attachments/assets/e6626031-a54a-4b65-9cd7-b43bb9772c1d" />|<img width="431" height="252" alt="image" src="https://github.com/user-attachments/assets/5725ba8f-ffcd-4cce-8a66-46a975a5b723" />|
| :------: | :------: |


> "React is an open-source JavaScript library developed by Meta for building fast, interactive, and reusable user
interfaces using a component-based architecture."

---
</details>
<!------------------------------->


<details>
  <summary> 2. <b> Why do we use React? </b> </summary>

<br/>

Imagine building a shopping website using only HTML, CSS, and JavaScript.

We need to manage:
- Product lists
- Shopping cart
- User login
- Search functionality
- Product details
- Price calculations

As the application grows, manually updating HTML elements and managing UI changes becomes difficult.

React makes this easier through components and state management.

**Without React vs With React**
| Without React	                        | With React                |
|---------------------------------------|---------------------------|
| Manual DOM updates	                  | React manages UI updates  |
| Difficult to reuse                    | UI	Reusable components   |
| UI logic can become scattered	        | Component-based structure |
| Manual synchronization of UI and data	| Declarative UI rendering  |

---
</details>
<!------------------------------->


<details>
  <summary> 3. <b> What are Components? </b> </summary>

<br/>

> A component is **an independent, reusable piece of UI**.

For example, a shopping website might have:

Each component can have its own logic and appearance.

<img width="665" height="226" alt="image" src="https://github.com/user-attachments/assets/f9f4fc68-c290-4463-a242-b0a407862a0e" />


#### Creating our first React component

```js
function Welcome() {
    return <h1>Hello, React!</h1>;
}

export default Welcome;
```
Here:
- `function Welcome()` creates a component.
- `return` specifies what the component displays.
- `<h1>` is JSX.
- `export default` makes the component available to other files.

> Important: React component names should start with a capital letter.

---
</details>
<!------------------------------->


<details>
  <summary> 4. <b> What is JSX? </b> </summary>

<br/>

> JSX stands for **JavaScript XML**.

It is a syntax extension that allows you to write HTML-like markup inside JavaScript.

Example:
```js
function App() {
    const name = "Rahul";

    return (
        <div>
            <h1>Hello {name}</h1>
            <p>Welcome to ReactJS</p>
        </div>
    );
}
```
Output:
```
Hello Rahul
Welcome to ReactJS
```

#### Important JSX rules

**Rule 1: Return a single parent element**

Incorrect:
```js
return (
    <h1> Hello </h1>
    <p> Welcome </p>
);
```
Correct:
```js
return (
    <div>
        <h1> Hello </h1>
        <p> Welcome </p>
    </div>
);
```
Alternatively, use a React Fragment:
```js
return (
    <>
        <h1> Hello </h1>
        <p> Welcome </p>
    </>
);
```

**Rule 2: Use `className` instead of `class`**
```js
<h1 className="title"> Hello React </h1>
```


**Rule 3: Close all tags**
```js
<img src="photo.jpg" alt="Photo" />
<input type="text" />
```

**Rule 4: Use curly braces for JavaScript expressions**
```js
const age = 25;

return <h1> My age is {age} </h1>;
```


---
</details>
<!------------------------------->


<details>
  <summary> 5. <b> How Does React Work? </b> </summary>

<br/>

React uses a declarative approach.

Instead of manually telling the browser how to update every DOM element, you describe what the UI should look like 
for the current data.

When data changes, React renders the component again and updates the necessary DOM changes.

#### Understanding the process

<img width="777" height="407" alt="image" src="https://github.com/user-attachments/assets/a5c4cc6a-d1c7-466a-a01a-6a0b1540f737" />


#### What is the Virtual DOM?

The Virtual DOM is a lightweight, in-memory representation of the UI maintained by React.

When a component renders:
1. React creates or calculates a new UI representation.
2. React compares it with the previous representation as part of its reconciliation process.
3. React determines which actual DOM changes are needed.
4. React commits those changes to the DOM.


> The Virtual DOM is an in-memory representation of the UI. <br/>
> React uses reconciliation to determine the necessary changes between renders and commits the required updates to
the actual DOM.

Note: **React's rendering and reconciliation process is more sophisticated than simply comparing two complete 
DOM trees.**


---
</details>
<!------------------------------->


<details>
  <summary> 6. <b> React vs JavaScript </b> </summary>

<br/>

| JavaScript	                    | React                             |
|---------------------------------|-----------------------------------|
| Programming language	          | JavaScript UI library             |
| Can manipulate DOM directly	    | Provides declarative UI rendering |
| Can build frontend applications	| Helps organize UI into components |
| Does not require React	        | Requires JavaScript knowledge     |

---
</details>
<!------------------------------->


<details>
  <summary> 7. <b> React vs ReactDOM </b> </summary>

<br/>

- **React**: Provides APIs for creating components, elements, and managing React UI logic.
- **ReactDOM**: Connects React to the browser DOM and handles rendering in web applications.

For example:
```js
import React from "react";
import { createRoot } from "react-dom/client";

function App() {
    return <h1> Hello React! </h1>;
}

createRoot(document.getElementById("root"))
    .render(<App />);
```
Here, `createRoot()` and `.render()` come from ReactDOM.

---
</details>
<!------------------------------->


<details>
  <summary> 8. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is React?**  <br/>
Ans: React is a JavaScript library for building reusable and interactive user interfaces.

Q2. **What is JSX?**  <br/>
Ans: JSX is a JavaScript syntax extension that allows developers to write HTML-like markup inside JavaScript.

Q3. **What is a component?**  <br/>
Ans: A component is a reusable, independent piece of UI.

Q4. What is the **Virtual DOM**?  <br/>
Ans: It is an in-memory representation of the UI that React uses during rendering and reconciliation.

Q5. **What is reconciliation?**  <br/>
Ans: Reconciliation is the process React uses to determine what changes are needed between UI renders.

Q6. **Is React a framework or a library**?  <br/>
Ans: React is a JavaScript library.

Q7. **Why should component names start with capital letters**?  <br/>
Ans: Capitalized JSX tags are treated as React component references, while lowercase tags are treated as 
built-in HTML elements.

---
</details>
<!------------------------------->


<details>
  <summary> 9. <b> Coding Practice </b> </summary>

<br/>

**Exercise 1 - Create a component**

Create a React component called `Student` that displays:
```
Name: Rahul
Course: Computer Science
```

Requirement: Create a component named `Student` that displays the student's name and course.
```js
function Student() {
    return (
        <div>
            <h2> Name: Rahul </h2>
            <p> Course: Computer Science </p>
        </div>
    );
}

export default Student;
```
Output:
```
Name: Rahul
Course: Computer Science
```

<img width="300" height="80" alt="image" src="https://github.com/user-attachments/assets/c420300e-8baf-4789-8530-11a15fc8e975" />

Here:
- `function Student()` creates a functional component.
- JSX describes the UI.
- `return` specifies what the component displays.
- `export default Student` allows other files to import it.

To use this component inside `App`:
```js
import Student from "./Student";

function App() {
    return <Student />;
}

export default App;
```



**Exercise 2 - JSX expressions**

Create a component that:
- Declares a variable `name = "Amit"`.
- Declares a variable `age = 22`.
- Displays both values using JSX.

Solution:
```js
function App() {
    const name = "Amit";
    const age = 22;

    return (
        <div>
            <h1> Name: {name} </h1>
            <p> Age: {age} </p>
        </div>
    );
}

export default App;
```
Output:
```
Name: Amit
Age: 22
```

<img width="302" height="80" alt="image" src="https://github.com/user-attachments/assets/31a75388-f2b2-467d-b3f3-ab4b30053acb" />


Here: <br/>
In JSX, curly braces `{}` allow us to write JavaScript expressions.

For example:
```js
<h1> {name} </h1>
<p> {age + 5} </p>
```
The second expression displays `27`.

> JSX supports JavaScript expressions inside curly braces, but not arbitrary statements such as if or for directly.

**Exercise 3 - JSX correction**

Identify and correct the mistakes:
```js
function App() {
    return (
        <h1 class="title"> Hello </h1>
        <p> Welcome to React </p>
    );
}
```

There are two mistakes:
1. JSX requires a single parent element (or a Fragment) around adjacent elements.
2. Use `className` instead of `class`.

Correct solution:
```js
function App() {
    return (
        <div>
            <h1 className="title"> Hello </h1>
            <p> Welcome to React </p>
        </div>
    );
}

export default App;
```

Alternatively, use a React Fragment:
```js
function App() {
    return (
        <>
            <h1 className="title"> Hello </h1>
            <p> Welcome to React </p>
        </>
    );
}
```

> A Fragment groups multiple JSX elements without adding an extra DOM element.


**Exercise 4 - Output prediction**

What will this component display?
```js
function App() {
    const a = 10;
    const b = 20;

    return <h1> Total: {a + b} </h1>;
}
```
Output:
```
Total: 30
```
Step-by-step execution:
1. `a` is assigned `10`.
2. `b` is assigned `20`.
3. JSX evaluates `{a + b}`.
4. JavaScript calculates `10 + 20 = 30`.
5. React displays `Total: 30`.

---
</details>
<!------------------------------->

<details>
  <summary> 10. <b> Quiz: React Fundamentals </b> </summary>

<br/>

Q1. **React is primarily used for**:
- [ ] A. Database management
- [x] B. **Building user interfaces**
- [ ] C. Operating systems
- [ ] D. Server hardware

> ***React is a JavaScript library for building user interfaces***.

Q2. **Who developed React**?
- [ ] A. Google
- [ ] B. Microsoft
- [x] C. **Meta**
- [ ] D. Amazon

> React was originally **developed at Facebook, now Meta**.

Q3. What does **JSX stand for**?
- [x] A. **JavaScript XML**
- [ ] B. Java Syntax Extension
- [ ] C. JavaScript Extension
- [ ] D. JSON XML

> ***JSX stands for JavaScript XML***.

Q4. Which is **a valid React component name**?
- [ ] A. `student`
- [x] B. **`Student`**
- [ ] C. `123Student`
- [ ] D. `student-component`

> ***React component names should start with a capital letter**.

Q5. **Which attribute is used instead of HTML class in JSX**?
- [ ] A. `class`
- [x] B. **`className`**
- [ ] C. `cssClass`
- [ ] D. `styleClass`

> ***Use `className` in JSX**.

Q6. What is the **Virtual DOM**?
- [ ] A. A physical server
- [x] B. **An in-memory UI representation**
- [ ] C. A database
- [ ] D. A CSS framework

> ***The Virtual DOM is an in-memory representation of the UI***.

Q7. **Which package provides `createRoot()` for browser rendering**?
- [ ] A. React
- [x] B. **ReactDOM**
- [ ] C. Express
- [ ] D. Node.js

> **`createRoot()` is provided by react-dom/client**.

Q8. **What is reconciliation**?
- [ ] A. Creating a database
- [x] B. **Comparing UI renders to determine changes**
- [ ] C. Writing CSS
- [ ] D. Installing React

> ***Reconciliation determines the required UI changes between renders***.

Q9. **How do you embed a JavaScript expression in JSX**?
- [ ] A. Parentheses only
- [x] B. **Curly braces**
- [ ] C. Square brackets
- [ ] D. Quotation marks

> Use ***curly braces to embed JavaScript expressions in JSX***.

Q10. **React is**:
- [ ] A. A programming language
- [ ] B. **A JavaScript library**
- [ ] C. A database
- [ ] D. A browser

> ***React is a JavaScript library, not a programming language***.


</details>
<!------------------------------->


---

### 2. React Environment Setup - Vite, project structure, components, and running First React Application

<details>
  <summary> Contents </summary>

By the end, we'll be able to:
1. Set up a React development environment.
2. Create a React project using Vite.
3. Understand the folder and file structure.
4. Create and use React components.
5. Run your first React application.
6. Understand how React renders components in the browser.

We'll use **Windows 11 + VS Code**, with the terminal commands suitable for our setup.

</details>

<details>
  <summary> 1. <b> What do we need to install? </b> </summary>

<br/>


**1. Node.js** <br/>
Allows JavaScript to run outside the browser. It also provides npm. <br/>
Website: [nodejs.org](https://nodejs.org/)
| <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/c670e63f-a921-4986-af67-916422360ec2" /> |
| :------: |

**2. Visual Studio Code** <br/>
Code editor for writing and managing React projects. <br/>
Website: [code.visualstudio.com](https://code.visualstudio.com/)
| <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/b321349f-77a7-452d-8ee3-005e9aed739b" /> |
| :-------: |



**3. Vite**  <br/>
A modern frontend development tool that provides a development server and production build process. <br/>
Website: [vite.dev](https://vite.dev/) 
| <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/4bd25e90-2e01-43d5-87c0-11dbedeeda29" /> |
| :------: |


#### Check whether Node.js and npm are installed

Open the VS Code terminal:

Shortcut: `Ctrl + `` (backtick) <br/>
Run:
```bash
node -v
```
Then:
```bash
npm -v
```
If both commands display version numbers, we're ready.

If they are not recognized, install Node.js from its official website and reopen the terminal.


---
</details>
<!------------------------------->


<details>
  <summary> 2. <b> What is npm? </b> </summary>

<br/>

> npm stands for **Node Package Manager**.

It is used to install, manage, and run JavaScript packages and project scripts.

For example:
```bash
npm install react
```
This installs React into our project.

**Some useful npm commands:**
| Command	                     | Purpose                       |
|------------------------------|-------------------------------|
| `npm init`	                 | Creates a package.json file   |
| `npm install`	               | Installs project dependencies |
| `npm install package-name`	 | Installs a package            |
| `npm run dev`	               | Runs the development script   |
| `npm run build`	             | Creates a production build    |
| `npm uninstall package-name` | Removes a package             |

---
</details>
<!------------------------------->


<details>
  <summary> 3. <b> What is Vite? </b> </summary>

<br/>

**Vite is a frontend build tool used to develop and build modern web applications.**

**Why use Vite with React?**
- Fast development server.
- Fast startup.
- Hot Module Replacement (HMR).
- Supports modern JavaScript and JSX through its tooling.
- Creates optimized production builds.


> Vite is a **modern frontend build tool that provides a fast development server and production build process**. <br/>
> It is commonly used **to create React applications**.

---
</details>
<!------------------------------->


<details>
  <summary> 4. <b> Creating First React Project </b> </summary>

<br/>

We follow these steps in VS Code.

**Step 1: Open the terminal**

Navigate to the folder where you want to create your project.

For example:
```bash
cd Desktop
```

**Step 2: Create the React application**

Run:
```bash
npm create vite@latest my-react-app -- --template react
```
Here:
- `npm create vite@latest` starts the Vite project generator.
- `my-react-app` is your project name.
- `--template react` selects the React JavaScript template.


**Step 3: Enter the project folder**

```bash
cd my-react-app
```

**Step 4: Install dependencies**

```bash
npm install
```

**Step 5: Start the development server**

```bash
npm run dev
```

Vite will show a local address, commonly:
```
http://localhost:5173/
```
Open the displayed address in the browser.

```js
<AsyncImage query="Vite React starter template localhost browser page screenshot" aspectRatio="16:9" width="100%"/>

<badge color="success"> Milestone 1 </badge> Our first React application is running!
```

<AsyncImage query="Vite React starter template localhost browser page screenshot" aspectRatio="16:9" width="100%"/>

<badge color="success"> Milestone 1 </badge> Our first React application is running!

---
</details>
<!------------------------------->


<details>
  <summary> 5. <b> Understand the React Project Structure </b> </summary>

<br/>

After creating the project, open the `my-react-app` folder in VS Code.

We'll see a structure similar to this:

```html
<box border radius="lg" padding={3} gap={2}>
  <row align="center" gap={2}>
    <icon name="folder" color="#D6A64F"/> **my-react-app/**
  </row>
  <box padding={{left:4}} gap={2}>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A64F"/> **node_modules/**
      <text color="secondary" size="xs">Installed packages</text>
    </row>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A64F"/> **public/**
      <text color="secondary" size="xs">Static assets</text>
    </row>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A64F"/> **src/**
    </row>
    <box padding={{left:4}} gap={2}>
      <row align="center" gap={2}>
        <icon name="file-code" color="success"/> **App.jsx**
        <text color="secondary" size="xs">Main application component</text>
      </row>
      <row align="center" gap={2}>
        <icon name="file-code" color="success"/> **App.css**
        <text color="secondary" size="xs">Component styles</text>
      </row>
      <row align="center" gap={2}>
        <icon name="file-code" color="success"/> **index.css**
        <text color="secondary" size="xs">Global styles</text>
      </row>
      <row align="center" gap={2}>
        <icon name="file-code" color="success"/> **main.jsx**
        <text color="secondary" size="xs">React entry point</text>
      </row>
    </box>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/> **index.html**
      <text color="secondary" size="xs">HTML entry document</text>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/> **package.json**
      <text color="secondary" size="xs">Project metadata and scripts</text>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/> **package-lock.json**
      <text color="secondary" size="xs">Dependency lockfile</text>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/> **vite.config.js**
      <text color="secondary" size="xs">Vite configuration</text>
    </row>
  </box>
</box>
```

Let's understand the important files.

<details>
  <summary> 1. package.json </summary>


#### 1. `package.json`

This file contains project information, dependencies, and scripts.

Example:
```json
{
  "name": "my-react-app",
  "version": "0.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "...",
    "react-dom": "..."
  },
  "devDependencies": {
    "vite": "..."
  }
}
```

Important sections:
- `dependencies`: Packages required by the application at runtime.
- `devDependencies`: Packages mainly needed during development and building.
- `scripts`: Commands we can run using npm.

For example:
```bash
npm run dev
```
Runs the dev script, which executes Vite.

</details>

<details>
  <summary> 2. index.html </summary>

#### 2. `index.html`

This is the HTML document loaded by the browser.

A simplified version:
```index.html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title> My React App </title>
  </head>
  <body>
    <div id="root"> </div>
    <script type="module" src="/src/main.jsx"> </script>
  </body>
</html>
```
We can notice: 
```html
<div id="root"> </div>
```
This is the HTML element where our React application will be displayed.

</details>

<details>
  <summary> 3. src/main.jsx </summary>

#### 3. `src/main.jsx`

This is the JavaScript entry point of the React application.
```js
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
    <StrictMode>
        <App />
    </StrictMode>
);
```
Let's understand it:
1. Import React's `StrictMode`.
2. Import `createRoot` from `react-dom/client`.
3. Import the `App` component.
4. Find the HTML element with ID `root`.
5. Create a React root and render the `App` component inside it.

Imp Que: **What is `StrictMode`?** <br/>
Ans: `StrictMode` is a development-only helper that can reveal potential problems in React applications. <br/>
For example, it may intentionally run certain rendering and effect-related checks more than once in development. 
It does not add a visible UI element.

</details>

<details>
  <summary> 4. src/App.jsx </summary>

#### 4. `src/App.jsx`

This is where we usually begin writing our application components.

Example:
```js
function App() {
    return (
        <div>
            <h1> Hello React! </h1>
            <p> My first React application. </p>
        </div>
    );
}

export default App;
```

</details>

---
</details>
<!------------------------------->


<details>
  <summary> 6. <b> Creating our First Custom Components </b> </summary>

<br/>

Now let's build a small student information application.

We'll create three components:
- `Header`
- `Student`
- `Footer`

**Step 1: Create a folder**

Inside `src`, create a folder named `components`.

**Step 2: Create `Header.jsx`**
```js
function Header() {
    return (
        <header>
            <h1> My Student Portal </h1>
        </header>
    );
}

export default Header;
```

**Step 3: Create `Student.jsx`**
```js
function Student() {
    return (
        <div>
            <h2> Student Information </h2>
            <p> Name: Rahul </p>
            <p> Course: Computer Science </p>
        </div>
    );
}

export default Student;
```

**Step 4: Create `Footer.jsx`**
```js
function Footer() {
    return (
        <footer>
            <p> © 2026 Student Portal </p>
        </footer>
    );
}

export default Footer;
```

**Step 5: Update `App.jsx`**
```js
import Header from "./components/Header";
import Student from "./components/Student";
import Footer from "./components/Footer";

function App() {
    return (
        <div>
            <Header />
            <Student />
            <Footer />
        </div>
    );
}

export default App;
```

```
<box border radius="lg" padding={3} gap={2}>
  <title size="lg"> My Student Portal </title>
  <divider color="subtle"/>
  **Student Information**
  Name: Rahul


Course: Computer Science
<spacer/>
<divider color="subtle"/>

  <caption color="secondary"> © 2026 Student Portal </caption>
  <caption color="secondary" textAlign="center"> Illustration of the rendered component layout </caption>
</box>
```

What happened here?
- `App` is the parent component.
- `Header`, `Student`, and `Footer` are child components.
- We imported the child components into `App`.
- We used JSX component tags to display them.

This is called **component composition**.

---
</details>
<!------------------------------->


<details>
  <summary> 7. <b> How Does a React Application Run? </b> </summary>

<br/>

Understand this flow because it is a common topic.

```react
<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Browser requests index.html**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Loads src/main.jsx**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **main.jsx imports App.jsx**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **App renders its child components**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(168,85,247,0.10)" radius="md" padding={3} align="center">
    **React displays the UI in the browser**
  </box>
</box>
```

---
</details>
<!------------------------------->


<details>
  <summary> 8. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is Vite**?  <br/>
Ans: Vite is a frontend build tool that provides a fast development server and optimized production builds.

Q2. **What is npm**?   <br/>
Ans: npm is a package manager used to install and manage JavaScript packages and execute project scripts.

Q3. What is the **purpose of `package.json`**?   <br/>
Ans: It contains project metadata, dependencies, and scripts.

Q4. What is the **purpose of `main.jsx`**?   <br/>
Ans: It is the entry point that creates the React root and renders the main application component.

Q5. What is the **purpose of `App.jsx`**?   <br/>
Ans: It commonly contains the main application component and combines other components.

Q6. **What is `node_modules`**?   <br/>
Ans: It contains installed project packages and their dependencies.

Q7. What is **component composition**?   <br/>
Ans: It is the practice of building larger UI structures by combining smaller reusable components.

Q8. What is **Hot Module Replacement (HMR)**?   <br/>
Ans: HMR updates changed modules in the running development application without requiring a full page reload in
many cases.

Q9. What is the **difference between `npm run dev` and `npm run build`**?   <br/>
Ans: 
- `npm run dev`: Starts the development server.
- `npm run build`: Generates production-ready application files, typically in the dist folder.

---
</details>
<!------------------------------->



<details>
  <summary> 9. <b> Coding Practice </b> </summary>

#### Exercise 1 - Create a React component

Create a component called Teacher that displays:
```text
Teacher Name: Pawan
Subject: Computer Science
Experience: 5 Years
```

Requirement: Create a `Teacher` component displaying the teacher's name, subject, and experience.

Solution: Create a file named `Teacher.jsx` inside the `src/components/` folder.
```js
function Teacher() {
    return (
        <div>
            <h2>Teacher Information</h2>
            <p>Teacher Name: Pawan</p>
            <p>Subject: Computer Science</p>
            <p>Experience: 5 Years</p>
        </div>
    );
}

export default Teacher;
```
Now import it into `App.jsx`:
```js
import Teacher from "./components/Teacher";

function App() {
    return (
        <div>
            <h1>My School Portal</h1>
            <Teacher />
        </div>
    );
}

export default App;
```
Output:
```
My School Portal

Teacher Information
Teacher Name: Raman
Subject: Computer Science
Experience: 5 Years
```

> A component can be created in a separate file, exported, imported, and reused inside another component.

#### Exercise 2 - Component composition

Create three components:
- `Navbar` - displays "My Learning Website".
- `Content` - displays "Welcome to React Learning".
- `Footer` - displays "Thank you for visiting".

Import all three into `App.jsx` and render them.

Requirement: Create three components: `Navbar`, `Content`, and `Footer`.

**Step 1: Create `Navbar.jsx`**
```js
function Navbar() {
    return (
        <nav>
            <h2> My Learning Website </h2>
        </nav>
    );
}

export default Navbar;
```

**Step 2: Create `Content.jsx`**
```js
function Content() {
    return (
        <main>
            <h1> Welcome to React Learning </h1>
        </main>
    );
}

export default Content;
```

**Step 3: Create `Footer.jsx`**
```js
function Footer() {
    return (
        <footer>
            <p> Thank you for visiting </p>
        </footer>
    );
}

export default Footer;
```

**Step 4: Import components into `App.jsx`**
```js
import Navbar from "./components/Navbar";
import Content from "./components/Content";
import Footer from "./components/Footer";

function App() {
    return (
        <div>
            <Navbar />
            <Content />
            <Footer />
        </div>
    );
}

export default App;
```
Output:
```
My Learning Website

Welcome to React Learning


Thank you for visiting
```

Important concept: **Component Composition** <br/>
Here, App combines three smaller components to create a complete page.
```text
App
 ├── Navbar
 ├── Content
 └── Footer
```
This makes applications easier to maintain and reuse.


#### Exercise 3 - Project structure

Answer these questions:
1. What is the purpose of `main.jsx`?  <br/>
Ans: Entry point that creates the React root and renders the application.

2. What is the purpose of `App.jsx`?  <br/>
Ans: Contains the main application component and combines other components.

3. Where are installed packages stored?  <br/>
Ans: `node_modules`

4. Which command starts the Vite development server?  <br/>
Ans: `npm run dev`

5. Which command creates a production build?  <br/>
Ans: `npm run build`

**Imp commands**
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Create production build
npm run build

# Preview production build locally
npm run preview
```



#### Exercise 4 - Output prediction

What will this React component display?
```js
function Header() {
    return <h1> Welcome </h1>;
}

function Content() {
    return <p> Learning React </p>;
}

function App() {
    return (
        <div>
            <Header />
            <Content />
            <Header />
        </div>
    );
}

export default App;
```
Output:
```
Welcome
Learning React
Welcome
```

Step-by-step explanation:
1. `Header` returns an `<h1>` element containing `Welcome`.
2. `Content` returns a `<p>` element containing `Learning React`.
3. `App` renders `Header` first.
4. Then it renders `Content`.
5. Finally, it renders `Header` again.

> A React component can be reused multiple times. Every time `<Header />` appears in the component tree, React renders that component at that position.

---
</details>
<!------------------------------->


<details>
  <summary> 10. <b> Quiz: React Environment Setup </b> </summary>

<br/>

Q1. **Which tool are we using to create the React application**?
- [ ] A. Webpack CLI
- [x] B. **Vite**
- [ ] C. Express
- [ ] D. MongoDB

> ***Vite provides the development server and build tooling.***

Q2. **Which command creates a React project using Vite**?
- [ ] A. `npm install react-app`
- [x] B. **`npm create vite@latest my-app -- --template react`**
- [ ] C. `node create react`
- [ ] D. `npm run react`

> This command scaffolds a React project using Vite's React template.

Q3. Which file is commonly the **React entry point**?
- [ ] A. `App.css`
- [ ] B. `index.html`
- [x] C. **`main.jsx`**
- [ ] D. `package-lock.json`

> ***`main.jsx` creates the React root and renders App.***

Q4. **Where are installed packages stored**?
- [ ] A. public
- [x] B. **`node_modules`**
- [ ] C. src
- [ ] D. dist

> ***`node_modules` contains installed dependencies.***

Q5. **Which command starts the Vite development server**?
- [ ] A. npm run build
- [x] B. **`npm run dev`**
- [ ] C. npm install
- [ ] D. node start

> ***`npm run dev` runs the development script defined in `package.json`.***

Q6. What is the **purpose of `package.json`**?
- [ ] A. Stores only CSS
- [x] B. **Stores project metadata, dependencies and scripts**
- [ ] C. Contains HTML elements
- [ ] D. Stores browser history

> **`package.json` describes the project and its dependencies and scripts**.

Q7. **Which method creates a React root in a browser application**?
- [ ] A. `React.render()`
- [x] B. **`createRoot()`**
- [ ] C. `createComponent()`
- [ ] D. `useRoot()`

> ***`createRoot()` is imported from react-dom/client***.

Q8. **What is component composition**?
- [x] A. **Combining smaller components to build UI**
- [ ] B. Installing packages
- [ ] C. Writing CSS only
- [ ] D. Deleting components

> ***Component composition combines reusable components into larger interfaces***.

Q9. **Which command creates a production build?**
- [ ] A. `npm run dev`
- [x] B. **`npm run build`**
- [ ] C. `npm start`
- [ ] D. `npm create`

> ***`npm run build` generates production-ready output.***

Q10. **What is HMR?**
- [ ] A. HTML Module Rendering
- [ ] B. **Hot Module Replacement**
- [ ] C. High Memory Runtime
- [ ] D. Host Module React

> ***HMR updates changed modules during development without a full page reload in many cases***.


Key concepts to remember
1. Vite is a frontend build tool.
2. `package.json` manages dependencies and scripts.
3. `main.jsx` is the React entry point.
4. `App.jsx `commonly acts as the main application component.
5. Components can be exported and imported between files.
6. Component composition means combining smaller components to build larger interfaces.


</details>
<!------------------------------->


---

### 3. React Components in Depth - Functional Components, Props, Reusability, and Component Communication.



<details>
  <summary> 1. <b> What are React Components? </b> </summary>

<br/>

> **A component is an independent, reusable piece of UI.**

For example, a website might contain:

| <img width="700" height="251" alt="image" src="https://github.com/user-attachments/assets/cff0424d-61a4-4be8-8d93-a3ab15aceb91" /> |
| :--------: |

Each section can be developed as a separate component.

**Creating a functional component** <br/>
In React, a functional component is a JavaScript function that returns JSX.
```js
function Welcome() {
  return <h1> Welcome to React! </h1>;
}

export default Welcome;
```

Use it inside another component:
```js
import Welcome from "./Welcome";

function App() {
  return (
    <div>
      <Welcome />
    </div>
  );
}

export default App;
```

Important rules:
- Component names must start with an uppercase letter.
- A component must return valid React content.
- Components should be small and reusable where practical.
- Use JSX syntax to include components in other components.

---
</details>
<!------------------------------->


<details>
  <summary> 2. <b> What are Props in React? </b> </summary>

<br/>

> Props stands for **properties**.

Props allow a parent component to pass data to a child component.

Think of a component as a function and props as its input.

Example without props
```js
function Student() {
  return <h2> Student: Rahul </h2>;
}
```
This component always displays Rahul. **What if we want to display different students?** <br/>
We can use props.

#### Example with props

**`Student.jsx`**
```js
function Student(props) {
  return (
    <div>
      <h2>Name: {props.name}</h2>
      <p>Subject: {props.subject}</p>
    </div>
  );
}

export default Student;
```

**`App.jsx`**
```js
import Student from "./Student";

function App() {
  return (
    <div>
      <Student name="Rahul" subject="Computer Science" />
      <Student name="Amit" subject="Mathematics" />
      <Student name="Priya" subject="Physics" />
    </div>
  );
}

export default App;
```

Output:
```
Name: Rahul

Subject: Computer Science

Name: Amit

Subject: Mathematics

Name: Priya

Subject: Physics
```
Notice that we reused the same Student component three times with different data. <br/>
That's the **power of props!**

---
</details>
<!------------------------------->


<details>
  <summary> 3. <b> Props Destructuring </b> </summary>

<br/>

Instead of writing `props.name` and `props.subject` repeatedly, we can use destructuring.

```js
function Student({ name, subject }) {
  return (
    <div>
      <h2> Name: {name} </h2>
      <p> Subject: {subject} </p>
    </div>
  );
}

export default Student;
```
This produces exactly the same output.

> We will frequently see props destructuring in professional React code.


---
</details>
<!------------------------------->


<details>
  <summary> 4. <b> Default Props Values </b> </summary>

<br/>

**What happens if a parent does not pass a particular prop?** <br/>
We can provide a default value through JavaScript parameter destructuring.

```js
function Student({ name = "Unknown", subject = "Not Assigned" }) {
  return (
    <div>
      <h2> {name} </h2>
      <p> {subject} </p>
    </div>
  );
}
```
Usage:
```js
<Student />
<Student name="Rahul" />
```

Output:
```text
Unknown
Not Assigned

Rahul
Not Assigned
```
Default values apply when a prop is `undefined`. They do not replace an explicitly passed `null`.

---
</details>
<!------------------------------->


<details>
  <summary> 5. <b> The <code>children</code> Prop </b> </summary>

<br/>

React provides a special prop called `children`.

It represents the content placed between a component's opening and closing tags.

```js
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}
```
Usage:
```js
function App() {
  return (
    <Card>
      <h2> Welcome! </h2>
      <p> Learning React Components. </p>
    </Card>
  );
}
```
Output:
```text
Welcome!

Learning React Components.
```
This is useful for creating reusable cards, layouts, modals and containers.

---
</details>
<!------------------------------->


<details>
  <summary> 6. <b> Props Are Read-Only </b> </summary>

<br/>

Props should not be modified by the child component.

Incorrect:
```js
function Student(props) {
  props.name = "Amit"; // Don't do this
  return <h2>{props.name}</h2>;
}
```
Correct:
```js
function Student({ name }) {
  return <h2>{name}</h2>;
}
```
Why? <br/>
The parent component owns the data it passes down. A child receives props and uses them to render its UI.

If the data needs to change, use state in the component that owns the data.


---
</details>
<!------------------------------->


<details>
  <summary> 7. <b> Parent-to-Child Communication </b> </summary>

<br/>

React uses props to pass data from parent to child.

<img width="492" height="151" alt="image" src="https://github.com/user-attachments/assets/b9e843e5-5abf-4878-a231-31b3a7662101" />

Example:
```js
function Child({ message }) {
  return <h2>{message}</h2>;
}

function Parent() {
  return <Child message="Hello from Parent!" />;
}
```
Output:
```text
Hello from Parent!
```


---
</details>
<!------------------------------->


<details>
  <summary> 8. <b> Child-to-Parent Communication </b> </summary>

<br/>

React does not normally pass data directly from child to parent through props. <br/>
Instead, the parent passes a callback function to the child. <br/>
The child calls that function to send information back.


#### Example

**`Child.jsx`**
```js
function Child({ sendMessage }) {
  return (
    <button onClick={() => sendMessage("Hello Parent!")}>
      Send Message
    </button>
  );
}

export default Child;
```

**`App.jsx`**
```js
import Child from "./Child";

function App() {
  function receiveMessage(message) {
    console.log(message);
  }

  return (
    <div>
      <Child sendMessage={receiveMessage} />
    </div>
  );
}

export default App;
```
When the user clicks the button, the console displays:
```text
Hello Parent!
```

How does it work?
1. Parent defines `receiveMessage()`.
2. Parent passes the function to Child as a prop.
3. Child receives it as `sendMessage`.
4. Child calls it when the button is clicked.
5. The parent's function executes with the message.

<img width="230" height="200" alt="image" src="https://github.com/user-attachments/assets/987d6f3e-6be7-46c4-b840-edd57656db74" />

---
</details>
<!------------------------------->


<details>
  <summary> 9. <b> Props vs State </b> </summary>

<br/>

| Props	                                 | State                        |
|----------------------------------------|------------------------------|
| Passed from parent	                   | Managed by a component       |
| Read-only for the receiving component	 | Updated using state setters  |
| Used to pass data	                     | Used to manage changing data |
| Changes when parent provides new props | Changes trigger a re-render  |

Example:
```js
import { useState } from "react";

function Counter({ title }) {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{title}</h2>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```
Here:
- `title` is a prop.
- `count` is state.
- `setCount` updates the state and triggers a re-render.


---
</details>
<!------------------------------->


<details>
  <summary> 10. <b> Questions and Answers </b> </summary>

<br/>

Q1. What are **React components**?   <br/>
Ans: Components are reusable and independent pieces of UI that help divide an application into smaller parts.

Q2. What are **props in React**?   <br/>
Ans: Props are read-only inputs passed from a parent component to a child component to share data.

Q3. **Can we modify props inside a child component**?   <br/>
Ans: No. Props are read-only. A child should not modify the props it receives.

Q4. **How can we pass data from child to parent**?   <br/>
Ans: By passing a callback function from the parent to the child through props. <br/>
The child invokes that function with the required data.

Q5. What is the **children prop**?   <br/>
Ans: It is a special prop that contains the content placed between a component's opening and closing tags.

Q6. What is the **difference between props and state**?   <br/>
Ans: Props are inputs received from a parent, whereas state is data managed by a component and updated using its setter function.

Q7. **Why are reusable components useful**?   <br/>
Ans: They reduce code duplication, improve maintainability, and make applications easier to develop and test.

---
</details>
<!------------------------------->


<details>
  <summary> 11. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - Student Component

Create a reusable `Student` component that accepts:
- name
- age
- subject

Display the details of three different students using the same component.

Requirement: Create one reusable component that accepts name, age, and subject, then display three students.

**Step 1: Create `Student.jsx`**
```js
function Student({ name, age, subject }) {
  return (
    <div>
      <h2>Name: {name}</h2>
      <p>Age: {age}</p>
      <p>Subject: {subject}</p>
      <hr />
    </div>
  );
}

export default Student;
```
**Step 2: Use it inside `App.jsx`**
```js
import Student from "./Student";

function App() {
  return (
    <div>
      <h1>Student Details</h1>

      <Student
        name="Rahul"
        age={20}
        subject="Computer Science"
      />

      <Student
        name="Amit"
        age={22}
        subject="Mathematics"
      />

      <Student
        name="Priya"
        age={21}
        subject="Physics"
      />
    </div>
  );
}

export default App;
```
Output:
```text
Student Details

Name: Rahul
Age: 20
Subject: Computer Science

Name: Amit
Age: 22
Subject: Mathematics

Name: Priya
Age: 21
Subject: Physics
```
Here:
- `Student` is a reusable component.
- `{ name, age, subject }` extracts values from props.
- String values are passed inside quotes.
- Numeric values are passed using `{}` in JSX.
- React renders the same component with different inputs.

> **Reusable components help us avoid writing the same UI structure repeatedly.**


#### Exercise 2 - Product Component

Create a `Product` component accepting:
- productName
- price
- category
Display these three products:
```text
Laptop - 50000 - Electronics
Book - 500 - Education
Phone - 20000 - Electronics
```

Requirement: Create a component accepting `productName`, `price`, and `category`.

**Step 1: Create `Product.jsx`**
```js
function Product({ productName, price, category }) {
  return (
    <div>
      <h2>{productName}</h2>
      <p>Price: ₹{price}</p>
      <p>Category: {category}</p>
      <hr />
    </div>
  );
}

export default Product;
```

**Step 2: Use it inside `App.jsx`**
```js
import Product from "./Product";

function App() {
  return (
    <div>
      <h1>Product List</h1>

      <Product
        productName="Laptop"
        price={50000}
        category="Electronics"
      />

      <Product
        productName="Book"
        price={500}
        category="Education"
      />

      <Product
        productName="Phone"
        price={20000}
        category="Electronics"
      />
    </div>
  );
}

export default App;
```
Output:
```text
Product List

Laptop
Price: ₹50000
Category: Electronics

Book
Price: ₹500
Category: Education

Phone
Price: ₹20000
Category: Electronics
```

The `Product` component doesn't need to know which product it is displaying. <br/>
It simply receives data through props and renders it.

This makes the component reusable in an e-commerce application.


#### Exercise 3 - Card Component

Create a reusable `Card` component using the `children` prop.

Use it to display:
```text
Welcome to React
Learning Components
```

Requirement: Create a reusable `Card` component that accepts nested JSX through `children`.

**Step 1: Create `Card.jsx`**
```js
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

export default Card;
```

**Step 2: Use it inside `App.jsx`**
```js
import Card from "./Card";

function App() {
  return (
    <div>
      <Card>
        <h2>Welcome to React</h2>
        <p>Learning Components</p>
      </Card>
    </div>
  );
}

export default App;
```

**Step 3: Add some styling in `App.css`**
```js
.card {
  width: 300px;
  padding: 20px;
  margin: 20px;
  border: 1px solid #ccc;
  border-radius: 10px;
  background-color: #f5f5f5;
}
```

Output:
```text
Welcome to React
Learning Components
```

**How does `children` work?**

Consider this JSX:
```js
<Card>
  <h2>Welcome to React</h2>
  <p>Learning Components</p>
</Card>
```

React makes the nested content available to the `Card` component through its `children` prop.

The `Card` component decides where to render that content.

Real-world applications: Cards, modal dialogs, reusable page layouts, and custom containers.


#### Exercise 4 - Child-to-Parent Communication

Create a parent component and a child component.
- Parent should define a function called `handleMessage`.
- Pass it to the child using props.
- Child should display a button.
- On clicking the button, send `"Data received from Child"` to the parent.
- Parent should display the received message on the screen.


**Step 1: Create `Child.jsx`**
```js
function Child({ sendMessage }) {
  function handleClick() {
    sendMessage("Data received from Child");
  }

  return (
    <button onClick={handleClick}>
      Send Message to Parent
    </button>
  );
}

export default Child;
```

**Step 2: Create `App.jsx`**
```js
import { useState } from "react";
import Child from "./Child";

function App() {
  const [message, setMessage] = useState("");

  function handleMessage(data) {
    setMessage(data);
  }

  return (
    <div>
      <h1>Parent Component</h1>

      <Child sendMessage={handleMessage} />

      <h2>Message: {message}</h2>
    </div>
  );
}

export default App;
```

**Step 3: Understand the execution flow**

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/e39a9e53-3645-441d-b1a2-187a1c9a4ad9" />

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/8be6a16f-89db-46d5-8a05-04f17c82295e" />

**Imp concept:** <br/>
This is commonly called **lifting data up** or **child-to-parent communication through callback props**.

The parent owns the state. The child only invokes the callback to request an update.

#### Exercise 5 - Props vs State

Read this code and predict what happens when the button is clicked:
```js
import { useState } from "react";

function Counter({ name }) {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{name}</h2>
      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default function App() {
  return <Counter name="Rahul" />;
}
```

**Step 1: Understand the component inputs**
```js
function Counter({ name })
```
The Counter component receives a prop called `name`.

The parent passes:
```js
<Counter name="Rahul" />
```
Therefore, `name` is `"Rahul"`.

**Step 2: Understand state**
```js
const [count, setCount] = useState(0);
```
This creates state with an initial value of `0`.
- `count` stores the current value.
- `setCount` updates the value.
- `useState(0)` sets the initial value.


**Step 3: Understand the button**
```js
<button onClick={() => setCount(count + 1)}>
  Increase
</button>
```
Every time the button is clicked:
1. React evaluates `count + 1`.
2. `setCount()` requests a state update.
3. React re-renders the component.
4. The updated count appears on screen.

Expected output

<img width="1071" height="297" alt="image" src="https://github.com/user-attachments/assets/afbdfc62-9291-49ff-b7d1-9cbfbc06f855" />


**What happens after three clicks?**
| Click	  | `count` |
|---------|---------|
| Initial	| 0       |
| 1	      | 1       |
| 2     	| 2       |
| 3	      | 3       |

The `name` prop remains Rahul, while the `count` state changes.

Key learning:
- Props provide data to a component.
- State stores data that can change over time.
- Updating state using its setter triggers a re-render.

---
</details>
<!------------------------------->


<details>
  <summary> 12. <b> Quiz: Functional Components, Props, Reusability </b> </summary>

<br/>

Q1. What is **the main purpose of props**?
- [ ] A. To manage CSS
- [x] B. **To pass data from parent to child**
- [ ] C. To create HTML files
- [ ] D. To update the DOM directly

> ***Props pass data from a parent component to a child component**.

Q2. **Are props directly modifiable by a child component?**
- [ ] A. Yes
- [x] B. **No**
- [ ] C. Only strings
- [ ] D. Only numbers

> ***Props are read-only inputs from the child's perspective.***

Q3. **Which special prop contains nested JSX content?**
- [ ] A. content
- [ ] B. data
- [x] C. **children**
- [ ] D. value

> The **children prop** contains content placed between component tags.

Q4. **How can a child send data to a parent?**
- [ ] A. By modifying props
- [x] B. **Using a callback passed by the parent**
- [ ] C. Using className
- [ ] D. Using JSX comments

> The parent passes a callback, and the child invokes it with data.

Q5. **What triggers a re-render in the Counter example?**
- [ ] A. Changing a normal local variable
- [x] B. **Calling `setCount`**
- [ ] C. Changing the component name
- [ ] D. Using console.log

> Updating state with its setter schedules a re-render.


| Concept	         | Remember                          |
|------------------|-----------------------------------|
| Component	       | Reusable piece of UI              |
| Props	           | Parent-to-child data              |
| Destructuring	   | Extract values from props         |
| Default values	 | Fallback for undefined props      |
| Children	       | Nested content inside a component |
| Callback props	 | Child-to-parent communication     |
| Props vs State	 | Inputs vs changing component data |

</details>
<!------------------------------->

---

### 4. State and the `useState` Hook.

<details>
  <summary> Contents </summary>

1. What is state and why do we need it?
2. `useState()` syntax and working.
3. Updating state correctly.
4. Handling events and state together.
5. Updating objects and arrays in state.

Topics
- Counters and interactive buttons.
- Show/hide content.
- Forms and input fields.
- Dynamic lists.
- Components that update when data changes.

</details>

<details>
  <summary> 1. <b> What is State in React? </b> </summary>

<br/>

State is data that a component manages internally and that can change over time.

For example, imagine a counter application.

<img width="1070" height="252" alt="image" src="https://github.com/user-attachments/assets/5892d445-eab3-49f2-bab2-43359e403136" />

Here, the counter value is state.

When the user clicks a button:
1. The state value changes.
2. React schedules a re-render.
3. React updates the displayed UI.


**Why do we need state?** <br/>
Consider this JavaScript example:
```js
function Counter() {
  let count = 0;

  function increase() {
    count = count + 1;
    console.log(count);
  }

  return (
    <button onClick={increase}>
      Count: {count}
    </button>
  );
}
```
When you click the button, the console may show `1`, `2`, `3`, etc., but the displayed count does not update.

Why? <br/>
Because changing a normal JavaScript variable does not tell React that the UI needs to update.

We need React state for that.


---
</details>
<!------------------------------->


<details>
  <summary> 2. <b> What is the <code>useState</code> Hook? </b> </summary>

<br/>

> `useState` is a built-in React Hook that allows functional components to store and update state.

Syntax:
```js
const [state, setState] = useState(initialValue);
```

Let's understand each part:
| Part	         | Meaning                  |
|----------------|--------------------------|
| `useState`	   | React Hook               |
| `initialValue` | Initial state value      |
| `state`	       | Current state value      |
| `setState`	   | Function to update state |

Example:
```js
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```
Step-by-step execution

**Step 1: Import useState.**
```js
import { useState } from "react";
```

**Step 2: Initialize state.**
```js
const [count, setCount] = useState(0);
```
Initially:
```
count = 0
```

**Step 3: Display the state.**
```js
<h2>Count: {count}</h2>
```

**Step 4: Update state on button click.**
```js
setCount(count + 1);
```

**Step 5: React re-renders the component with the new value.**
```text
Before click: Count: 0
After click:  Count: 1
```

> Remember: ***calling the setter does not immediately change the value in the currently executing JavaScript code. It requests an update for the next render.***

---
</details>
<!------------------------------->


<details>
  <summary> 3. <b> Different Types of State </b> </summary>

<br/>

State can store different JavaScript data types.

**1. Number State**
```js
const [age, setAge] = useState(20);

setAge(21);
```

**2. String State**
```js
const [name, setName] = useState("Rahul");

setName("Amit");
```

**3. Boolean State**
```js
const [isLoggedIn, setIsLoggedIn] = useState(false);

setIsLoggedIn(true);
```

**4. Array State**
```js
const [subjects, setSubjects] = useState([
  "HTML",
  "CSS"
]);
```

**5. Object State**
```js
const [student, setStudent] = useState({
  name: "Rahul",
  age: 20
});
```

> We can store ***`numbers`, `strings`, `booleans`, `arrays`, `objects`, and even other values in state***.

---
</details>
<!------------------------------->


<details>
  <summary> 4. <b> Updating State Correctly </b> </summary>

<br/>

Suppose we want to increase a counter.

**Approach 1 - Using the current value**
```js
setCount(count + 1);
```

**Approach 2 - Using a functional updater**
```js
setCount(previousCount => previousCount + 1);
```

Both can work, but the functional updater is particularly useful when the next value depends on the previous value.


**Why use a functional updater?** <br/>
Consider:
```js
function Counter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  }

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={increase}>Increase by 3</button>
    </div>
  );
}
```
We might expect the counter to increase by `3`. <br/>
But it increases by only `1`!

Why? <br/>
Each call reads the same count value from the current render. If count is `0`, all three calls request the value `1`.

Correct solution
```js
function increase() {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
}
```

Now React processes the updates in sequence:

| <img width="1060" height="381" alt="image" src="https://github.com/user-attachments/assets/9156f0d2-d2b3-47e9-a387-a0cef8fbd2e4" /> |
| :-------: |

> ***Use functional updates when the next state depends on the previous state.***

---
</details>
<!------------------------------->


<details>
  <summary> 5. <b> State and Event Handling </b> </summary>

<br/>

React events allow users to interact with your application.

**Common events**:
| Event	        | Purpose                     |
|---------------|-----------------------------|
| `onClick`	    | Button or element click     |
| `onChange`	  | Input value changes         |
| `onSubmit`	  | Form submission             |
| `onMouseOver` | Mouse moves over an element |
| `onKeyDown`	  | Keyboard key is pressed     |

Example: Show and hide a message.
```js
import { useState } from "react";

function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setIsVisible(!isVisible)}>
        Toggle Message
      </button>

      {isVisible && <h2>Hello, Welcome to React!</h2>}
    </div>
  );
}

export default ToggleMessage;
```
How it works
- Initially `isVisible` is `false`.
- Clicking the button changes it to `true`.
- The message appears.
- Clicking again changes it to `false`.
- The message disappears.

| <img width="1072" height="182" alt="image" src="https://github.com/user-attachments/assets/7d2a396b-9508-475b-9f35-5795a7ae0825" /> |
| :--------:  |

---
</details>
<!------------------------------->


<details>
  <summary> 6. <b> Updating Object State </b> </summary>

<br/>

Suppose we have student details:
```js
const [student, setStudent] = useState({
  name: "Rahul",
  age: 20
});
```
What if we want to update only the `age`?

Incorrect:
```js
setStudent({ age: 21 });
```
This replaces the entire object, so the `name` property is lost.

Correct:
```js
setStudent({
  ...student,
  age: 21
});
```
The spread operator(`...`) copies the existing properties, and then `age` is updated.

A safer functional version is:
```js
setStudent(prevStudent => ({
  ...prevStudent,
  age: 21
}));
```

**Complete example**
```js
import { useState } from "react";

function Student() {
  const [student, setStudent] = useState({
    name: "Rahul",
    age: 20
  });

  function updateAge() {
    setStudent(prev => ({
      ...prev,
      age: prev.age + 1
    }));
  }

  return (
    <div>
      <h2>{student.name}</h2>
      <p>Age: {student.age}</p>

      <button onClick={updateAge}>
        Increase Age
      </button>
    </div>
  );
}

export default Student;
```

> Imp: **React state should be treated as immutable. Don't directly modify an existing state object**.

Incorrect:
```js
student.age = 21;
```

Correct:
```js
setStudent(prev => ({
  ...prev,
  age: 21
}));
```

---
</details>
<!------------------------------->


<details>
  <summary> 7. <b> Updating Array State </b> </summary>

<br/>

Suppose we want to maintain a list of subjects.
```js
const [subjects, setSubjects] = useState([
  "HTML",
  "CSS"
]);
```

To add a new subject:
```js
setSubjects(prev => [...prev, "JavaScript"]);
```

To remove a subject:
```js
setSubjects(prev =>
  prev.filter(subject => subject !== "CSS")
);
```


To update an item, use `map()`:
```js
setSubjects(prev =>
  prev.map(subject =>
    subject === "HTML" ? "HTML5" : subject
  )
);
```

**Interactive example**

| <img width="1072" height="407" alt="image" src="https://github.com/user-attachments/assets/aada7852-3267-4cf1-a3e6-1b987d24b5dd" /> |
| :-------: |


Notice:
- `...prev` creates a new array.
- `filter()` creates a new array without the selected item.
- `map()` creates a new array with updated values.

---
</details>
<!------------------------------->


<details>
  <summary> 8. <b> Rules of Hooks </b> </summary>

<br/>

React Hooks have important rules.

**Rule 1: Call Hooks only at the top level of a component or custom Hook.**

Correct:
```js
function App() {
  const [count, setCount] = useState(0);

  return <h2>{count}</h2>;
}
```

Incorrect:
```js
function App() {
  if (true) {
    const [count, setCount] = useState(0);
  }

  return <h2>Hello</h2>;
}
```

**Rule 2: Don't call Hooks inside loops, conditions, or nested functions.**

**Rule 3: Call Hooks only from React function components or custom Hooks.**

Why? <br/>
> ***React relies on Hooks being called in the same order on every render.***



---
</details>
<!------------------------------->


<details>
  <summary> 9. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is state in React**?  <br/>
Ans: State is data managed by a component that can change over time. <br/>
Updating state causes React to re-render the component.

Q2. **What is `useState`**?  <br/>
Ans: `useState` is a React Hook that allows functional components to add and manage state.

Q3. **What does `useState(0)` mean?**  <br/>
Ans: It initializes a state variable with the value `0`.

Q4. **What happens when we call a state setter?**  <br/>
Ans: React schedules a state update and a re-render. <br/>
The updated state is available in the next render.

Q5. **Can we update state directly?**  <br/>
Ans: No. We should use the setter function returned by useState.

Q6. **Why should we not mutate state directly?**  <br/>
Ans: Direct mutation does not properly notify React about the update and can cause incorrect UI behavior.

Q7. What is the **difference between `setCount(count + 1)` and `setCount(prev => prev + 1)`?**  <br/>
Ans: The first calculates the next value from the current render's count. <br/>
The second calculates it from the latest queued state value, making it safer for multiple dependent updates.

Q8. **Can we use multiple `useState` Hooks in one component?**  <br/>
Ans: Yes. A component can have multiple state variables. <br/> 
For example:
```js
const [name, setName] = useState("Rahul");
const [age, setAge] = useState(20);
const [isActive, setIsActive] = useState(true);
```


---
</details>
<!------------------------------->


<details>
  <summary> 10. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - Counter Application

Create a counter with:
- Increase button.
- Decrease button.
- Reset button.
- Initial count = 0.

Solution: `Counter.jsx`
```js
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount(prev => prev + 1);
  }

  function decrease() {
    setCount(prev => prev - 1);
  }

  function reset() {
    setCount(0);
  }

  return (
    <div>
      <h2>Counter: {count}</h2>

      <button onClick={increase}>
        Increase
      </button>

      <button onClick={decrease}>
        Decrease
      </button>

      <button onClick={reset}>
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

Use it in `App.jsx`
```js
import Counter from "./Counter";

function App() {
  return (
    <div>
      <h1>Counter Application</h1>
      <Counter />
    </div>
  );
}

export default App;
```
How it works
1. `useState(0)` initializes the counter.
2. `increase()` adds `1` to the previous value.
3. `decrease()` subtracts `1`.
4. `reset()` sets the value back to zero.
5. React re-renders the component after state updates.

<img width="1111" height="225" alt="image" src="https://github.com/user-attachments/assets/bb21f780-2e15-45d7-bbb0-bdda9db12ff2" />



#### Exercise 2 - Show/Hide Password

Create a password input with a button.
- Initially, password should be hidden.
- Clicking Show should reveal the password.
- Clicking Hide should hide it again.

Hint: Use a boolean state and the input's `type` attribute.

Solution: `PasswordToggle.jsx`
```js
import { useState } from "react";

function PasswordToggle() {
  const [showPassword, setShowPassword] = useState(false);

  return (
    <div>
      <h2>Password Toggle</h2>

      <input
        type={showPassword ? "text" : "password"}
        placeholder="Enter password"
      />

      <button
        onClick={() => setShowPassword(prev => !prev)}
      >
        {showPassword ? "Hide" : "Show"}
      </button>
    </div>
  );
}

export default PasswordToggle;
```
The important line is:
```
type={showPassword ? "text" : "password"}
```
This is a ternary operator.
- If `showPassword` is `true`, the input type becomes `"text"`.
- If `showPassword` is `false`, the input type becomes `"password"`.

The button also changes its label dynamically:
```js
{showPassword ? "Hide" : "Show"}
```

**Expected behavior:**
<img width="1076" height="247" alt="image" src="https://github.com/user-attachments/assets/967ceca2-9141-4bd6-9f06-9f6e065c7556" />



#### Exercise 3 - Student Details Updater

Create an object state:
```js
{
  name: "Rahul",
  age: 20,
  city: "Patna"
}
```
Add buttons to:
- Increase age.
- Change city to Delhi.
- Display all student details.

Solution: `Student.jsx`
```js
import { useState } from "react";

function Student() {
  const [student, setStudent] = useState({
    name: "Rahul",
    age: 20,
    city: "Patna"
  });

  function increaseAge() {
    setStudent(prev => ({
      ...prev,
      age: prev.age + 1
    }));
  }

  function changeCity() {
    setStudent(prev => ({
      ...prev,
      city: "Delhi"
    }));
  }

  return (
    <div>
      <h2>Student Details</h2>

      <p>Name: {student.name}</p>
      <p>Age: {student.age}</p>
      <p>City: {student.city}</p>

      <button onClick={increaseAge}>
        Increase Age
      </button>

      <button onClick={changeCity}>
        Change City
      </button>
    </div>
  );
}

export default Student;
```
Use it in `App.jsx`
```js
import Student from "./Student";

function App() {
  return <Student />;
}

export default App;
```
The most important part is:
```js
setStudent(prev => ({
  ...prev,
  age: prev.age + 1
}));
```

Let's break it down:
1. `prev` represents the previous student object.
2. `...prev` copies all existing properties.
3. `age: prev.age + 1` updates only the age.
4. The new object becomes the updated state.

For changing the city:
```js
setStudent(prev => ({
  ...prev,
  city: "Delhi"
}));
```

Expected behavior:
| Action	     | Name	 | Age | City  |
|--------------|-------|-----|-------|
| Initial	     | Rahul | 20	 | Pune  |
| Increase Age | Rahul | 21	 | Pune  |
| Change City	 | Rahul | 21	 | Delhu |

Notice that updating one property does not remove the other properties.


#### Exercise 4 - Todo List

Create a simple todo list:
- Add a new task.
- Display all tasks.
- Delete a task.

Hint: Use an array state, spread operator and `filter()`.

Solution: `Todo.jsx`
```js
import { useState } from "react";

function Todo() {
  const [task, setTask] = useState("");

  const [tasks, setTasks] = useState([
    { id: 1, text: "Learn HTML" },
    { id: 2, text: "Learn CSS" }
  ]);

  function addTask() {
    if (task.trim() === "") {
      return;
    }

    const newTask = {
      id: Date.now(),
      text: task.trim()
    };

    setTasks(prev => [...prev, newTask]);

    setTask("");
  }

  function deleteTask(id) {
    setTasks(prev =>
      prev.filter(item => item.id !== id)
    );
  }

  return (
    <div>
      <h2>My Todo List</h2>

      <input
        type="text"
        value={task}
        onChange={e => setTask(e.target.value)}
        placeholder="Enter a task"
      />

      <button onClick={addTask}>
        Add Task
      </button>

      <ul>
        {tasks.map(item => (
          <li key={item.id}>
            {item.text}

            <button
              onClick={() => deleteTask(item.id)}
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default Todo;
```

Use it in `App.jsx`
```js
import Todo from "./Todo";

function App() {
  return <Todo />;
}

export default App;
```

**Understand the important code**

1. Two state variables
```js
const [task, setTask] = useState("");

const [tasks, setTasks] = useState([
  { id: 1, text: "Learn HTML" },
  { id: 2, text: "Learn CSS" }
]);
```
- `task` stores the text currently typed into the input.
- `tasks` stores the complete list of tasks.

2. Handling input changes
```js
onChange={e => setTask(e.target.value)}
```
Whenever the user types something, React updates the `task` state.

3. Adding a task
```js
setTasks(prev => [...prev, newTask]);
```
The spread(`...`) operator copies the existing tasks, and `newTask` is added at the end.

4. Clearing the input
```js
setTask("");
```

After adding the task, the input becomes empty.

5. Deleting a task
```js
setTasks(prev =>
  prev.filter(item => item.id !== id)
);
```
`filter()` creates a new array containing every task except the one whose ID matches.

6. Why do we use `key`?
```js
<li key={item.id}>
```

React uses keys to identify list items across renders and track insertions, deletions, and changes.

**Try the Todo List**

<img width="1070" height="396" alt="image" src="https://github.com/user-attachments/assets/19ade8d1-07cb-4d0d-a83d-6976327be5b6" />



#### Exercise 5 - Predict the Output

Study the following code:
```js
import { useState } from "react";

function App() {
  const [count, setCount] = useState(5);

  function handleClick() {
    setCount(count + 2);
    setCount(count + 2);
    setCount(count + 2);
  }

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={handleClick}>
        Increase
      </button>
    </div>
  );
}
```
Answer these questions:
1. What is the initial count?
Ans: `5`
```js
const [count, setCount] = useState(5);
```

2. What is the count after one click?
Ans: `7` not `11`

3. Why doesn't it increase by 6?
Ans: This is because of how React handles state updates and the state snapshot of the current render.

When `handleClick()` executes, `count` is still 5 throughout that event handler. <br/>
Therefore, all three statements effectively request:
```js
setCount(5 + 2); // 7
setCount(5 + 2); // 7
setCount(5 + 2); // 7
```
React batches these updates, so the final result is 7.


**How can we make it increase by 6?**

Use functional state updates:
```js
function handleClick() {
  setCount(prev => prev + 2);
  setCount(prev => prev + 2);
  setCount(prev => prev + 2);
}
```

Now React processes each update using the previous queued value:
| Update	| Calculation	| Result |
|---------|-------------|--------|
| Initial |	—	          | 5      |
| First	  | 5 + 2	      | 7      |
| Second	| 7 + 2	      | 9      |
| Third	  | 9 + 2	      | 11     |

Final answer:  `11`

> **When multiple state updates depend on the previous state, prefer the functional updater form.**

---
</details>
<!------------------------------->


<details>
  <summary> 11. <b> Quiz: State and the <code>useState</code> Hook. </b> </summary>

<br/>

Q1. **Which Hook is used to manage state in a functional component?**
- [ ] A. `useEffect`
- [x] B. **`useState`**
- [ ] C. `useRef`
- [ ] D. `useMemo`

> ***`useState` allows functional components to manage state.***

Q2. **What happens when a state setter is called**?
- [ ] A. The component is deleted
- [x] B. **React schedules an update and re-render**
- [ ] C. The browser refreshes
- [ ] D. The state is permanently stored

> ***React schedules a state update and renders the component with the updated state.***

Q3. Which is the **correct way to update an object state while preserving existing properties**?
- [ ] A. `student.age = 21`
- [ ] B. `setStudent({ age: 21 })`
- [x] C. **`setStudent(prev => ({ ...prev, age: 21 }))`**
- [ ] D. `student = { age: 21 }`

> ***Spread(`...`) the previous object and override only the property you want to update.***

Q4. **Why use a functional state update?**
- [ ] A. To update CSS
- [x] B. **When next state depends on previous state**
- [ ] C. To avoid JSX
- [ ] D. To prevent all re-renders

> ***The updater receives the previous queued state, so dependent updates are calculated correctly.***

Q5. **Where should Hooks be called?**
- [ ] A. Inside if statements
- [ ] B. Inside loops
- [ ] C. **At the top level of React components or custom Hooks**
- [ ] D. Inside event handlers

> ***Hooks must be called at the top level, in a consistent order***.


</details>
<!------------------------------->


---

### 5. Handling Events and Forms in React, including controlled components, input handling, form submission, validation.

<details>
  <summary> Contents </summary>

We learned how to manage changing data using `useState`.

Now we'll combine **React Events + State + Forms** to build interactive applications such as:
- Login forms.
- Registration forms.
- Contact forms.
- Search boxes.
- Form validation.
- Submit buttons and error messages.

</details>

<details>
  <summary> 1. <b> What are Events in React? </b> </summary>

<br/>

> ***An event is an action performed by a user or the browser.***

For example:
- Clicking a button.
- Typing into an input field.
- Submitting a form.
- Moving the mouse over an element.
- Pressing a keyboard key.

React provides event handlers to respond to these actions.

**Common React events**

| Event	          | Description                      |
|-----------------|----------------------------------|
| `onClick`	      | When an element is clicked       |
| `onChange`	    | When an input value changes      |
| `onSubmit`      | When a form is submitted         |
| `onFocus`	      | When an input gets focus         |
| `onBlur`	      | When an input loses focus        |
| `onKeyDown`	    | When a keyboard key is pressed   |
| `onMouseEnter`	| When the mouse enters an element |

**Example: `onClick` event**

```js
function App() {
  function handleClick() {
    alert("Button clicked!");
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}

export default App;
```

Important: Notice this syntax:
```js
onClick={handleClick}
```

We pass the function reference, rather than calling it immediately.

Incorrect:
```js
<button onClick={handleClick()}>
```
This invokes the function during rendering instead of waiting for a click.

If you need to pass arguments, use an arrow function:
```js
<button onClick={() => handleClick("Rahul")}>
  Click Me
</button>
```

---
</details>
<!------------------------------->


<details>
  <summary> 2. <b> What is the Event Object? </b> </summary>

<br/>

React event handlers receive an event object containing information about the event.

Example:
```js
function App() {
  function handleClick(event) {
    console.log(event);
    console.log(event.target);
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

**Some useful event properties:**
| Property	                | Meaning                               |
|---------------------------|---------------------------------------|
| `event.target`	          | Element that triggered the event      |
| `event.type`	            | Type of event                         |
| `event.currentTarget`	    | Element whose handler is executing    |
| `event.preventDefault()`  | Prevents the browser's default action |
| `event.stopPropagation()` | Stops event propagation               |


**Example: Prevent default behavior**
```js
function App() {
  function handleSubmit(event) {
    event.preventDefault();

    console.log("Form submitted!");
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```
Normally, submitting an HTML form can cause a browser navigation or page reload.

`event.preventDefault()` prevents that default behavior, allowing React to handle the submission.

---
</details>
<!------------------------------->


<details>
  <summary> 3. <b> What are Controlled Components? </b> </summary>

<br/>

A controlled component is a form element whose value is controlled by React state.

In simple words:
> **React state controls what appears inside the input field.**

Example:
```js
import { useState } from "react";

function App() {
  const [name, setName] = useState("");

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(event) => setName(event.target.value)}
      />

      <h2>Hello, {name}</h2>
    </div>
  );
}

export default App;
```

**How does it work?**

Suppose the user types `Rahul`.
1. User enters a character.
2. `onChange` event executes.
3. `event.target.value` reads the current input value.
4. `setName()` updates the state.
5. React re-renders the component.
6. The input displays the updated value.

<img width="587" height="282" alt="image" src="https://github.com/user-attachments/assets/2660d520-0a17-472c-82a9-f9ed18d23f6e" />

**Important terms**

```js
value={name}
```
The input value comes from React state.
```js
onChange={(event) => setName(event.target.value)}
```
The input updates React state whenever the user types.

Both work together to create a controlled input.


---
</details>
<!------------------------------->


<details>
  <summary> 4. <b> Handling Multiple Input Fields </b> </summary>

<br/>

Suppose we want to collect a student's name, email and age.

We can manage these fields using separate state variables.

```js
import { useState } from "react";

function StudentForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [age, setAge] = useState("");

  return (
    <div>
      <input
        type="text"
        placeholder="Enter name"
        value={name}
        onChange={e => setName(e.target.value)}
      />

      <input
        type="email"
        placeholder="Enter email"
        value={email}
        onChange={e => setEmail(e.target.value)}
      />

      <input
        type="number"
        placeholder="Enter age"
        value={age}
        onChange={e => setAge(e.target.value)}
      />

      <h3>{name}</h3>
      <p>{email}</p>
      <p>{age}</p>
    </div>
  );
}

export default StudentForm;
```
Notice that `event.target.value` is generally a string, even for an input with `type="number"`.

Convert it to a number when numeric calculations or validation require a number.

---
</details>
<!------------------------------->


<details>
  <summary> 5. <b> Managing Multiple Inputs Using One Object State </b> </summary>

<br/>

Instead of creating three separate state variables, we can use one object.

```js
import { useState } from "react";

function StudentForm() {
  const [student, setStudent] = useState({
    name: "",
    email: "",
    age: ""
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setStudent(prev => ({
      ...prev,
      [name]: value
    }));
  }

  return (
    <div>
      <input
        name="name"
        placeholder="Enter name"
        value={student.name}
        onChange={handleChange}
      />

      <input
        name="email"
        placeholder="Enter email"
        value={student.email}
        onChange={handleChange}
      />

      <input
        name="age"
        type="number"
        placeholder="Enter age"
        value={student.age}
        onChange={handleChange}
      />

      <h3>Student Details</h3>
      <p>Name: {student.name}</p>
      <p>Email: {student.email}</p>
      <p>Age: {student.age}</p>
    </div>
  );
}

export default StudentForm;
```

Understand this important code
```js
const { name, value } = event.target;
```
It extracts the input's `name` and `value` attributes.

For example:
```js
<input name="email" value={student.email} />
```

When the user types an email:
```text
name  = "email"
value = "rahul@gmail.com"
```

Now this line:
```js
setStudent(prev => ({
  ...prev,
  [name]: value
}));
```

Updates only the corresponding property.

For example:
```js
{
  name: "",
  email: "rahul@gmail.com",
  age: ""
}
```

> ***The computed property syntax [name]: value is very commonly used in React forms.***


---
</details>
<!------------------------------->

<details>
  <summary> 6. <b> Handling Form Submission </b> </summary>

<br/>

Now let's build a complete form.

```js
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    console.log("Email:", email);
    console.log("Password:", password);
  }

  return (
    <form onSubmit={handleSubmit}>
      <h2>Login Form</h2>

      <input
        type="email"
        placeholder="Enter email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        required
      />

      <input
        type="password"
        placeholder="Enter password"
        value={password}
        onChange={e => setPassword(e.target.value)}
        required
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}

export default LoginForm;
```

**Important points**
1. `onSubmit` handles the form submission.
2. `event.preventDefault()` prevents a default page reload.
3. `value` connects the input with state.
4. `onChange` updates the state.
5. `required` enables browser-level validation for an empty field.

In a real application, you would send credentials to a backend authentication endpoint over HTTPS. Never store passwords in plain text or rely on frontend validation for security.

---
</details>
<!------------------------------->


<details>
  <summary> 7. <b> Form Validation in React </b> </summary>

<br/>

Form validation means checking whether the user's input is correct before processing it.

Common validations include:
- Name should not be empty.
- Email should have a valid format.
- Password should meet minimum length.
- Age should be within an acceptable range.

**Example: Registration Form**
```js
import { useState } from "react";

function RegistrationForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const [error, setError] = useState("");
  const [success, setSuccess] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    setError("");
    setSuccess("");

    if (!name.trim()) {
      setError("Name is required");
      return;
    }

    if (!email.includes("@")) {
      setError("Please enter a valid email");
      return;
    }

    if (password.length < 6) {
      setError("Password must be at least 6 characters");
      return;
    }

    setSuccess("Registration successful!");
  }

  return (
    <form onSubmit={handleSubmit}>
      <h2>Registration</h2>

      <input
        placeholder="Name"
        value={name}
        onChange={e => setName(e.target.value)}
      />

      <input
        placeholder="Email"
        value={email}
        onChange={e => setEmail(e.target.value)}
      />

      <input
        type="password"
        placeholder="Password"
        value={password}
        onChange={e => setPassword(e.target.value)}
      />

      <button type="submit">
        Register
      </button>

      {error && <p style={{ color: "red" }}>{error}</p>}

      {success && (
        <p style={{ color: "green" }}>{success}</p>
      )}
    </form>
  );
}

export default RegistrationForm;
```

<img width="1097" height="635" alt="image" src="https://github.com/user-attachments/assets/75a53aaa-1294-4ffd-ad9b-441c231b95dd" />


Note: This example uses basic client-side checks to teach the concept. Production applications should use more complete validation on both the frontend and backend.

---
</details>
<!------------------------------->


<details>
  <summary> 9. <b> Controlled vs Uncontrolled Components </b> </summary>

<br/>

Controlled	Uncontrolled
Value managed by React state	Value managed by the DOM
Uses value	Often uses defaultValue
Uses onChange to update state	Often uses ref to read the value
Easier to validate dynamically	Useful for simpler DOM-managed inputs

Controlled example
```js
const [name, setName] = useState("");

<input
  value={name}
  onChange={e => setName(e.target.value)}
/>
```

Uncontrolled example
```js
import { useRef } from "react";

function App() {
  const nameRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();

    console.log(nameRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        ref={nameRef}
        defaultValue="Rahul"
      />

      <button type="submit">Submit</button>
    </form>
  );
}
```
Here, the DOM maintains the input value. We access it through `nameRef.current.value`.


---
</details>
<!------------------------------->


<details>
  <summary> 10. <b> Questions Answers </b> </summary>

<br/>

Q1. **What are events in React?**   <br/>
Ans: Events are user or browser actions, such as clicks, typing, and form submission. <br/>
React uses event handlers like `onClick`, `onChange`, and `onSubmit` to respond to them.

Q2. **What is a controlled component?**   <br/>
Ans: A controlled component is a form element whose value is controlled by React state.

Q3. **What is `event.preventDefault()`?**   <br/>
Ans: It prevents the browser's default behavior, such as the normal form submission navigation or page reload.

Q4. What is the **difference between `onChange` and `onSubmit`?**   <br/>
- `onChange` responds to input value changes.
- `onSubmit` responds to form submission.

Q5. **Why do we use `value` and `onChange` together?**   <br/>
Ans: `value` displays the current state value, and `onChange` updates state when the user modifies the input.

Q6. **What is an uncontrolled component?**   <br/>
Ans: It is a form element whose value is managed by the DOM rather than React state. <br/>
We can access its value using a ref.

Q7. **Why do we use `event.preventDefault()` in React forms?**   <br/>
Ans: To prevent the browser's default form submission behavior so we can handle the submission using React.

Q8. What is the **difference between `target` and `currentTarget`?**   <br/>
- `target` is the element that triggered the event.
- `currentTarget` is the element whose event handler is currently executing.

---
</details>
<!------------------------------->


<details>
  <summary> 11. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - Live Name Display

Create an input field.

Requirements:
- User enters their name.
- Display the name immediately below the input.
- If the input is empty, display `Hello, Guest!`.

Hint: Use `useState` and `onChange`.

`LiveName.jsx`
```js
import { useState } from "react";

function LiveName() {
  const [name, setName] = useState("");

  return (
    <div>
      <h2>Live Name Display</h2>

      <input
        type="text"
        placeholder="Enter your name"
        value={name}
        onChange={(event) => setName(event.target.value)}
      />

      <h3>
        {name ? `Hello, ${name}!` : "Hello, Guest!"}
      </h3>
    </div>
  );
}

export default LiveName;
```
How it works:
1. `useState("")` creates a state variable named `name`.
2. `value={name}` connects the input to React state.
3. `onChange` runs whenever the user types.
4. `event.target.value` gets the current input value.
5. `setName()` updates the state.
6. The component re-renders and displays the updated name.

Expected output:
| Input	| Display       |
|-------|---------------|
| Empty	| Hello, Guest! |
| Rahul	| Hello, Rahul! |
| Amit	| Hello, Amit!  |

This is an example of a controlled component.

#### Exercise 2 - Login Form

Create a login form with:
- Email input.
- Password input.
- Login button.

Requirements:
- Both fields should be controlled components.
- Prevent page reload on submission.
- Display the entered email after submission.
- Do not display the password on screen.

`LoginForm.jsx`
```jsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [submittedEmail, setSubmittedEmail] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    setSubmittedEmail(email);
  }

  return (
    <div>
      <h2>Login Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="email"
          placeholder="Enter email"
          value={email}
          onChange={(event) => setEmail(event.target.value)}
          required
        />

        <br /><br />

        <input
          type="password"
          placeholder="Enter password"
          value={password}
          onChange={(event) => setPassword(event.target.value)}
          required
        />

        <br /><br />

        <button type="submit">Login</button>
      </form>

      {submittedEmail && (
        <h3>Submitted Email: {submittedEmail}</h3>
      )}
    </div>
  );
}

export default LoginForm;
```

Important concepts:
- `onSubmit={handleSubmit}` calls the function when the form is submitted.
- `event.preventDefault()` prevents the browser's default form submission and page reload.
- `type="password"` hides the password characters in the input.
- `submittedEmail` stores the email only after submission.
- We never display the password.

Que: **Why do we use `event.preventDefault()` in React forms?** <br/>
Ans: It prevents the browser's default form submission behavior, which normally reloads the page. <br/>
This allows React to handle the form submission without a page refresh.


#### Exercise 3 - Registration Form

Create a registration form with:
- Name.
- Email.
- Password.
- Age.

Requirements:
- Name is required.
- Email must contain @.
- Password must have at least 6 characters.
- Age must be at least 18.
- Display an appropriate validation error.
- Display success after all validations pass.

`RegistrationForm.jsx`
```jsx
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    age: ""
  });

  const [message, setMessage] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();

    if (!formData.name.trim()) {
      setMessage("Name is required.");
      return;
    }

    if (!formData.email.includes("@")) {
      setMessage("Please enter a valid email.");
      return;
    }

    if (formData.password.length < 6) {
      setMessage("Password must contain at least 6 characters.");
      return;
    }

    if (
      formData.age.trim() === "" ||
      Number(formData.age) < 18
    ) {
      setMessage("You must be at least 18 years old.");
      return;
    }

    setMessage("Registration successful!");
  }

  return (
    <div>
      <h2>Registration Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          name="name"
          placeholder="Enter name"
          value={formData.name}
          onChange={handleChange}
        />

        <br /><br />

        <input
          type="email"
          name="email"
          placeholder="Enter email"
          value={formData.email}
          onChange={handleChange}
        />

        <br /><br />

        <input
          type="password"
          name="password"
          placeholder="Enter password"
          value={formData.password}
          onChange={handleChange}
        />

        <br /><br />

        <input
          type="number"
          name="age"
          placeholder="Enter age"
          value={formData.age}
          onChange={handleChange}
        />

        <br /><br />

        <button type="submit">Register</button>
      </form>

      <p>{message}</p>
    </div>
  );
}

export default RegistrationForm;
```
Let's understand the most important part:
```js
const { name, value } = event.target;

setFormData((prevData) => ({
  ...prevData,
  [name]: value
}));
```
Suppose the user enters `Rahul` in the name input.

The event provides:
```js
name = "name";
value = "Rahul";
```

React updates the object:
```js
{
  name: "Rahul",
  email: "",
  password: "",
  age: ""
}
```
When the user enters an email, the same function updates the email property instead.

Que: **Why do we use `[name]: value?`**
Ans: This is called a computed property name. It allows us to update different object properties dynamically using one event handler.


> **This is basic client-side validation for learning. Real applications need stronger validation, and validation must also happen on the server.**

#### Exercise 4 - Character Counter

Create a textarea.

Requirements:
- User can enter a maximum of 100 characters.
- Display the current character count.
- Display remaining characters.
- Prevent the user from entering more than 100 characters.

Hint: Use `maxLength`, `value.length`, and `state`.

`CharacterCounter.jsx`
```js
import { useState } from "react";

function CharacterCounter() {
  const [text, setText] = useState("");

  const maxLength = 100;
  const currentLength = text.length;
  const remaining = maxLength - currentLength;

  return (
    <div>
      <h2>Character Counter</h2>

      <textarea
        value={text}
        onChange={(event) => setText(event.target.value)}
        maxLength={maxLength}
        placeholder="Write something..."
        rows="5"
      />

      <p>Characters: {currentLength}</p>

      <p>Remaining: {remaining}</p>
    </div>
  );
}

export default CharacterCounter;
```

Let's understand these calculations:
```js
const currentLength = text.length;
const remaining = maxLength - currentLength;
```
For example:
- Maximum characters = 100
- User enters 40 characters.
- Current count = 40.
- Remaining = 100 - 40 = 60.

> Imp Note: **`maxLength={100}` prevents the user from entering more than 100 characters through the textarea.**



#### Exercise 5 - Predict the Output

 Read this code:
```js
import { useState } from "react";

function App() {
  const [name, setName] = useState("Rahul");

  function handleChange(event) {
    setName(event.target.value);
  }

  return (
    <div>
      <input
        value={name}
        onChange={handleChange}
      />

      <h2>{name}</h2>
    </div>
  );
}

export default App;
```
Answer these questions:
1. What is displayed initially?
Ans: 

2. What happens when the user deletes all the text?
Ans: 

3. What happens when the user types Amit?
Ans:

4. Why do we use `value={name}`?
Ans:

---
</details>
<!------------------------------->




<details>
  <summary> 12. <b> Quiz: React </b> </summary>

<br/>

Q1. Which React event is used to handle form submission?
- [ ] A. `onClick`
- [ ] B. `onChange`
- [ ] C. `onSubmit`
- [ ] D. `onFocus`

> ***`onSubmit` handles form submission.***

Q2. **What is a controlled component?**
- [ ] A. A component controlled by CSS
- [x] B. **A form element whose value is managed by React state**
- [ ] C. A component without props
- [ ] D. A component that cannot re-render

> ***A controlled input receives its value from React state and updates through event handlers.***

Q3. **Why do we use `event.preventDefault()` in a form**?
- [ ] A. To clear the form
- [x] B. **To prevent default browser behavior**
- [ ] C. To reload the page
- [ ] D. To update state automatically

> ***It prevents the browser's default form submission behavior.***

Q4. **Which property gets the current value of an input**?
- [x] A. **`event.target.value`**
- [ ] B. `event.target.name`
- [ ] C. `event.type`
- [ ] D. `event.currentTarget.type`

> ***`event.target.value` contains the current input value.***

Q5. **What is used to read the value of an uncontrolled input?**
- [ ] A. `useState` only
- [ ] B. `useMemo`
- [x] C. **`useRef`**
- [ ] D. `useEffect`

> ***`useRef` can access a DOM input's current value.***


Q6. Which event is commonly used **to handle form submission in React**?
- [ ] A. `onClick`
- [x] B. **`onSubmit`**
- [ ] C. `onChange`
- [ ] D. `onLoad`

> ***`onSubmit` handles form submission.***

Q7. **What does `event.preventDefault()` do**?
- [ ] A. Reloads the page
- [ ] B. Deletes form data
- [x] C. **Prevents the browser's default action**
- [ ] D. Updates React state

> **It prevents the default browser behavior, such as a form-triggered page reload.**

Q8. **What makes an input a controlled component?**
- [ ] A. It has a placeholder
- [x] B. **Its value is controlled by React state**
- [ ] C. It has a button
- [ ] D. It uses CSS

> ***A controlled input receives its value from state and updates that state through an event handler.***


Q9. **What does `event.target.value` return?**
- [x] A. **Input's current value**
- [ ] B. Input's name only
- [ ] C. The whole form
- [ ] D. The React component

> **It returns the current value of the event's target input.**

Q10. **Why do we use `[name]: value` in the registration form?**
- [ ] A. To create a new component
- [x] B. **To dynamically update an object property**
- [ ] C. To submit the form
- [ ] D. To validate the password

> ***Computed property names let one handler update whichever field triggered the event.***


| Concept	               | Description                            |
|------------------------|----------------------------------------|
| `onClick`	             | Handles click events                   |
| `onChange`	           | Handles input changes                  |
| `onSubmit`	           | Handles form submission                |
| `event.target.value`	 | Gets the input value                   |
| `preventDefault()`     | Prevents default browser behavior      |
| Controlled component	 | Input value managed by React state     |
| Uncontrolled component | Input value managed by the DOM         |
| `useRef`	             | Can access DOM elements directly       |
| `maxLength`	           | Limits input character count           |
| `[name]: value`	       | Dynamically updates an object property |

</details>
<!------------------------------->

---

### 6. Conditional Rendering and Lists in React.


<details>
  <summary> Contents </summary>

This topic is very important for React because almost every real-world application needs to display different UI elements based on conditions and render dynamic lists of data.

1. Conditional rendering using `if/else`.
2. Ternary operator `? :`.
3. Logical AND (`&&`) rendering.
4. Rendering arrays using `map()`.
5. Why React requires `key props`.
6. Filtering and rendering lists.


</details>

<details>
  <summary> 1. <b> What is Conditional Rendering? </b> </summary>

<br/>

> Conditional rendering means **displaying different UI elements depending on a condition**.

For example:
- If a user is logged in, show a Dashboard.
- If a user is not logged in, show a Login button.
- If a product is available, show "In Stock".
- Otherwise, show "Out of Stock".

React uses normal JavaScript conditions to decide what should be displayed.

---

</details>
<!------------------------------>

<details>
  <summary> 2. <b> Conditional Rendering Using <code>if/else</code> </b> </summary>

<br/>

Consider this example:
```js
function App() {
  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h2>Welcome Back!</h2>;
  } else {
    return <h2>Please Login</h2>;
  }
}

export default App;
```
Here:
- `isLoggedIn` is true.
- React evaluates the condition.
- Since it is true, the component returns `Welcome Back!`.

<img width="220" height="65" alt="image" src="https://github.com/user-attachments/assets/ee6c5865-9976-4f06-92c4-8d885e4865e3" />


If `isLoggedIn` becomes false, the output will be:
```text
Please Login
```

> **We cannot directly write a normal `if/else` statement inside JSX curly braces. Use it before the `return`, or use a ternary expression inside JSX.**
---

</details>
<!------------------------------>
<details>
  <summary> 3. <b> Conditional Rendering Using the Ternary Operator <code> ? : </code> </b> </summary>

<br/>

> The **ternary operator `? :` is a shorter way to write `if/else`**.

Syntax:
```js
condition ? expressionIfTrue : expressionIfFalse;
```

Example of React:
```js
function App() {
  const isLoggedIn = false;

  return (
    <div>
      {isLoggedIn ? (
        <h2>Welcome Back!</h2>
      ) : (
        <h2>Please Login</h2>
      )}
    </div>
  );
}

export default App;
```
Here:
1. React checks `isLoggedIn`.
2. The value is `false`.
3. Therefore, the expression after `:` is rendered.

Output:
```text
Please Login
```

Another practical example:
```js
function Product() {
  const isAvailable = true;

  return (
    <div>
      <h2>Laptop</h2>

      <p>
        {isAvailable ? "In Stock" : "Out of Stock"}
      </p>
    </div>
  );
}
```
Output:
```text
Laptop
In Stock
```

> Use a ternary operator when you need to choose between two UI outcomes.

---

</details>
<!------------------------------>
<details>
  <summary> 4. <b> Conditional Rendering Using Logical AND (<code>&&</code>) </b> </summary>

<br/>

Sometimes we only want to display something when a condition is true.

For this, React commonly uses `&&`.

Syntax:
```js
{condition && <Component />}
```

Example:
```js
function App() {
  const isAdmin = true;

  return (
    <div>
      <h2>Dashboard</h2>

      {isAdmin && <button>Delete User</button>}
    </div>
  );
}
```

Output:
```text
Dashboard

[Delete User]
```

If `isAdmin` is false, the button is not displayed.

**Important trap: `0 && ...`**

Consider:
```js
function App() {
  const count = 0;

  return (
    <div>
      {count && <h2>New Messages</h2>}
    </div>
  );
}
```
What happens? <br/>
JavaScript evaluates:
```js
0 && "anything"
```
The result is `0`, because `0` is falsy and JavaScript's `&&` returns the first falsy operand. <br/>
React renders the number `0`!

To avoid this:
```js
{count > 0 && <h2>New Messages</h2>}
```
Now the heading only appears when the count is greater than zero.

---

</details>
<!------------------------------>
<details>
  <summary> 5. <b> Rendering Lists Using <code>map()</code> </b> </summary>

<br/>

In real applications, data usually comes from an API or database.

For example, imagine we have five student names:
```js
const students = [
  "Rahul",
  "Amit",
  "Priya",
  "Neha",
  "Ravi"
];
```
How can we display all five names without writing five separate headings?  <br/>
We use JavaScript's `map()` method.

**Example**
```js
function App() {
  const students = [
    "Rahul",
    "Amit",
    "Priya",
    "Neha",
    "Ravi"
  ];

  return (
    <div>
      <h2>Student List</h2>

      {students.map((student) => (
        <p key={student}>{student}</p>
      ))}
    </div>
  );
}

export default App;
```
Output:
<img width="285" height="200" alt="image" src="https://github.com/user-attachments/assets/8b079350-23e2-4def-95ed-3ebea9937707" />


**How does `map()` work?** <br/>
Suppose we execute:
```js
const numbers = [10, 20, 30];

const result = numbers.map((num) => num * 2);

console.log(result);
```
Step by step:
| Iteration | num	| num * 2 |
|-----------|-----|---------|
| 1	        | 10	| 20      |
| 2	        | 20	| 40      |
| 3	        | 30	| 60      |

Output:
```js
[20, 40, 60]
```

Remember:
- `map()` returns a new array.
- It does not change the original array.
- In React, we commonly use it to convert data into JSX elements.

---

</details>
<!------------------------------>
<details>
  <summary> 6. <b> What are Keys in React? </b> </summary>

<br/>

When rendering a list, React expects each sibling element to have a unique and stable `key`.

Example:
```js
const students = ["Rahul", "Amit", "Priya"];

return (
  <div>
    {students.map((student, index) => (
      <p key={index}>{student}</p>
    ))}
  </div>
);
```
Here, `index` is being used as the key.

**But why does React need keys?**

Imagine a list:
```text
Rahul
Amit
Priya
```
Now a new student, Neha, is added at the beginning:
```text
Neha
Rahul
Amit
Priya
```

React needs to identify which items were added, removed, or moved so it can update the UI efficiently and correctly.

Keys help React identify list items between renders.

**Best practice: Use unique IDs**

Suppose our data looks like this:
```js
const students = [
  { id: 101, name: "Rahul" },
  { id: 102, name: "Amit" },
  { id: 103, name: "Priya" }
];
```
Render it like this:
```js
function App() {
  const students = [
    { id: 101, name: "Rahul" },
    { id: 102, name: "Amit" },
    { id: 103, name: "Priya" }
  ];

  return (
    <div>
      {students.map((student) => (
        <p key={student.id}>
          {student.name}
        </p>
      ))}
    </div>
  );
}

export default App;
```

> Best practice: Use stable, unique IDs from your data whenever possible.


Que: **Why avoid array index as key?**

When items are added, removed, or reordered, indexes can change. This can cause React to associate component state with the wrong list item.

Index keys are acceptable for static lists that never change order or length, but stable IDs are preferable.

Also remember: `key` is a special React prop. Your component cannot access it as `props.key`. Pass the ID separately if the component needs it.

---

</details>
<!------------------------------>
<details>
  <summary> 7. <b> Rendering Lists of Objects </b> </summary>

<br/>

Real-world applications usually render objects rather than simple strings.

Example: Employee management system.
```js
function App() {
  const employees = [
    { id: 1, name: "Rahul", salary: 30000 },
    { id: 2, name: "Amit", salary: 40000 },
    { id: 3, name: "Priya", salary: 50000 }
  ];

  return (
    <div>
      <h2>Employee Details</h2>

      {employees.map((employee) => (
        <div key={employee.id}>
          <h3>{employee.name}</h3>
          <p>Salary: ₹{employee.salary}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Output:
<img width="1047" height="367" alt="image" src="https://github.com/user-attachments/assets/8dbfa617-30af-4b37-8357-020f84c5603b" />

Notice that we access object properties using:
```js
employee.name
employee.salary
employee.id
```


---

</details>
<!------------------------------>
<details>
  <summary> 8. <b> Filtering Lists Before Rendering </b> </summary>

<br/>

Suppose we want to display only employees whose salary is greater than ₹35,000.

We can combine `filter()` and `map()`.

```js
function App() {
  const employees = [
    { id: 1, name: "Rahul", salary: 30000 },
    { id: 2, name: "Amit", salary: 40000 },
    { id: 3, name: "Priya", salary: 50000 }
  ];

  return (
    <div>
      <h2>Employees with Salary Above ₹35,000</h2>

      {employees
        .filter((employee) => employee.salary > 35000)
        .map((employee) => (
          <p key={employee.id}>
            {employee.name} - ₹{employee.salary}
          </p>
        ))}
    </div>
  );
}

export default App;
```
Output:
```text
Amit - ₹40000
Priya - ₹50000
```
**Execution flow**

<img width="280" height="300" alt="image" src="https://github.com/user-attachments/assets/a41fa828-bfa8-4227-b4a0-596c72ca6daf" />


---

</details>
<!------------------------------>
<details>
  <summary> 9. <b> Conditional Rendering + Lists Together </b> </summary>

<br/>

Let's create a small product list that shows whether each product is available.

```js
function App() {
  const products = [
    { id: 1, name: "Laptop", available: true },
    { id: 2, name: "Mobile", available: false },
    { id: 3, name: "Keyboard", available: true }
  ];

  return (
    <div>
      <h2>Product List</h2>

      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.name}</h3>

          <p>
            {product.available
              ? "In Stock"
              : "Out of Stock"}
          </p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
This example combines:
- Array of objects.
- `map()`.
- Unique keys.
- Ternary conditional rendering.

These combinations are very common in React applications.


---

</details>
<!------------------------------>
<details>
  <summary> 10. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is conditional rendering in React?**   <br/>
Ans: Conditional rendering means displaying UI elements based on conditions using JavaScript expressions such as `if/else`, ternary operators(`? :`), and logical AND(`&&`).

Q2. What is the **difference between AND `&&` and the ternary operator `? :`**?    <br/>
- && is useful when you want to render something only when a condition is true.
- Ternary is useful when you want to render one of two possible outputs.

Q3. **Why do we use `map()` in React**?   <br/>
Ans: We use `map()` to transform arrays of data into arrays of JSX elements for rendering dynamic lists.

Q4. **Why are keys important in React?**   <br/>
Ans: Keys help React identify which list items have changed, been added, or been removed between renders.

Q5. **Can we use array indexes as keys?**   <br/>
Ans: Yes, but it is not recommended for dynamic lists where items may be inserted, removed, or reordered. Stable unique IDs are better.

Q6. **What happens if we don't provide keys?**   <br/>
Ans: React may show a warning in development, and reconciliation of list items may become less reliable.

Q7. **Can we use `filter()` and `map()` together?**   <br/>
Ans: Yes. `filter()` selects the required elements, and `map()` converts those elements into JSX.

---

</details>
<!------------------------------>

<details>
  <summary> 11. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - Login / Logout

Create a button that toggles between Login and Logout. When logged in, display Welcome Back! Otherwise, display Please Login.

HINT: Use `useState` with a boolean and the ternary operator.

Requirement:
- Create a button that toggles between Login and Logout.
- If logged in, display `Welcome Back!`.
- Otherwise, display `Please Login`.

**`App.jsx`**
```js
import { useState } from "react";

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  function handleLogin() {
    setIsLoggedIn(!isLoggedIn);
  }

  return (
    <div>
      <h2>
        {isLoggedIn ? "Welcome Back!" : "Please Login"}
      </h2>

      <button onClick={handleLogin}>
        {isLoggedIn ? "Logout" : "Login"}
      </button>
    </div>
  );
}

export default App;
```
Here:
1. `useState(false)` means the user is initially logged out.
2. `isLoggedIn` stores the current login status.
3. `setIsLoggedIn()` updates the state.
4. The ternary operator displays the appropriate message and button text.
5. Clicking the button toggles the login status.

Expected behavior:

<img width="765" height="150" alt="image" src="https://github.com/user-attachments/assets/5ef244aa-4212-4f23-aa3e-b1e9d42db3fb" />


> Conditional rendering with `useState` and the ternary operator.


#### Exercise 2 - Show Notifications

Create a notification count. Display 'You have new notifications' only when the count is greater than zero. Otherwise, display 'No new notifications'.

HINT: Use conditional rendering. Be careful with the 0 && JSX issue.

Requirement:
- Create a notification count.
- If count is greater than zero, display `You have new notifications`.
- Otherwise, display `No new notifications`.

**`App.jsx`**
```js
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Notifications</h2>

      <h3>Count: {count}</h3>

      {count > 0 ? (
        <p>You have new notifications</p>
      ) : (
        <p>No new notifications</p>
      )}

      <button onClick={() => setCount(count + 1)}>
        Add Notification
      </button>

      <button onClick={() => setCount(0)}>
        Clear Notifications
      </button>
    </div>
  );
}

export default App;
```
Here: <br/>
The important expression is:
```js
{count > 0 ? (
  <p>You have new notifications</p>
) : (
  <p>No new notifications</p>
)}
```
- When count is greater than zero, the first paragraph is displayed.
- When count is zero, the second paragraph is displayed.

Expected behavior:

<img width="1050" height="240" alt="image" src="https://github.com/user-attachments/assets/49eba60f-2f20-4300-857d-96f699d9aaba" />

Avoid writing:
```js
{count && <p>New Notifications</p>}
```

When `count` is `0`, React can render the number `0` on the screen.

Instead, write:
```js
{count > 0 && <p>New Notifications</p>}
```

#### Exercise 3 - Student List

Create an array of five student objects. Each object should have id, name, and age. Render all students using map() and unique keys.

HINT: Use an array of objects and `key={student.id}`.

Requirement:
- Create five student objects.
- Each object must have `id`, `name`, and `age`.
- Display all students using `map()`.
- Use unique keys.

**`App.jsx`**
```js
function App() {
  const students = [
    { id: 1, name: "Rahul", age: 20 },
    { id: 2, name: "Amit", age: 21 },
    { id: 3, name: "Priya", age: 19 },
    { id: 4, name: "Neha", age: 22 },
    { id: 5, name: "Ravi", age: 20 }
  ];

  return (
    <div>
      <h2>Student List</h2>

      {students.map((student) => (
        <div key={student.id}>
          <h3>{student.name}</h3>
          <p>Age: {student.age}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Explanation:

First, we create an array containing five objects.
```js
const students = [
  { id: 1, name: "Rahul", age: 20 },
  { id: 2, name: "Amit", age: 21 }
];
```

Then, we use `map()`:
```js
students.map((student) => (
  <div key={student.id}>
    <h3>{student.name}</h3>
    <p>Age: {student.age}</p>
  </div>
))
```

For each object:
- `student.name` displays the name.
- `student.age` displays the age.
- `student.id` provides a unique key.

Expected output:

<img width="1073" height="456" alt="image" src="https://github.com/user-attachments/assets/de97018f-8bbd-41d5-8816-ae634eac3acf" />

> Rendering arrays of objects using `map()` and stable unique keys.

#### Exercise 4 - Filter Products

Create a product list containing name and price. Display only products whose price is greater than ₹1,000.

HINT: Combine `filter()` and `map()`.

Requirement:
- Create a product list with name and price.
- Display only products whose price is greater than ₹1,000.

**`App.jsx`**
```js
function App() {
  const products = [
    { id: 1, name: "Mouse", price: 500 },
    { id: 2, name: "Keyboard", price: 1500 },
    { id: 3, name: "Monitor", price: 8000 },
    { id: 4, name: "USB Cable", price: 300 },
    { id: 5, name: "Headphones", price: 2000 }
  ];

  return (
    <div>
      <h2>Products Above ₹1,000</h2>

      {products
        .filter((product) => product.price > 1000)
        .map((product) => (
          <div key={product.id}>
            <h3>{product.name}</h3>
            <p>Price: ₹{product.price}</p>
          </div>
        ))}
    </div>
  );
}

export default App;
```
Step-by-step explanation:

First, `filter()` selects products with prices above ₹1,000.
```js
products.filter((product) => product.price > 1000)
```
Then, `map()` converts the filtered products into JSX.
```js
.map((product) => (
  <div key={product.id}>
    <h3>{product.name}</h3>
    <p>Price: ₹{product.price}</p>
  </div>
))
```

Let's understand the filtering:
| Product	   | Price  | Display? |
|------------|--------|----------|
| Mouse	     | ₹500	  | No       |
| Keyboard	 | ₹1,500	| Yes      |
| Monitor	   | ₹8,000	| Yes      |
| USB Cable	 | ₹300	  | No       |
| Headphones | ₹2,000	| Yes      |

Expected output:

<img width="1066" height="320" alt="image" src="https://github.com/user-attachments/assets/36096791-f875-4205-8cdc-b10737782c5d" />


> Combining `filter()` and `map()` to display selected data.

#### Exercise 5 - Product Availability

Create three products with id, name, and available properties. Display each product with In Stock or Out of Stock depending on availability.

HINT : Use `map()`, unique keys, and a ternary operator.

Requirement:
- Create three products.
- Each product has `id`, `name`, and `available`.
- Display `In Stock` or `Out of Stock` based on availability.

`App.jsx`
```js
function App() {
  const products = [
    { id: 1, name: "Laptop", available: true },
    { id: 2, name: "Mobile", available: false },
    { id: 3, name: "Keyboard", available: true }
  ];

  return (
    <div>
      <h2>Product Availability</h2>

      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.name}</h3>

          <p>
            {product.available
              ? "In Stock"
              : "Out of Stock"}
          </p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Here, The important code is:
```js
{product.available
  ? "In Stock"
  : "Out of Stock"}
```
This is a ternary operator.
- If `available` is `true`, React displays `In Stock`.
- If `available` is `false`, React displays `Out of Stock`.

Expected output:

<img width="1068" height="321" alt="image" src="https://github.com/user-attachments/assets/9d353c1c-bc1b-4de3-b2da-f500816f42c9" />

> **Combining `map()`, unique keys, and conditional rendering.**

---

</details>
<!------------------------------>


<details>
  <summary> 12. <b> Quick Revision </b> </summary>

<br/>

| JS/React feature |	Purpose                             |
|-------------|-------------------------------------------|
| `if/else`	  | Multiple conditional branches             |
| `? :`	      | Choose between two outputs                |
| `&&`	      | Render something when a condition is true |
| `map()`	    | Transform array items into JSX            |
| `filter()`	| Select matching array items               |
| `key`	      | Identify list items between renders       |


</details>
<!------------------------------>

---

### 7. Forms in React: Form Handling, Multiple Inputs, Validation, and Form Libraries.


<details>
  <summary> contents </summary>

Forms are an essential part of almost every React application. As a Full Stack Developer, we'll frequently build:
- Login and registration forms.
- Contact forms.
- Search forms.
- Profile update forms.
- Checkout and payment forms.
- Admin dashboards.


We'll learn how to manage form data, validate user input, and handle submissions professionally.

**Learning objectives**
1. Controlled vs uncontrolled components.
2. Handling multiple form inputs.
3. Managing form state using useState.
4. Form validation in React.
5. Accessing form elements using useRef.
6. Introduction to React Hook Form.


</details>


<details>
  <summary> 1. <b> What is a Form in React? </b> </summary>

<br/>

> **A form collects information from users through input fields**.

For example, a registration form might collect:
- Name
- Email
- Password
- Age

In React, we generally manage form data using component state.

Here's a simple example:
```js
import { useState } from "react";

function App() {
  const [name, setName] = useState("");

  return (
    <div>
      <h2>Registration Form</h2>

      <input
        type="text"
        placeholder="Enter your name"
        value={name}
        onChange={(event) => setName(event.target.value)}
      />

      <p>Your Name: {name}</p>
    </div>
  );
}

export default App;
```
Execution flow:

<img width="502" height="545" alt="image" src="https://github.com/user-attachments/assets/d577cc8c-8d3b-4cb4-8d2a-2a36481aa21d" />


This is the foundation of React form handling.

---

</details>
<!----------------------------->

<details>
  <summary> 2. <b> Controlled Components </b> </summary>

<br/>

> A controlled component is an input element whose value is controlled by React state.

Example:
```js
import { useState } from "react";

function App() {
  const [email, setEmail] = useState("");

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
      />

      <p>Email: {email}</p>
    </div>
  );
}
```
Let's understand the two important properties.

```js
value={email}
```
React state determines what appears inside the input.
```js
onChange={...}
```
Whenever the user types, the event handler updates the state.

#### Important rule

When using `value`, provide an `onChange` handler if the user should be able to edit the field. <br/>
Otherwise, the input will behave as read-only.

**Example: Multiple controlled inputs**
```js
import { useState } from "react";

function RegistrationForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  return (
    <form>
      <input
        type="text"
        placeholder="Name"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />

      <input
        type="email"
        placeholder="Email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <h3>{name}</h3>
      <p>{email}</p>
    </form>
  );
}

export default RegistrationForm;
```
This works, but imagine a form with 10 or 15 inputs.

Managing a separate state variable for every field can become repetitive.

We will see a better approach.

---

</details>
<!----------------------------->


<details>
  <summary> 3. <b> Managing Multiple Inputs with One State Object </b> </summary>

<br/>

Instead of creating separate state variables, we can store all form data inside one object.

```js
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: ""
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value
    }));
  }

  return (
    <form>
      <input
        type="text"
        name="name"
        placeholder="Name"
        value={formData.name}
        onChange={handleChange}
      />

      <input
        type="email"
        name="email"
        placeholder="Email"
        value={formData.email}
        onChange={handleChange}
      />

      <input
        type="password"
        name="password"
        placeholder="Password"
        value={formData.password}
        onChange={handleChange}
      />

      <pre>{JSON.stringify(formData, null, 2)}</pre>
    </form>
  );
}

export default RegistrationForm;
```
Let's understand the most important code
```js
const { name, value } = event.target;

setFormData((previousData) => ({
  ...previousData,
  [name]: value
}));
```
Suppose the user enters `Rahul` into the name input.

The event gives us:
```js
name = "name";
value = "Rahul";
```

The spread operator preserves the other fields, and `[name]` updates the appropriate property.

Result:
```js
{
  name: "Rahul",
  email: "",
  password: ""
}
```
When the user enters an email, the same function updates the email property.

> Imp: This pattern is commonly used in React applications to manage multiple form fields with a single change handler.

---

</details>
<!----------------------------->

<details>
  <summary> 4. <b> Handling Form Submission </b> </summary>

<br/>

When users click Submit, we usually need to:
1. Collect form data.
2. Validate the data.
3. Send the data to a backend API.
4. Display a success or error message.

Let's first understand form submission.
```js
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    console.log("Submitted Email:", email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Enter email"
      />

      <button type="submit">Submit</button>
    </form>
  );
}

export default LoginForm;
```

Que: **Why do we use `event.preventDefault()`?** <br/>
HTML forms normally perform a browser navigation or page reload when submitted.

In a React single-page application, we generally want to handle submission ourselves.

```js
event.preventDefault();
```
This prevents the default browser action.


Que: **What is the difference between `onClick` and `onSubmit`?**
- `onClick` handles a click on an element.
- `onSubmit` handles form submission, including submission through the Enter key in applicable inputs.

For form submission, prefer `onSubmit` on the form.


---

</details>
<!----------------------------->

<details>
  <summary> 5. <b> Form Validation in React </b> </summary>

<br/>

Form validation checks whether the information entered by a user satisfies certain rules.

For example:
| Field	    | Validation rule      |
|-----------|----------------------|
| Name	    | Required             |
| Email	    | Valid email format   |
| Password	| Minimum 6 characters |
| Age	      | Must be 18 or above  |

Let's implement these rules.

**Complete registration form with validation**

```js
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    age: ""
  });

  const [errors, setErrors] = useState({});
  const [success, setSuccess] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value
    }));
  }

  function validateForm() {
    const newErrors = {};

    if (!formData.name.trim()) {
      newErrors.name = "Name is required";
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
      newErrors.email = "Enter a valid email";
    }

    if (formData.password.length < 6) {
      newErrors.password = "Password must be at least 6 characters";
    }

    if (
      formData.age.trim() === "" ||
      !Number.isFinite(Number(formData.age)) ||
      Number(formData.age) < 18
    ) {
      newErrors.age = "Age must be 18 or above";
    }

    return newErrors;
  }

  function handleSubmit(event) {
    event.preventDefault();

    setSuccess("");

    const validationErrors = validateForm();

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length === 0) {
      setSuccess("Registration successful!");
      console.log("Form Data:", {
        name: formData.name,
        email: formData.email,
        age: formData.age
      });
    }
  }

  return (
    <div>
      <h2>Registration Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          name="name"
          placeholder="Enter name"
          value={formData.name}
          onChange={handleChange}
        />
        <p>{errors.name}</p>

        <input
          name="email"
          type="email"
          placeholder="Enter email"
          value={formData.email}
          onChange={handleChange}
        />
        <p>{errors.email}</p>

        <input
          name="password"
          type="password"
          placeholder="Enter password"
          value={formData.password}
          onChange={handleChange}
        />
        <p>{errors.password}</p>

        <input
          name="age"
          type="number"
          placeholder="Enter age"
          value={formData.age}
          onChange={handleChange}
        />
        <p>{errors.age}</p>

        <button type="submit">Register</button>
      </form>

      {success && <h3>{success}</h3>}
    </div>
  );
}

export default RegistrationForm;
```
Let's understand the validation logic

**Step 1: Create an errors object**
```js
const newErrors = {};
```
Initially, there are no errors.

**Step 2: Check each field**
```js
if (!formData.name.trim()) {
  newErrors.name = "Name is required";
}
```
The `trim()` method removes leading and trailing spaces. This prevents a user from passing validation by entering only spaces.

**Step 3: Validate email**
```js
if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
  newErrors.email = "Enter a valid email";
}
```
This regular expression checks for a basic email structure.

**Step 4: Validate password**
```js
if (formData.password.length < 6) {
  newErrors.password = "Password must be at least 6 characters";
}
```

**Step 5: Validate age**
```js
if (
  formData.age.trim() === "" ||
  !Number.isFinite(Number(formData.age)) ||
  Number(formData.age) < 18
) {
  newErrors.age = "Age must be 18 or above";
}
```
We check for an empty value separately because `Number("")` returns `0`.

**Step 6: Check whether errors exist**
```js
if (Object.keys(validationErrors).length === 0) {
  setSuccess("Registration successful!");
}
```
`Object.keys()` returns an array of object keys.

If there are no keys, validation has passed.

<img width="1082" height="607" alt="image" src="https://github.com/user-attachments/assets/aee2cc9d-11f4-4ca0-8898-b97db0ab2ca9" />

> Imp security note: ***Client-side validation improves user experience, but it is not a security boundary. Always validate submitted data on the backend too. Never log or expose passwords.***

---

</details>
<!----------------------------->

<details>
  <summary> 6. <b> Controlled vs Uncontrolled Components </b> </summary>


#### Controlled component

React state controls the input value.

```js
import { useState } from "react";

function App() {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
    />
  );
}
```

#### Uncontrolled component

The DOM maintains the current input value. React can read it when needed using a ref.

```js
import { useRef } from "react";

function App() {
  const nameRef = useRef(null);

  function handleSubmit() {
    alert(nameRef.current.value);
  }

  return (
    <div>
      <input
        type="text"
        ref={nameRef}
        defaultValue="Rahul"
      />

      <button onClick={handleSubmit}>
        Submit
      </button>
    </div>
  );
}

export default App;
```

#### Difference Controlled component between Uncontrolled component

| Controlled	                    | Uncontrolled                       |
|---------------------------------|------------------------------------|
| Value managed by React state	  | Value managed by DOM               |
| Uses `value`	                  | Commonly uses defaultValue         |
| Uses `onChange` to update state	| Uses `ref` to read the value       |
| Easy to validate while typing	  | Useful for simple DOM-based access |
| Common in React forms	          | Useful in some specialized cases   |

> **Controlled components are generally preferred when the application needs to track, validate, or dynamically respond to input changes.**

---

</details>
<!----------------------------->

<details>
  <summary> 7. <b> Understanding <code>useRef</code> in Form Handling </b> </summary>

<br/>

`useRef` is a React Hook that stores a reference to a value or DOM element without triggering a re-render when the ref changes.

Example:
```js
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current.focus();
  }

  return (
    <div>
      <input
        ref={inputRef}
        placeholder="Enter your name"
      />

      <button onClick={focusInput}>
        Focus Input
      </button>
    </div>
  );
}

export default App;
```

What happens here?
1. `useRef(null)` creates a ref object.
2. `ref={inputRef}` connects it to the input element.
3. React assigns the actual DOM element to `inputRef.current`.
4. Calling `focus()` places the cursor inside the input.

<img width="1077" height="257" alt="image" src="https://github.com/user-attachments/assets/9494c2e9-61fb-4c81-b643-59f0074eb6cd" />

> Unlike state, changing `ref.current` does not trigger a React re-render.

---

</details>
<!----------------------------->

<details>
  <summary> 8. <b> Introduction to React Hook Form </b> </summary>

<br/>

When forms become large, writing all state management and validation manually can be repetitive.

For example:
- 15 input fields.
- Different validation rules.
- Error messages for every field.
- Submission and reset logic.
  
A popular library called **React Hook Form** helps simplify this work.

Official documentation: [React Hook Form documentation](https://react-hook-form.com/).


#### Installation

In your VS Code terminal, inside your React project:
```bash
npm install react-hook-form
```

#### Basic example

```js
import { useForm } from "react-hook-form";

function RegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm();

  function onSubmit(data) {
    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("name", {
          required: "Name is required"
        })}
        placeholder="Enter name"
      />

      {errors.name && <p>{errors.name.message}</p>}

      <input
        {...register("email", {
          required: "Email is required",
          pattern: {
            value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
            message: "Invalid email address"
          }
        })}
        placeholder="Enter email"
      />

      {errors.email && <p>{errors.email.message}</p>}

      <button type="submit">Register</button>
    </form>
  );
}

export default RegistrationForm;
```

#### Important methods

| Method	           | Purpose                          |
|--------------------|----------------------------------|
| `useForm()`	       | Initializes form management      |
| `register()`	     | Connects an input to the form    |
| `handleSubmit()`	 | Validates and handles submission |
| `formState.errors` | Contains validation errors       |
| `reset()`	         | Resets form values               |
| `watch()`	         | Watches field values             |

What does this mean?
```js
{...register("name", {
  required: "Name is required"
})}
```

The spread operator applies the input properties and event handlers provided by React Hook Form.

React Hook Form can manage many form interactions without requiring a separate useState variable for each input.


---

</details>
<!----------------------------->

<details>
  <summary> 9. <b> Real-World React Form Flow </b> </summary>

<br/>

A typical full-stack registration form follows this flow:

<img width="666" height="466" alt="image" src="https://github.com/user-attachments/assets/c15c8169-e057-4f4b-ae39-0bdcf74e714e" />

This is how React forms connect to backend development.

---

</details>
<!----------------------------->

<details>
  <summary> 10. <b> Questions and Answers </b> </summary>

<br/>

Q1. What is a **controlled component** in React?  </br>
Ans: A controlled component is an input element whose value is managed by React state through value and `onChange`.

Q2. What is an **uncontrolled component**?  </br>
Ans: An uncontrolled component stores its current value in the DOM. React can access it using `useRef`.

Q3. What is the **difference between `value` and `defaultValue`?**  </br>
- `value` sets the current value of a controlled input.
- `defaultValue` sets the initial value of an uncontrolled input.

Q4. **Why do we use `preventDefault()` in form submission?**  </br>
Ans: To prevent the browser's default form submission behavior, such as page navigation or reload, so React can handle the submission.

Q5. **What is `useRef`?**  </br>
Ans: `useRef` is a Hook used to store a mutable value or reference a DOM element without causing a re-render when its value changes.

Q6. **What is React Hook Form?**  </br>
Ans: It is a library for managing React forms and validation with less repetitive code.

Q7. **Why is server-side validation necessary?**  </br>
Ans: Users can bypass client-side validation. The backend must independently verify all incoming data before processing it.

Q8. What is the **difference between `onChange` and `onSubmit`?**  </br>
- `onChange` handles changes to input values.
- `onSubmit` handles the submission of the form.

---

</details>
<!----------------------------->

<details>
  <summary> 11. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - Controlled Login Form

Build a login form with email and password. Use one state object to manage both fields. Display the email after submission, but never display the password.

HINT: Use `useState`, `handleChange`, and `handleSubmit`.

Requirements:
- Create email and password inputs.
- Manage both fields using one state object.
- Display the email after submission.
- Never display the password.

`LoginForm.jsx`
```js
import { useState } from "react";

function LoginForm() {
  const [formData, setFormData] = useState({
    email: "",
    password: ""
  });

  const [submittedEmail, setSubmittedEmail] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();

    setSubmittedEmail(formData.email);
  }

  return (
    <div>
      <h2>Login Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="email"
          name="email"
          placeholder="Enter email"
          value={formData.email}
          onChange={handleChange}
          required
        />

        <br /><br />

        <input
          type="password"
          name="password"
          placeholder="Enter password"
          value={formData.password}
          onChange={handleChange}
          required
        />

        <br /><br />

        <button type="submit">Login</button>
      </form>

      {submittedEmail && (
        <h3>Logged in Email: {submittedEmail}</h3>
      )}
    </div>
  );
}

export default LoginForm;
```
Here:
1. `formData` stores email and password in one object.
2. `handleChange()` updates whichever input changes.
3. `event.target.name` identifies the input field.
4. `event.target.value` gets its current value.
5. `handleSubmit()` prevents the page reload.
6. The submitted email is displayed separately.

Important code:
```js
setFormData((prevData) => ({
  ...prevData,
  [name]: value
}));
```
For example, if the user enters `rahul@gmail.com`, React updates only the email property while preserving the password property.

Expected output:
```text
Login Form

Email: rahul@gmail.com
Password: ********

[Login]

Logged in Email: rahul@gmail.com
```
The password is never displayed.

Que: **Why do we use name attributes in multiple controlled inputs?** <br/>
Ans: The `name` attribute identifies which field changed, allowing one event handler to update multiple fields dynamically.


#### Exercise 2 - Registration Form Validation

Create a form with name, email, password, and age. Validate required name, email format, password length of at least 8 characters, and age of at least 18. Display field-specific error messages.

HINT: Use an errors object and O`bject.keys(errors).length`.

Requirements:
| Field	    | Validation           |
|-----------|----------------------|
| Name	    | Required             |
| Email	    | Valid email format   |
| Password	| Minimum 8 characters |
| Age	      | At least 18          |

**`RegistrationForm.jsx`**
```js
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    age: ""
  });

  const [errors, setErrors] = useState({});
  const [success, setSuccess] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));
  }

  function validateForm() {
    const newErrors = {};

    // Validate name
    if (!formData.name.trim()) {
      newErrors.name = "Name is required";
    }

    // Validate email
    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (!emailPattern.test(formData.email)) {
      newErrors.email = "Enter a valid email";
    }

    // Validate password
    if (formData.password.length < 8) {
      newErrors.password =
        "Password must contain at least 8 characters";
    }

    // Validate age
    if (
      formData.age.trim() === "" ||
      !Number.isFinite(Number(formData.age)) ||
      Number(formData.age) < 18
    ) {
      newErrors.age = "Age must be at least 18";
    }

    return newErrors;
  }

  function handleSubmit(event) {
    event.preventDefault();

    setSuccess("");

    const validationErrors = validateForm();

    setErrors(validationErrors);

    if (Object.keys(validationErrors).length === 0) {
      setSuccess("Registration successful!");

      console.log("Registration Data:", {
        name: formData.name,
        email: formData.email,
        age: formData.age
      });
    }
  }

  return (
    <div>
      <h2>Registration Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          name="name"
          placeholder="Enter name"
          value={formData.name}
          onChange={handleChange}
        />

        <p>{errors.name}</p>

        <input
          type="email"
          name="email"
          placeholder="Enter email"
          value={formData.email}
          onChange={handleChange}
        />

        <p>{errors.email}</p>

        <input
          type="password"
          name="password"
          placeholder="Enter password"
          value={formData.password}
          onChange={handleChange}
        />

        <p>{errors.password}</p>

        <input
          type="number"
          name="age"
          placeholder="Enter age"
          value={formData.age}
          onChange={handleChange}
        />

        <p>{errors.age}</p>

        <button type="submit">Register</button>
      </form>

      {success && <h3>{success}</h3>}
    </div>
  );
}

export default RegistrationForm;
```
Let's understand the validation logic

**1. Create an empty errors object**
```js
const newErrors = {};
```
We will store validation errors in this object.


**2. Validate name**
```js
if (!formData.name.trim()) {
  newErrors.name = "Name is required";
}
```
`trim()` removes leading and trailing spaces. A name containing only spaces will fail validation.

**3. Validate email**
```js
const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

if (!emailPattern.test(formData.email)) {
  newErrors.email = "Enter a valid email";
}
```
The regular expression checks for a basic email format.

**4. Validate password**
```js
if (formData.password.length < 8) {
  newErrors.password = "Password must contain at least 8 characters";
}
```

**5. Validate age**
```js
if (
  formData.age.trim() === "" ||
  !Number.isFinite(Number(formData.age)) ||
  Number(formData.age) < 18
) {
  newErrors.age = "Age must be at least 18";
}
```
We check for an empty value separately because `Number("")` returns `0`.

**6. Check whether validation passed**
```js
if (Object.keys(validationErrors).length === 0) {
  setSuccess("Registration successful!");
}
```
`Object.keys()` returns an array containing the object's keys.

If the array is empty, there are no validation errors.

**Example output when validation fails**:
```text
Registration Form

Name: Rahul
Email: rahulgmail.com
Password: 123
Age: 16

Errors:
Enter a valid email
Password must contain at least 8 characters
Age must be at least 18
```

**Example output when validation passes**:
```text
Registration successful!
```


#### Exercise 3 - Uncontrolled Form with useRef

Create a form with name and email inputs. Use useRef to read both values when the user clicks Submit.

HINT: Create two refs and access `ref.current.value`.

Requirements:
- Create name and email inputs.
- Use `useRef` to access their values.
- Display the values after clicking Submit.

`UncontrolledForm.jsx`
```js
import { useRef, useState } from "react";

function UncontrolledForm() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);

  const [submittedData, setSubmittedData] = useState(null);

  function handleSubmit(event) {
    event.preventDefault();

    const name = nameRef.current.value;
    const email = emailRef.current.value;

    setSubmittedData({ name, email });
  }

  return (
    <div>
      <h2>Uncontrolled Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          ref={nameRef}
          placeholder="Enter name"
          defaultValue=""
          required
        />

        <br /><br />

        <input
          type="email"
          ref={emailRef}
          placeholder="Enter email"
          defaultValue=""
          required
        />

        <br /><br />

        <button type="submit">Submit</button>
      </form>

      {submittedData && (
        <div>
          <h3>Submitted Details</h3>
          <p>Name: {submittedData.name}</p>
          <p>Email: {submittedData.email}</p>
        </div>
      )}
    </div>
  );
}

export default UncontrolledForm;
```
Let's understand `useRef`
```js
const nameRef = useRef(null);
const emailRef = useRef(null);
```
These create two references.

We connect them to inputs:
```js
<input ref={nameRef} />
<input ref={emailRef} />
```

When the form is submitted, we read their values:
```js
const name = nameRef.current.value;
const email = emailRef.current.value;
```

**How it works**:

<img width="526" height="437" alt="image" src="https://github.com/user-attachments/assets/9bc8f4d5-3c16-417e-ba64-9cce4e7d5c95" />

Que: **Does changing `ref.current` cause a re-render?** <br/>
Ans: No. Updating `ref.current` does not trigger a React re-render.

#### Exercise 4 - Reset Form

Create a controlled registration form with name, email, and password. Add a Reset button that clears all fields and errors.

HINT: Use setFormData with initial values and `setErrors({})`.

Requirements:
- Create a controlled registration form.
- Include name, email, and password.
- Add a Reset button.
- Clear all inputs and errors when Reset is clicked.

`ResetForm.jsx`
```js
import { useState } from "react";

const initialFormData = {
  name: "",
  email: "",
  password: ""
};

function ResetForm() {
  const [formData, setFormData] = useState(initialFormData);
  const [errors, setErrors] = useState({});
  const [message, setMessage] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((prevData) => ({
      ...prevData,
      [name]: value
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();

    const newErrors = {};

    if (!formData.name.trim()) {
      newErrors.name = "Name is required";
    }

    if (!formData.email.includes("@")) {
      newErrors.email = "Enter a valid email";
    }

    if (formData.password.length < 6) {
      newErrors.password = "Password must be at least 6 characters";
    }

    setErrors(newErrors);

    if (Object.keys(newErrors).length === 0) {
      setMessage("Form submitted successfully!");
    } else {
      setMessage("");
    }
  }

  function handleReset() {
    setFormData(initialFormData);
    setErrors({});
    setMessage("");
  }

  return (
    <div>
      <h2>Registration Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          name="name"
          placeholder="Enter name"
          value={formData.name}
          onChange={handleChange}
        />

        <p>{errors.name}</p>

        <input
          name="email"
          type="email"
          placeholder="Enter email"
          value={formData.email}
          onChange={handleChange}
        />

        <p>{errors.email}</p>

        <input
          name="password"
          type="password"
          placeholder="Enter password"
          value={formData.password}
          onChange={handleChange}
        />

        <p>{errors.password}</p>

        <button type="submit">Submit</button>

        <button type="button" onClick={handleReset}>
          Reset
        </button>
      </form>

      <p>{message}</p>
    </div>
  );
}

export default ResetForm;
```
Let's understand the reset function

```js
function handleReset() {
  setFormData(initialFormData);
  setErrors({});
  setMessage("");
}
```
Three things happen:
1. Form data is restored to its initial empty values.
2. All validation errors are cleared.
3. Any success or error message is cleared.


Imp concept:
```js
<button type="button" onClick={handleReset}>
  Reset
</button>
```
Why `type="button"`? <br/>
Because a button inside a form defaults to `type="submit"` if no type is specified. We don't want the Reset button to submit the form.

#### Exercise 5 - React Hook Form

Create a registration form using React Hook Form. Validate name as required, email using a pattern, and password with a minimum length of 8 characters. Display the corresponding error messages.

HINT: Use `register()`, `handleSubmit()`, and `formState.errors`.

Requirements:
- Use React Hook Form.
- Name is required.
- Email must match an email pattern.
- Password must contain at least 8 characters.
- Display validation errors.

**Step 1: Install React Hook Form**

Open the VS Code terminal inside your React project.
```bash
npm install react-hook-form
```

**Step 2: Create `RegistrationForm.jsx`**
```js
import { useForm } from "react-hook-form";

function RegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm();

  function onSubmit(data) {
    console.log("Registration Data:", {
      name: data.name,
      email: data.email
    });

    alert("Registration successful!");
  }

  return (
    <div>
      <h2>Registration Form</h2>

      <form onSubmit={handleSubmit(onSubmit)}>
        {/* Name */}
        <input
          {...register("name", {
            required: "Name is required"
          })}
          placeholder="Enter name"
        />

        {errors.name && (
          <p>{errors.name.message}</p>
        )}

        {/* Email */}
        <input
          {...register("email", {
            required: "Email is required",
            pattern: {
              value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
              message: "Enter a valid email"
            }
          })}
          placeholder="Enter email"
        />

        {errors.email && (
          <p>{errors.email.message}</p>
        )}

        {/* Password */}
        <input
          type="password"
          {...register("password", {
            required: "Password is required",
            minLength: {
              value: 8,
              message: "Password must be at least 8 characters"
            }
          })}
          placeholder="Enter password"
        />

        {errors.password && (
          <p>{errors.password.message}</p>
        )}

        <button type="submit">Register</button>
      </form>
    </div>
  );
}

export default RegistrationForm;
```
Let's understand the important methods

1. `useForm()`
```js
const {
  register,
  handleSubmit,
  formState: { errors }
} = useForm();
```
Initializes form management and gives us useful methods.

2. `register()`
```js
{...register("name", {
  required: "Name is required"
})}
```
Connects the input to React Hook Form and specifies validation rules.

3. `handleSubmit()`
```js
<form onSubmit={handleSubmit(onSubmit)}>
```
Runs the form validation before calling `onSubmit`.

4. `errors`
```js
{errors.name && <p>{errors.name.message}</p>}
```
Displays the error message when the name validation fails.

5. `onSubmit(data)`

Receives the validated form data. <br/>
We intentionally avoid logging the password.


---

</details>
<!----------------------------->

<details>
  <summary> 12. <b>  Quick Revision </b> </summary>

<br/>

| Topic	                  | Key takeaway                      |
|-------------------------|-----------------------------------|
| Controlled components	  | State manages input values        |
| Uncontrolled components	| DOM manages input values          |
| `useState`	            | Stores form data                  |
| `useRef`	              | Accesses DOM elements             |
| `onChange`	            | Tracks input changes              |
| `onSubmit`	            | Handles form submission           |
| `preventDefault()`	    | Prevents default browser behavior |
| React Hook Form	        | Simplifies form management        |
| Validation	            | Checks user input                 |
| Backend validation	    | Essential for security            |

| Feature	           | Manual React Forms	       | React Hook Form           |
|--------------------|---------------------------|---------------------------|
| State management	 | Usually `useState`	       | Managed by the library    |
| Validation	       | Write manually	           | Built-in validation rules |
| Input registration | `value`, `onChange`	     | `register()`              |
| Submission	       | `onSubmit` handler	       | `handleSubmit()`          |
| Error handling	   | Custom errors object	     | `formState.errors`        |
| Best use	         | Learning and simple forms | Larger, complex forms     |

Important concepts to remember
1. **Controlled component**: Input value is managed by React state.
2. **Uncontrolled component**: Input value is managed by the DOM.
3. **`useRef`**: Accesses DOM elements without triggering a re-render.
4. **Validation**: Checks whether user input satisfies defined rules.
5. **React Hook Form**: Simplifies form handling and validation.

Remember that both manual React validation and React Hook Form validation should be complemented by backend validation in a real full-stack application.

---

</details>
<!----------------------------->

<details>
  <summary> 13. <b> Quiz </b> </summary>

<br/>

Q1. **Which Hook is commonly used to manage controlled form inputs**?
- [ ] A. `useEffect`
- [ ] B. **`useState`**
- [ ] C. `useMemo`
- [ ] D. `useContext`

> ***`useState` stores the current form values and updates the UI.***

Q2. **Which property accesses the value of an uncontrolled input using a `ref`**?
- [ ] A. `ref.value`
- [x] B. **`ref.current.value`**
- [ ] C. `ref.target.value`
- [ ] D. `ref.state.value`

> ***The DOM element is available through `ref.current`, and its value through `ref.current.value`.***

Q3. **What happens when you update `ref.current`**?
- [ ] A. Component always re-renders
- [ ] B. Page reloads
- [x] C. **It does not trigger a re-render**
- [ ] D. State resets

> ***Changing a `ref` does not trigger a React render.***

Q4. **What does React Hook Form's register() do**?
- [x] A. **Registers an input and its validation rules**
- [ ] B. Creates a database
- [ ] C. Navigates to another page
- [ ] D. Resets React state

> ***`register()` connects an input to React Hook Form and applies its configuration.***

Q5. **Why is backend validation necessary**?
- [ ] A. To improve CSS
- [ ] B. To prevent page reload
- [ ] C. To make inputs controlled
- [x] D. **Client-side checks can be bypassed**

> ***The server must validate incoming data independently because clients cannot be trusted.***


</details>
<!----------------------------->


---

### 8. `useEffect` Hook and Side Effects

<details>
  <summary> Contents </summary>

`useEffect` is one of the most important React Hooks because it is used to handle API calls, timers, event listeners, subscriptions, and other operations outside the normal rendering process.

We'll cover API calls, dependency arrays, cleanup functions, and real-world React examples.

- What are side effects?
- `useEffect()` syntax.
- Dependency array and its three behaviors.
- API calls using `fetch()`.
- Cleanup functions.


</details>

<details>
  <summary> 1. <b> What are side effects? </b> </summary>

<br/>

> A side effect is an operation that interacts with something outside the component's rendering process.

Examples:
- Fetching data from an API.
- Setting a timer using `setTimeout()` or `setInterval()`.
- Adding an event listener.
- Updating the document title.
- Subscribing to a service.

Consider this component:
```js
function App() {
  document.title = "My React App";

  return <h1>Hello React</h1>;
}
```
Here, `document.title` changes the browser tab title. This is a side effect.

React provides the `useEffect` Hook to handle such operations.

---

</details>
<!----------------------------->


<details>
  <summary> 2. <b> What is <code>useEffect</code>? </b> </summary>

<br/>

`useEffect` is a React Hook that lets you synchronize a component with external systems.

Syntax:
```js
import { useEffect } from "react";

useEffect(() => {
  // Side effect code

  return () => {
    // Cleanup code (optional)
  };
}, [dependencies]);
```

There are two important parts:
1. Effect function: contains the side-effect logic.
2. Dependency array: determines when the effect runs again.


---

</details>
<!----------------------------->

<details>
  <summary> 3. <b> Three ways to use <code>useEffect</code> </b> </summary>

<br/>

**1. Without a dependency array**
```js
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Component rendered");
  });

  return (
    <>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </>
  );
}
```
Behavior: Runs after every render where the effect is committed.

For example:
- Initial render -> effect runs.
- Click Increase -> component renders again -> effect runs.
- Click Increase again -> effect runs again.

**1. With an empty dependency array `[]`**
```js
useEffect(() => {
  console.log("Component mounted");
}, []);
```
Behavior: Runs after the initial mount.

Typical use cases:
- Initial data fetching.
- Initial setup.
- Setting up subscriptions.

In React StrictMode, development builds may run an additional setup-and-cleanup cycle to help identify unsafe effects. So don't assume exactly one execution in development.

**3. With dependencies `[count]`**
```js
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Count changed:", count);
  }, [count]);

  return (
    <>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </>
  );
}
```
Behavior:
- Runs after the initial mount.
- Runs again when `count` changes.
- Does not run just because an unrelated state value changes.


Quick comparison
| Dependency array	| When effect runs                     |
|-------------------|--------------------------------------|
| No array	        | After every render                   |
| `[]`	            | After initial mount                  |
| `[count]`	        | After mount and when `count` changes |
| `[count, name]`	  | After mount and when either changes  |

---

</details>
<!----------------------------->

<details>
  <summary> 4. <b> Practical example - Updating the browser title </b> </summary>

<br/>

```js
import { useEffect, useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default App;
```
Execution:
1. Initial count is `0`.
2. Effect updates the browser title to `Count: 0`.
3. Click Increase.
4. Count becomes `1`.
5. Effect runs again and updates the title to `Count: 1`.


<img width="391" height="171" alt="image" src="https://github.com/user-attachments/assets/0cab702a-20d5-49d2-8c90-15fb88402ada" />


---

</details>
<!----------------------------->

<details>
  <summary> 5. <b> API calls using <code>useEffect</code> </b> </summary>

<br/>

Suppose we want to fetch users from an API when the component loads.

```js
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <div>
      <h2>User List</h2>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```
Let's understand the execution flow:

<img width="1065" height="570" alt="image" src="https://github.com/user-attachments/assets/e14be112-7bb4-48c4-86c8-4ae893f1863d" />


> Imp point: **Do not make the effect callback itself `async`.**

Incorrect:
```js
useEffect(async () => {
  const response = await fetch("/api/users");
}, []);
```

Correct:
```js
useEffect(() => {
  async function loadData() {
    const response = await fetch("/api/users");
    const data = await response.json();
    console.log(data);
  }

  loadData();
}, []);
```

The effect callback should return either nothing or a cleanup function, not a Promise.

---

</details>
<!----------------------------->


<details>
  <summary> 6. <b> Cleanup function in <code>useEffect</code> </b> </summary>

<br/>

Sometimes side effects need to be cleaned up when a component unmounts or before an effect runs again.

Examples:
- Clearing timers.
- Removing event listeners.
- Unsubscribing from services.
- Aborting an API request.


#### Example: Timer

```js
import { useEffect, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setSeconds((previous) => previous + 1);
    }, 1000);

    return () => {
      clearInterval(timer);
      console.log("Timer cleaned up");
    };
  }, []);

  return <h2>Seconds: {seconds}</h2>;
}

export default Timer;
```
What happens?
1. Component mounts.
2. `setInterval()` starts.
3. Every second, the state increases.
4. Component unmounts.
5. Cleanup function runs and clears the timer.

<img width="385" height="337" alt="image" src="https://github.com/user-attachments/assets/502320b5-4e15-4803-aac8-661aa7d406ff" />

#### Example: Event listener cleanup

```js
useEffect(() => {
  function handleResize() {
    console.log("Window resized");
  }

  window.addEventListener("resize", handleResize);

  return () => {
    window.removeEventListener("resize", handleResize);
  };
}, []);
```
Without cleanup, unnecessary listeners can remain active and cause bugs or memory leaks.


---

</details>
<!----------------------------->

<details>
  <summary> 7. <b> Common <code>useEffect</code> mistakes </b> </summary>

<br/>

**Mistake 1 - Infinite loop**
```js
useEffect(() => {
  setCount(count + 1);
}, [count]);
```
Why is this problematic?
1. `count` changes.
2. Effect runs.
3. Effect updates `count`.
4. Component renders again.
5. Effect runs again.

This creates an infinite update loop.

**Mistake 2 - Missing dependencies**
```js
useEffect(() => {
  console.log(userName);
}, []);
```
If `userName` changes later, this effect won't rerun. Include the reactive value in the dependency array when the effect needs to stay synchronized with it.


**Mistake 3 - Fetching on every render**
```js
useEffect(() => {
  fetch("/api/users");
});
```
Without a dependency array, the effect runs after every render. If it updates state, this can cause repeated API requests.


---

</details>
<!----------------------------->

<details>
  <summary> 8. <b> 8. <code>useEffect</code> Questions Answers </b> </summary>

<br/>

Q1. What is useEffect?
Answer: useEffect is a React Hook used to perform side effects, such as API calls, timers, event listeners, and subscriptions, after React commits a render.

Q2. What is the difference between useEffect and useState?
useState	useEffect
Manages component state	Handles side effects
State updates trigger rendering	Runs after committed rendering
Returns state and setter	Accepts effect and dependencies

Q3. Why do we use a cleanup function?
Answer: To release resources such as timers, event listeners, and subscriptions when they are no longer needed.

Q4. Can we make useEffect async?
Answer: The effect callback itself should not be async because it must return either nothing or a cleanup function. We can define and call an async function inside it.

Q5. What happens if we omit the dependency array?
Answer: The effect runs after every committed render.

---

</details>
<!----------------------------->

<details>
  <summary> 9. <b> Coding practice </b> </summary>


#### Exercise 1. Create a Counter component that updates the browser document title whenever the count changes.

Hint: Use `useState`, `useEffect` and `[count]`.

Solution:
```js
import { useState, useEffect } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```
Here:
1. `useState(0)` initializes count to 0.
2. `useEffect()` runs after the component's initial render.
3. `document.title` updates the browser tab title.
4. Whenever count changes, the effect runs again.
5. `[count]` tells React to track changes to count.

Expected behavior:

<img width="582" height="230" alt="image" src="https://github.com/user-attachments/assets/3d8cbe39-7a4b-421f-a87a-2804d81fe82b" />



#### Exercise 2. Create a component that displays the current window width. Update it whenever the browser window is resized.

Hint: Use `window.innerWidth`, resize event listener and cleanup.

Window width detector
```js
import { useState, useEffect } from "react";

function WindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return (
    <div>
      <h2>Window Width: {width}px</h2>
    </div>
  );
}

export default WindowWidth;
```
Here:
1. `window.innerWidth1` gets the current browser width.
2. `addEventListener()` listens for resize events.
3. `handleResize()` updates the width state.
4. React renders the component again with the new width.
5. The cleanup function removes the event listener when the component unmounts.

Example output:

<img width="552" height="85" alt="image" src="https://github.com/user-attachments/assets/ea1a14d9-384d-47c2-9b56-402796fbeb75" />


> **Always remove event listeners inside the cleanup function when they are no longer needed.**

#### Exercise 3. Create a Timer component that increases seconds every second and clears the interval when unmounted.

Hint: Use `setInterval` and `clearInterval` inside the cleanup function.

Timer using `setInterval`
```js
import { useState, useEffect } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setSeconds((previousSeconds) => previousSeconds + 1);
    }, 1000);

    return () => {
      clearInterval(timer);
      console.log("Timer stopped");
    };
  }, []);

  return (
    <div>
      <h2>Timer: {seconds} seconds</h2>
    </div>
  );
}

export default Timer;
```
Here:
- `setInterval()` executes a callback repeatedly every 1000 milliseconds.
- `setSeconds()` updates the state.
- `previousSeconds + 1` uses the functional state updater to get the latest state.
- `clearInterval(timer)` stops the timer during cleanup.

Expected output:

<img width="1056" height="346" alt="image" src="https://github.com/user-attachments/assets/a30dac43-2dba-49c1-954c-83c32b7a44bf" />


> Remember: If you forget `clearInterval()`, the timer can continue running after the component disappears.

#### Exercise 4. Fetch users from `https://jsonplaceholder.typicode.com/users` and display their names with loading and error states.

Hint: Use `async/await` inside `useEffect` and check `response.ok`.

Fetch API data using `useEffect`
```js
import { useState, useEffect } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h2>User List</h2>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```
Step-by-step execution:
1. Initially, `users` is an empty array.
2. loading is true, so the screen displays "Loading users...".
3. `useEffect()` starts the API request.
4. `fetch()` retrieves the response.
5. `response.json()` converts the response into JavaScript data.
6. `setUsers(data)` stores the users.
7. `finally` sets loading to false.
8. React renders the user list.

Expected output (successful request):

<img width="455" height="185" alt="image" src="https://github.com/user-attachments/assets/3c72d73a-d781-4b2a-8110-716ef6336d55" />

Imp Que: **Why do we use `finally`**? <br/>
Ans: Because it executes whether the API request succeeds or fails. It is useful for stopping loading indicators.

#### Exercise 5. Predict the output when count starts at 0 and the button increments it: `useEffect(() => console.log(count));`

Hint: The effect runs after every committed render, including the initial render.

```js
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log(count);
  });

  return (
    <button onClick={() => setCount(count + 1)}>
      Increase
    </button>
  );
}

export default Counter;
```
Correct output:

Initially:
```text
0
```
After clicking Increase once:
```text
1
```
After clicking Increase again:
```text
2
```
**Why?** <br/>
The dependency array is missing.
```js
useEffect(() => {
  console.log(count);
});
```
Therefore, the effect executes after every committed render.
| Event	         | Count | Console |
|----------------|-------|---------|
| Initial render | 0	   | 0       |
| First click	   | 1	   | 1       |
| Second click	 | 2	   | 2       |
| Third click	   | 3	   | 3       |




---

</details>
<!----------------------------->

<details>
  <summary> 10. <b> Quiz: <code>useEffect</code> </b> </summary>

<br/>

Q1. **When does `useEffect(() => {}, [])` run**?
- [ ] A. After every render
- [x] B. **After initial mount**
- [ ] C. Only when state changes
- [ ] D. Before rendering

> ***An empty dependency array means the effect runs after the initial mount** (with an extra development check possible in StrictMode).

Q2. **What happens if we omit the dependency array**?
- [ ] A. Effect never runs
- [ ] B. Effect runs once
- [x] C. **Effect runs after every committed render**
- [ ] D. React throws an error

> ***Without a dependency array, React runs the effect after every committed render***.

Q3. **Why do we return a cleanup function?**
- [ ] A. To update state
- [x] B. **To release resources**
- [ ] C. To create components
- [ ] D. To fetch API data

> ***Cleanup removes listeners, clears timers and unsubscribes from external services.***

Q4. **Can the `useEffect` callback itself be `async`**?
- [ ] A. Yes, always
- [x] B. **No, it should not return a Promise**
- [ ] C. Only with useState
- [ ] D. Only in Node.js

> ***An async function returns a Promise, but an effect callback may only return nothing or a cleanup function.***

Q5. ***Which dependency array reruns the effect when count changes?**
- [ ] A. `[]`
- [x] B. **`[count]`**
- [ ] C. No array
- [ ] D. `[useEffect]`

> ***The count dependency tells React to rerun the effect when count changes.***


#### Quick Revision - `useEffect`

| Concept	                 | Description                             |
|--------------------------|-----------------------------------------|
| `useEffect(fn)`	         | Runs after every committed render       |
| `useEffect(fn, [])`	     | Runs after initial mount                |
| `useEffect(fn, [count])` | Runs after mount and when count changes |
| `return () => {}`	       | Cleanup function                        |
| `setInterval()`	         | Repeated execution                      |
| `clearInterval()`	       | Stops interval                          |
| `fetch()`	               | Makes an HTTP request                   |
| `finally`	               | Executes after success or failure       |


Three key points:
1. `useEffect` handles side effects.
2. Dependency arrays control when effects rerun.
3. Cleanup functions prevent unwanted background work.

</details>
<!----------------------------->

---

### 9. `useRef` Hook, DOM Access, and Mutable Values.

<details>
  <summary> Contents </summary>

`useRef` is an important React Hook used to access DOM elements directly and store values that persist between renders without triggering a re-render.

It is commonly asked in React, especially when comparing `useRef` with `useState`.

</details>

<details>
  <summary> 1. <b> What is <code>useRef</code>? </b> </summary>

<br/>

> **`useRef` is a React Hook that creates a mutable reference object.**

Syntax:
```js
import { useRef } from "react";

const myRef = useRef(initialValue);
```

It returns an object with a property called `current`.
```js
const myRef = useRef(0);

console.log(myRef.current); // 0
```

We can update it:
```js
myRef.current = 10;

console.log(myRef.current); // 10
```

Important characteristics:
- The value persists between renders.
- Changing `.current` does not trigger a re-render.
- The same ref object is retained across renders.
- It can reference DOM elements.


---
</details>
<!-------------------------------->


<details>
  <summary> 2. <b> <code>useState</code> vs <code>useRef</code> </b> </summary>

<br/>

Consider two examples.

**Using `useState`**:
```js
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```
Every time you click the button, React updates the state and renders the component again.


**Using `useRef`**:
```js
import { useRef } from "react";

function Counter() {
  const countRef = useRef(0);

  function increase() {
    countRef.current++;
    console.log(countRef.current);
  }

  return (
    <div>
      <button onClick={increase}>
        Increase
      </button>
    </div>
  );
}
```
Here, clicking the button changes `countRef.current`, but React does not re-render the component.


**Comparison `useState` and `useRef`**
| Feature	                    | `useState`   | `useRef`                          |
|-----------------------------|--------------|-----------------------------------|
| Stores values 	            | Yes	         | Yes                               |
| Persists between renders	  | Yes	         | Yes                               |
| Updating triggers re-render | Yes	         | No                                |
| Access DOM elements	        | Not directly | Yes                               |
| Main use	                  | UI state	   | DOM references and mutable values |

If a value needs to appear or change in the UI, usually use `useState`.

If a value needs to persist but does not need to trigger rendering, consider `useRef`.

---
</details>
<!-------------------------------->


<details>
  <summary> 3. <b> Accessing DOM elements using <code>useRef</code> </b> </summary>

<br/>

One of the most common uses of `useRef` is accessing an HTML element directly.

**Example: Focus an input field**
```js
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  return (
    <div>
      <input
        ref={inputRef}
        type="text"
        placeholder="Enter your name"
      />

      <button onClick={handleFocus}>
        Focus Input
      </button>
    </div>
  );
}

export default App;
```
How it works:
1. `useRef(null)` creates a reference.
2. `ref={inputRef}` connects the reference to the input element.
3. React assigns the actual DOM element to `inputRef.current` after the element is mounted.
4. Clicking the button calls `handleFocus()`.
5. `inputRef.current.focus()` places the cursor inside the input.

<img width="952" height="572" alt="image" src="https://github.com/user-attachments/assets/ec6dead1-57f5-4630-9e85-75b3c2db03a6" />


Other useful DOM methods:
```js
inputRef.current.focus();
inputRef.current.blur();
inputRef.current.value;
inputRef.current.scrollIntoView();
```

---
</details>
<!-------------------------------->


<details>
  <summary> 4. <b> <code>useRef</code> to store previous values </b> </summary>

<br/>

Sometimes we want to remember the previous value of a state variable.

Example:
```js
import { useState, useEffect, useRef } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const previousCount = useRef(null);

  useEffect(() => {
    previousCount.current = count;
  }, [count]);

  return (
    <div>
      <h2>Current Count: {count}</h2>

      <h2>Previous Count: {previousCount.current}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```
Execution:
- Initial render: current count is 0; previous count is null.
- After first click: current count is 1; previous count is 0.
- After second click: current count is 2; previous count is 1.

Why? <br/>
The effect stores the current count in the ref after each committed render. Updating the ref itself does not cause another render.


---
</details>
<!-------------------------------->


<details>
  <summary> 5. <b> <code>useRef</code> to store timer IDs </b> </summary>

<br/>

Another practical use is storing timer IDs.

```js
import { useRef, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  const timerRef = useRef(null);

  function startTimer() {
    if (timerRef.current !== null) return;

    timerRef.current = setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);
  }

  function stopTimer() {
    clearInterval(timerRef.current);
    timerRef.current = null;
  }

  return (
    <div>
      <h2>Seconds: {seconds}</h2>

      <button onClick={startTimer}>Start</button>
      <button onClick={stopTimer}>Stop</button>
    </div>
  );
}

export default Timer;
```
**Why useRef here?** <br/>
We need to remember the interval ID between renders so that we can stop the correct timer. <br/>
The ID does not need to be displayed in the UI.


---
</details>
<!-------------------------------->


<details>
  <summary> 6. <b> <code>useRef</code> vs <code>document.getElementById()</code> </b> </summary>

<br/>

We might wonder why we need `useRef` when JavaScript already provides `document.getElementById()`.

| `useRef`	                                 | `document.getElementById()`                     |
|--------------------------------------------|-------------------------------------------------|
| React-friendly way to reference            | DOM elements	Direct DOM query                   |
| Connects to elements using ref	           | Finds elements using an ID                      |
| Works naturally with component lifecycle   | Can be awkward with dynamic components          |
| Commonly preferred for DOM access in React | Useful in ordinary JavaScript and special cases |

In React, prefer useRef for direct DOM access when necessary.

---
</details>
<!-------------------------------->


<details>
  <summary> 7. <b> Common mistakes </b> </summary>

<br/>

**Mistake 1: Trying to use a ref before the element mounts**
```js
const inputRef = useRef(null);

inputRef.current.focus(); // Unsafe during initial render
```
Initially, `current` is null. Access it in an event handler or an appropriate effect.


**Mistake 2: Expecting a re-render**
```js
const countRef = useRef(0);

function increase() {
  countRef.current++;
}
```
The ref changes, but React does not update the displayed UI automatically.

**Mistake 3: Mutating refs during rendering unnecessarily**

Avoid changing `ref.current` during rendering to coordinate visible UI updates. Use state for values that determine what the UI displays.


---
</details>
<!-------------------------------->


<details>
  <summary> 8. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is `useRef` in React**?   <br/>
Ans: `useRef` is a React Hook used to create a mutable reference object whose `.current` property persists across renders without triggering a re-render when changed.

Q2. What is **the difference between `useRef` and `useState`**?   <br/>
Ans: Both preserve values between renders, but updating state triggers a re-render, while updating a ref does not.

Q3. **Can we access DOM elements using `useRef`**?   <br/>
Ans: Yes. We attach a ref to a JSX element using the ref attribute and access the DOM element through `.current`.

Q4. **Does `useRef` preserve its value after re-rendering?**   <br/>
Ans: Yes. React keeps the same ref object between renders.

Q5. **What is `ref.current`?**  <br/>
Ans: It is the mutable property that holds the current referenced value, such as a DOM element, timer ID, or other persistent value.

---
</details>
<!-------------------------------->


<details>
  <summary> 9. <b> Coding practice </b> </summary>

<br/>

#### Exercise 1. Create an input field and a button. 

When the button is clicked, automatically focus the input using `useRef`.

Hint: Create `inputRef` with `useRef(null)`, attach `ref={inputRef}`, and call `focus()`.

Solution:
```js
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  return (
    <div>
      <h2>Focus Input Example</h2>

      <input
        ref={inputRef}
        type="text"
        placeholder="Enter your name"
      />

      <button onClick={handleFocus}>
        Focus Input
      </button>
    </div>
  );
}

export default App;
```
Here:
1. `useRef(null)` creates a reference object.
2. `ref={inputRef}` connects the reference to the input element.
3. React assigns the actual input DOM element to `inputRef.current` after mounting.
4. Clicking the button calls `handleFocus()`.
5. `.focus()` places the cursor inside the input.


**Expected behavior**
- Initially, the input is not focused.
- Click Focus Input.
- The cursor automatically appears inside the input.


---

#### Exercise 2. Create a component with a `useRef` counter. 

Every button click should increment the ref value and print it in the console. Explain why the UI does not automatically update.

Hint: Use `countRef.current++`.

Solution:
```js
import { useRef } from "react";

function Counter() {
  const countRef = useRef(0);

  function increaseCount() {
    countRef.current++;

    console.log("Count:", countRef.current);
  }

  return (
    <div>
      <h2>Counter using useRef</h2>

      <button onClick={increaseCount}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```
Expected console output after three clicks:
```text
Count: 1
Count: 2
Count: 3
```

**Why doesn't the UI update?** <br/>
Because changing `countRef.current` does not trigger a React re-render.

Compare:
```js
// useState
setCount(count + 1); // Triggers re-render

// useRef
countRef.current++;  // Does not trigger re-render
```

> Remember: Use `useState` for values that should update the UI. <br/>
Use `useRef` for values that need to persist without causing a render.


---

#### Exercise 3. Create a component that displays the current count and previous count. 

Use `useState` for the current count and `useRef` for the previous count.

Hint: Update previousCount.current inside useEffect after each count change.


Solution:
```js
import { useState, useRef, useEffect } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const previousCount = useRef(null);

  useEffect(() => {
    previousCount.current = count;
  }, [count]);

  return (
    <div>
      <h2>Current Count: {count}</h2>

      <h2>
        Previous Count: {previousCount.current}
      </h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```
Step-by-step execution:
| Action	       | Current count | Previous count |
|----------------|---------------|----------------|
| Initial render | 0	           | null           |
| First click	   | 1	           | 0              |
| Second click	 | 2	           | 1              |
| Third click	   | 3	           | 2              |

**How does it work?** <br/>
The `useEffect` runs after React commits the render and updates `previousCount.current` with the current count.

On the next render, the previous value is available.

> Imp: Updating the ref inside `useEffect` does not trigger another render.

---

#### Exercise 4. Create a Start/Stop timer using `useRef` to store the interval ID and `useState` to display elapsed seconds. Prevent multiple intervals from starting.

Hint: Store the ID in timerRef.current; clear it when stopping.

Question: Create a timer that increases seconds every second. Use `useRef` to store the interval ID and prevent multiple intervals from starting. <br/>
Solution:
```js
import { useState, useRef, useEffect } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  const timerRef = useRef(null);

  function startTimer() {
    // Prevent multiple intervals
    if (timerRef.current !== null) {
      return;
    }

    timerRef.current = setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);
  }

  function stopTimer() {
    clearInterval(timerRef.current);
    timerRef.current = null;
  }

  function resetTimer() {
    stopTimer();
    setSeconds(0);
  }

  useEffect(() => {
    return () => {
      clearInterval(timerRef.current);
    };
  }, []);

  return (
    <div>
      <h2>Timer: {seconds} seconds</h2>

      <button onClick={startTimer}>Start</button>

      <button onClick={stopTimer}>Stop</button>

      <button onClick={resetTimer}>Reset</button>
    </div>
  );
}

export default Timer;
```
Here:
- `timerRef` stores the interval ID.
- `setInterval()` increases seconds every 1000 milliseconds.
- The `if` condition prevents multiple timers from starting.
- `clearInterval()` stops the timer.
- Setting `timerRef.current = null` allows the timer to start again.
- The cleanup function stops any remaining timer when the component unmounts.

<img width="567" height="120" alt="image" src="https://github.com/user-attachments/assets/46b0a38a-7483-4b8d-abbe-18c8fb6d6ec8" />

Que: **Why do we use useRef for the timer ID?** <br/>
Ans: Because the timer ID must persist between renders, but changing it should not trigger a re-render.

---


#### Exercise 5. Create a form with a name input. 

Use `useRef` to read its value when the form is submitted, without using controlled input state.

Hint: Attach the `ref` to the input and read `nameRef.current.value` in `onSubmit`.

Solution:
```js
import { useRef, useState } from "react";

function NameForm() {
  const nameRef = useRef(null);

  const [submittedName, setSubmittedName] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    const name = nameRef.current.value;

    setSubmittedName(name);
  }

  return (
    <div>
      <h2>Uncontrolled Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          ref={nameRef}
          placeholder="Enter your name"
          required
        />

        <button type="submit">
          Submit
        </button>
      </form>

      {submittedName && (
        <h3>Hello, {submittedName}!</h3>
      )}
    </div>
  );
}

export default NameForm;
```
Here:
1. `useRef(null)` creates a reference.
2. `ref={nameRef}` connects it to the input.
3. The user enters a `name`.
4. On submission, `event.preventDefault()` prevents the browser from reloading the page.
5. `nameRef.current.value` reads the input value.
6. `setSubmittedName(name)` updates the displayed result.

Expected output:

<img width="742" height="226" alt="image" src="https://github.com/user-attachments/assets/f8b1aee1-288f-4354-b502-821b67417db1" />

| Exercise | Main concept                                  |
|----------|-----------------------------------------------|
| 1	       | DOM access and `.focus()`                     |
| 2	       | Mutable values using `useRef`                 |
| 3	       | Previous state using `useRef` and `useEffect` |
| 4	       | Timer ID and cleanup                          |
| 5	       | Uncontrolled forms                            |

---
</details>
<!-------------------------------->


<details>
  <summary> 10. <b> Quiz: useRef Hook, DOM Access, and Mutable Values </b> </summary>

<br/>

Q1. **Which Hook can store a value without triggering a re-render when it changes?**
- [ ] A. `useState`
- [ ] B. `useEffect`
- [x] C. **`useRef`**
- [ ] D. `useMemo`

> ***Changing `ref.current` does not trigger a React re-render.***

Q2. **Where is the value stored in a `useRef` object?**
- [ ] A. value
- [x] B. **current**
- [ ] C. state
- [ ] D. data

> ***The mutable value is stored in the `.current` property.***

Q3. **How do you focus an input using `useRef`?**
- [ ] A. `inputRef.focus()`
- [x] B. **`inputRef.current.focus()`**
- [ ] C. `useRef.focus()`
- [ ] D. `document.focus()`

> ***The actual DOM element is accessible through `inputRef.current`.***

Q4. **Does updating `ref.current` trigger a component re-render?**
- [ ] A. Yes, always
- [x] B. **No**
- [ ] C. Only in StrictMode
- [ ] D. Only with useEffect

> ***Ref mutations are not reactive and do not trigger rendering.***

Q5. **Which is generally appropriate for displaying a changing counter in the UI?**
- [ ] A. `useRef`
- [x] B. **`useState`**
- [ ] C. `document.getElementById`
- [ ] D. `setInterval`

> ***`useState` causes a re-render so React can display the updated counter.***

</details>
<!-------------------------------->

---

### 10. `useMemo` and `useCallback` Hooks

<details>
  <summary> Contents </summary>

**Performance Optimization, Memoization, and Preventing Unnecessary Re-renders**

In React, when a component renders, its child components may also render again. Sometimes this creates unnecessary calculations and rendering work.

React provides two important Hooks to help optimize performance:
1. `useMemo` - Memorizes the result of a calculation.
2. `useCallback` - Memorizes a function definition.


</details>

<details>
  <summary> 1. <b> What is memoization? </b> </summary>

<br/>

> Memoization is **an optimization technique in which we store the result of a calculation and reuse it when the inputs have not changed**.

Consider this example:
```js
function calculateSquare(number) {
  console.log("Calculating...");
  return number * number;
}

console.log(calculateSquare(5));
console.log(calculateSquare(5));
```

Output:
```text
Calculating...
25
Calculating...
25
```
The same calculation is performed twice.

Memoization allows us to reuse the previous result when the inputs are unchanged.

Think of it like a calculator remembering the answer to a calculation instead of repeating the same work.

---
</details>
<!-------------------------------->


<details>
  <summary> 2. <b> What is <code>useMemo</code>code>? </b> </summary>

<br/>

> `useMemo` is a React Hook that caches the result of a calculation between renders.

Syntax:
```js
const memoizedValue = useMemo(() => {
  return expensiveCalculation();
}, [dependencies]);
```
The calculation runs:
- During the initial render.
- Again when one of its dependencies changes.
- Otherwise, React can reuse the cached result.

Example: Without `useMemo`
```js
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [number, setNumber] = useState(5);

  function calculateSquare(num) {
    console.log("Calculating square...");
    return num * num;
  }

  const result = calculateSquare(number);

  return (
    <div>
      <h2>Count: {count}</h2>
      <h2>Square: {result}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <button onClick={() => setNumber(number + 1)}>
        Increase Number
      </button>
    </div>
  );
}

export default App;
```

**Problem**: <br/>
Even when you only increase `count`, React renders the component again and `calculateSquare()` executes again.

This is unnecessary because `number` has not changed.

Example: With `useMemo`
```js
import { useState, useMemo } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [number, setNumber] = useState(5);

  const result = useMemo(() => {
    console.log("Calculating square...");

    return number * number;
  }, [number]);

  return (
    <div>
      <h2>Count: {count}</h2>
      <h2>Square: {result}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <button onClick={() => setNumber(number + 1)}>
        Increase Number
      </button>
    </div>
  );
}

export default App;
```

**What happens now?**
| Action	        | Count	| Number | Square calculation   |
|-----------------|-------|--------|----------------------|
| Initial render  | 0	    | 5  	   | Executes             |
| Increase Count  | 1	    | 5 	   | Reuses cached result |
| Increase Count  | 2	    | 5	     | Reuses cached result |
| Increase Number	| 2	    | 6	     | Executes again       |

> Key point: **`useMemo` is useful when a calculation is expensive and its inputs have not changed**.

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> What is <code>useCallback</code>? </b> </summary>

<br/>

> **`useCallback` is a React Hook that caches a function definition between renders.**

Syntax:
```js
const memoizedFunction = useCallback(() => {
  // Function logic
}, [dependencies]);
```

**Why do we need it?** <br/>
In JavaScript, functions are objects. When a component renders again, a function declared inside it is normally created again.

This can matter when passing functions to optimized child components.

Example: Without `useCallback`
```js
import { useState } from "react";

function Child({ handleClick }) {
  console.log("Child rendered");

  return (
    <button onClick={handleClick}>
      Click Child
    </button>
  );
}

function App() {
  const [count, setCount] = useState(0);

  function handleClick() {
    console.log("Child button clicked");
  }

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <Child handleClick={handleClick} />
    </div>
  );
}

export default App;
```

**Problem**: <br/>
Every time the parent renders, a new `handleClick` function is created.

The child receives a new function reference, so it renders again.

Example: With `useCallback` and `React.memo`
```js
import { useState, useCallback, memo } from "react";

const Child = memo(function Child({ handleClick }) {
  console.log("Child rendered");

  return (
    <button onClick={handleClick}>
      Click Child
    </button>
  );
});

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child button clicked");
  }, []);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <Child handleClick={handleClick} />
    </div>
  );
}

export default App;
```
Here:
- `useCallback()` preserves the function reference while its dependencies remain unchanged.
- `React.memo()` can skip rendering a child when its props have not changed.
- Since the function reference stays the same, the child can skip unnecessary renders when its other props are also unchanged.


> Imp: `useCallback` alone does not prevent a child from rendering. It is particularly useful when combined with `React.memo` or other reference-sensitive logic.


---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Difference between <code> useMemo </code> and <code> useCallback </code> </b> </summary>

<br/>

| Feature	     | `useMemo`	                 | `useCallback`                |
|--------------|-----------------------------|------------------------------|
| Purpose	     | Caches a calculation result | Caches a function definition |
| Returns	     | Memoized value	             | Memoized function            |
| Used for	   | Expensive calculations	     | Stable function references   |
| Dependencies | Yes	                       | Yes                          |


Easy way to remember:
```js
// useMemo: remembers a VALUE
const result = useMemo(() => {
  return 10 * 10;
}, []);

// useCallback: remembers a FUNCTION
const greet = useCallback(() => {
  console.log("Hello");
}, []);
```
Also, conceptually:
```js
useCallback(fn, dependencies);
```
is equivalent to
```js
useMemo(() => fn, dependencies);
```



---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> Understanding <code>React.memo()</code> </b> </summary>

<br/>

> `React.memo()` is a higher-order component that can prevent a component from re-rendering when its props have not changed.

Example:
```js
import { memo, useState } from "react";

const Student = memo(function Student({ name }) {
  console.log("Student component rendered");

  return <h2>Student: {name}</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <Student name="Rahul" />

      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default App;
```
When `count` changes, the parent renders again. <br/>
However, the `Student` component receives the same name prop, so React can skip its re-render.

Remember:
- `React.memo()` optimizes component rendering based on props.
- `useMemo()` caches calculated values.
- `useCallback()` caches function references.


---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b> Practical example - Searching and filtering products </b> </summary>

<br/>

Suppose an application has thousands of products. <br/>
We want to filter products based on a search term.

```js
import { useState, useMemo } from "react";

function Products() {
  const [search, setSearch] = useState("");

  const products = [
    "Laptop",
    "Mobile",
    "Keyboard",
    "Mouse",
    "Monitor"
  ];

  const filteredProducts = useMemo(() => {
    console.log("Filtering products...");

    return products.filter((product) =>
      product.toLowerCase().includes(search.toLowerCase())
    );
  }, [search]);

  return (
    <div>
      <h2>Product Search</h2>

      <input
        type="text"
        placeholder="Search products"
        value={search}
        onChange={(e) => setSearch(e.target.value)}
      />

      {filteredProducts.map((product) => (
        <p key={product}>{product}</p>
      ))}
    </div>
  );
}

export default Products;
```
output:

<img width="885" height="285" alt="image" src="https://github.com/user-attachments/assets/3bb14e53-08d0-41fb-adcf-030713e7032c" />

In this example, the filtering calculation runs when `search` changes, rather than every time an unrelated state variable changes.

One imp detail: because products is a `local` constant here, it is recreated on each render. 

In this small example that is fine, but in a real application you may define static data outside the component or memoize data that is genuinely expensive to create.

---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> Common mistakes and best practices </b> </summary>

<br/>

**Mistake 1 - Using `useMemo` for every calculation**
```js
const total = useMemo(() => 10 + 20, []);
```
This calculation is so simple that memoization is unnecessary.


**Mistake 2 - Missing dependencies**
```js
const result = useMemo(() => {
  return number * 2;
}, []);
```
If `number` changes, the cached result can become outdated. Use `[number]`.

**Mistake 3 - Missing dependencies in `useCallback`**
```js
const greet = useCallback(() => {
  console.log(name);
}, []);
```
If `name` changes, this function may continue to use the old value. <br/>
Use `[name]` if the callback needs the latest name.


**Best practices**:
- Use `useMemo for` genuinely expensive calculations.
- Use `useCallback` when stable function identity matters.
- Use `React.memo` when skipping child renders is beneficial.
- Include all reactive dependencies.
- Avoid premature optimization. Measure performance before adding memoization.

---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is memoization**?  <br/>
Ans: Memoization is an optimization technique that caches the result of a function or calculation so it can be reused when its inputs remain unchanged.

Q2. **What is `useMemo`**?  <br/>
Ans: `useMemo` is a React Hook that caches the result of a calculation between renders and recomputes it when its dependencies change.

Q3. **What is `useCallback`**?  <br/>
Ans: `useCallback` is a React Hook that caches a function definition between renders while its dependencies remain unchanged.

Q4. **What is `React.memo()`**?  <br/>
Ans: `React.memo()` is a higher-order component that can skip rendering a component when its props have not changed.

Q5. **Does `useCallback` prevent re-rendering**?  <br/>
Ans: No. It preserves function identity. When combined with `React.memo`, it can help prevent unnecessary 
child re-renders caused by changing function references.

Q6. What is the **difference between `useMemo` and `useEffect`**?
| `useMemo`	                | `useEffect`                   |
|---------------------------|-------------------------------|
| Caches a calculated value	| Performs side effects         |
| Runs during rendering	    | Runs after a committed render |
| Returns a memoized value	| May return a cleanup function |

---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> Coding practice </b> </summary>

<br/>

#### Exercise 1. Calculate square using `useMemo`

Create a component with two state variables: `count` and `number`.  <br/>
Use `useMemo` to calculate the square of number.  <br/>
Increasing `count` should not recalculate the square.

> Hint: Use `useMemo(() => number * number, [number])`.

Solution:
```js
import { useState, useMemo } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [number, setNumber] = useState(5);

  const square = useMemo(() => {
    console.log("Calculating square...");

    return number * number;
  }, [number]);

  return (
    <div>
      <h2>Count: {count}</h2>
      <h2>Number: {number}</h2>
      <h2>Square: {square}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <button onClick={() => setNumber(number + 1)}>
        Increase Number
      </button>
    </div>
  );
}

export default App;
```
Here:
- `count` and `number` are separate state variables.
- `useMemo()` calculates `number * number`.
- `[number]` tells React when to recalculate.
- Increasing `count` does not change `number`, so React can reuse the cached square.
- Increasing `number` causes the calculation to run again.

Expected behavior:
| Action	        | Count	| Number | Square |
|-----------------|-------|--------|--------|
| Initial render  | 0	    | 5	     | 25     |
| Increase Count  | 1	    | 5	     | 25     |
| Increase Count  | 2	    | 5	     | 25     |
| Increase Number	| 2	    | 6	     | 36     |

Console:
```js
Calculating square...
Calculating square...
```
The first message is from the initial render, and the second is from changing `number`. In React StrictMode, development may perform additional calculations as part of its checks.

---

#### Exercise 2. Optimize a Child component using `React.memo`

Create a component that accepts a name prop and displays `Hello, name`. <br/>
Use `React.memo` to optimize it so it does not re-render when unrelated parent state changes.

> Hint: Wrap the child component with `React.memo`.

Solution:
```js
import { useState, memo } from "react";

const Greeting = memo(function Greeting({ name }) {
  console.log("Greeting component rendered");

  return <h2>Hello, {name}!</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <Greeting name="Rahul" />

      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>
    </div>
  );
}

export default App;
```
Here:
1. `Greeting` receives the name prop.
2. `memo()` wraps the component.
3. Initially, Greeting renders.
4. Clicking Increase Count changes the parent's state.
5. The parent renders again.
6. Since the name prop is still `"Rahul"`, React can skip rendering Greeting.

Expected console output:
```text
Greeting component rendered
```
The message normally appears once on initial mount, not on each count update. StrictMode may cause extra development renders.

>  `React.memo()` performs a shallow comparison of props. It does not prevent rendering when the component's own state or consumed context changes.

---

#### Exercise 3. Use `useCallback` with `React.memo`

Create a Parent and Child component. Pass a `handleClick` function from Parent to Child using `useCallback`. 
Use `React.memo` on Child.

> Hint: Use `useCallback` for the parent function and memo for the child.

Solution:
```js
import { useState, useCallback, memo } from "react";

const Child = memo(function Child({ handleClick }) {
  console.log("Child rendered");

  return (
    <button onClick={handleClick}>
      Click Child
    </button>
  );
});

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child button clicked");
  }, []);

  return (
    <div>
      <h2>Parent Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <Child handleClick={handleClick} />
    </div>
  );
}

export default App;
```
Here, Without `useCallback`:
```js
function handleClick() {
  console.log("Child button clicked");
}
```
React can reuse the same function reference while its dependencies remain unchanged.

Expected behavior:
- Initial render: Child renders.
- Increase Parent Count: Child can skip rendering.
- Click Child: Console displays `Child button clicked`.

Important difference:
- `useCallback` memorizes the function reference.
- `React.memo` can skip rendering when props remain unchanged.

---

#### Exercise 4. Filter employees using `useMemo`

Create an array of employee objects with name and salary. <br/>
Use `useMemo` to filter employees whose salary is greater than ₹40,000.

> Hint: Use `filter()` inside `useMemo` and depend on the relevant salary threshold.

Solution:
```js
import { useState, useMemo } from "react";

function Employees() {
  const [minSalary, setMinSalary] = useState(40000);
  const [count, setCount] = useState(0);

  const employees = [
    { id: 1, name: "Rahul", salary: 30000 },
    { id: 2, name: "Amit", salary: 50000 },
    { id: 3, name: "Priya", salary: 45000 },
    { id: 4, name: "Neha", salary: 60000 },
    { id: 5, name: "Ravi", salary: 35000 }
  ];

  const filteredEmployees = useMemo(() => {
    console.log("Filtering employees...");

    return employees.filter(
      (employee) => employee.salary > minSalary
    );
  }, [minSalary]);

  return (
    <div>
      <h2>Employee List</h2>

      <p>Minimum Salary: ₹{minSalary}</p>

      <button onClick={() => setMinSalary(minSalary + 5000)}>
        Increase Salary Filter
      </button>

      <button onClick={() => setCount(count + 1)}>
        Increase Count: {count}
      </button>

      <h3>Filtered Employees</h3>

      {filteredEmployees.map((employee) => (
        <p key={employee.id}>
          {employee.name} - ₹{employee.salary}
        </p>
      ))}
    </div>
  );
}

export default Employees;
```
Here:
- `employees` contains employee objects.
- `filter()` selects employees whose salaries exceed the threshold.
- `useMemo()` caches the filtered result.
- `[minSalary]` ensures filtering runs again when the threshold changes.
- Changing `count` does not require recalculating the filtered list.

Expected output initially:

<img width="450" height="212" alt="image" src="https://github.com/user-attachments/assets/2c9a9b99-3173-4b5e-b5ba-01463baf6cbd" />

A small improvement for production code: if the employee array is static, define it outside the component instead of recreating it on every render.

---

#### Exercise 5. Predict the output of `useMemo`

Predict the output:
```js
const result = useMemo(() => {
  console.log("Calculating");

  return number * 2;
}, [number]);
```

The component renders initially with `number = 5`, then count changes twice, then number changes to 6.

> Hint: Count is not a dependency. Consider when the calculation needs to run.

```text
Calculating
Calculating
```
Step-by-step explanation:
| Event	              | Number | Count | Calculation |
|---------------------|--------|-------|-------------|
| Initial render      | 5	     | 0	   | Executes    |
| First count update  | 5	     | 1	   | Skipped     |
| Second count update | 5	     | 2	   | Skipped     |
| Number changes	    | 6	     | 2	   | Executes    |

Why? <br/>
The dependency array contains only:
```js
[number]
```

React checks this dependency to decide whether to recalculate. <br/>
Changing `count` does not affect the calculation. <br/>
When `number` changes from 5 to 6, React calculates again. <br/>
The returned values are:
- Initially: `5 × 2 = 10`
- After number changes: `6 × 2 = 12`


---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> Quiz: useMemo and useCallback Hooks </b> </summary>

<br/>

Q1. **Which Hook caches the result of a calculation?**
- [ ] A. `useEffect`
- [x] B. **`useMemo`**
- [ ] C. `useRef`
- [ ] D. `useState`

> ***`useMemo` caches a calculated value between renders.***

Q2. **Which Hook caches a function definition**?
- [ ] A. `useMemo`
- [ ] B. `useState`
- [x] C. **`useCallback`**
- [ ] D. `useEffect`

> ***`useCallback` preserves a function reference while its dependencies are unchanged***.

Q3. **What does `React.memo()` do**?
- [ ] A. Caches API responses
- [x] B. **Can skip a component render when props are unchanged**
- [ ] C. Updates state
- [ ] D. Runs side effects

> ***`React.memo` performs a props comparison and can skip unnecessary child renders.***

Q4. **When does a `useMemo` calculation recompute**?
- [ ] A. After every render
- [x] B. ***When a dependency changes**
- [ ] C. Only when the component unmounts
- [ ] D. Never

> React recomputes the value when one of its dependencies changes.

Q5. **Does `useCallback` alone guarantee that a child won't render again**?
- [ ] A. Yes
- [x] B. **No**
- [ ] C. Only in production
- [ ] D. Only with useEffect

> ***`useCallback` stabilizes a function reference. A child may still render for other reasons.***

**Quick Revision**

| Concept	           | Purpose                                               |
| `useMemo`	         | Caches calculation results                            |
| `useCallback`	     | Caches function definitions                           |
| `React.memo`	     | Can skip re-rendering when props are unchanged        |
| Dependency array	 | Determines when cached values/functions are refreshed |
| Shallow comparison | Compares props at the top level                       |


Que1. Should we use useMemo for every calculation?  <br/>
Ans: No. Use it when memoization provides a meaningful performance benefit.

Que2. Does `useCallback` prevent all child re-renders?   <br/>
Ans: No. It preserves function identity; combine it with `React.memo` where appropriate.

Que3. What is the main difference between useMemo and useCallback?   <br/>
Ans: `useMemo` caches a value; `useCallback` caches a function.


</details>
<!-------------------------------->

---

### 11. `useContext` Hook and Context API: Global State Management and Avoiding Prop Drilling.


<details>
  <summary> Contents </summary>

Goal: Learn how to share data between multiple React components without passing props through every intermediate component.

</details>

<details>
  <summary> 1. <b> What is Prop Drilling? </b> </summary>

<br/>

Imagine we have a React application with this component structure:
```text
App
 └── Dashboard
      └── Profile
           └── User
```
Suppose `App` contains the user's name, and the `User` component needs it.


Without Context API, we must pass the name through every intermediate component.
```js
function App() {
  const username = "Rahul";

  return <Dashboard username={username} />;
}

function Dashboard({ username }) {
  return <Profile username={username} />;
}

function Profile({ username }) {
  return <User username={username} />;
}

function User({ username }) {
  return <h2>Hello, {username}!</h2>;
}
```

**`Problem: Prop Drilling`**
`Dashboard` and `Profile` don't need the username themselves. They only pass it to another component. </br>
This is called **Prop Drilling**.

---
</details>
<!-------------------------------->


<details>
  <summary> 2. <b> What is Context API? </b> </summary>

<br/>

React Context API allows us to share data between components without manually passing props through every level.

Common examples:
- Logged-in user information
- Light and dark themes
- Language preferences
- Shopping cart data
- Application settings

Think of Context as a shared information source that multiple components can access.


---
</details>
<!-------------------------------->


<details>
  <summary> 3. <b> Three important Context API functions </b> </summary>

<br/>

| Function	         | Purpose                                       |
|--------------------|-----------------------------------------------|
|  `createContext()` | Creates a Context                             |
|  `Provider`	       | Makes the value available to child components | 
|  `useContext()`	   | Reads the Context value                       |

---
</details>
<!-------------------------------->


<details>
  <summary> 4. <b> Step-by-step implementation: <code>useContext</code> Hook and Context API</b> </summary>

<br/>

Let's create a simple application that shares a username.

#### Step 1: Create a Context

Create a file named `UserContext.jsx`.

```js
import { createContext } from "react";

export const UserContext = createContext();
```
Here, `createContext()` creates a Context object.

#### Step 2: Provide the Context value

In `App.jsx`:
```js
import { UserContext } from "./UserContext";
import Profile from "./Profile";

function App() {
  const username = "Rahul";

  return (
    <UserContext.Provider value={username}>
      <Profile />
    </UserContext.Provider>
  );
}

export default App;
```

Notice that we provide the username using:
```js
<UserContext.Provider value={username}>
```
Any descendant component inside this Provider can access the username.

#### Step 3: Consume Context using `useContext()`

Create `Profile.jsx`:

```js
import { useContext } from "react";
import { UserContext } from "./UserContext";

function Profile() {
  const username = useContext(UserContext);

  return <h2>Hello, {username}!</h2>;
}

export default Profile;
```

**Output**

<img width="780" height="82" alt="image" src="https://github.com/user-attachments/assets/1ca177d3-be49-4537-a847-8e04235c6174" />

> Imp: `Profile` doesn't receive `username` through props. It reads the value directly from Context.

---
</details>
<!-------------------------------->


<details>
  <summary> 5. <b> Practical example: Light and Dark Theme </b> </summary>

<br/>

Let's build a simple theme-sharing example.

```js
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext();

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Dashboard />
    </ThemeContext.Provider>
  );
}

function Dashboard() {
  return <Profile />;
}

function Profile() {
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <div
      style={{
        background: theme === "light" ? "white" : "#222",
        color: theme === "light" ? "black" : "white",
        padding: "20px"
      }}
    >
      <h2>Current Theme: {theme}</h2>

      <button
        onClick={() =>
          setTheme(theme === "light" ? "dark" : "light")
        }
      >
        Change Theme
      </button>
    </div>
  );
}

export default App;
```
How does it work?
1. `useState` stores the current theme.
2. `ThemeContext.Provider` shares the theme and its setter.
3. `Dashboard` passes no theme props.
4. `Profile` accesses the shared values using `useContext`.
5. Clicking the button updates the theme and React re-renders the affected components.


---
</details>
<!-------------------------------->


<details>
  <summary> 6. <b> Context vs Props vs State </b> </summary>

<br/>

| Feature	    | Props	                | State	                        | Context                          |
|-------------|-----------------------|-------------------------------|----------------------------------|
| Purpose	    | Pass data to children	| Store changing component data	| Share data across descendants    |
| Ownership	  | Parent	              | Component	                    | Context provider                 |
| Updates UI?	| Yes, when changed	    | Yes	                          | Yes, when provider value changes |
| Typical use	| Component inputs	    | Counter, form	                | Theme, user, language            |

Remember:
- **Props**: Parent-to-child communication.
- **State**: Data managed by a component.
- **Contex**t: Shared data across a component tree.

---
</details>
<!-------------------------------->


<details>
  <summary> 7. <b> Important concepts: Que-Ans </b> </summary>

<br/>

Q1. **What is the Context API in React?**  <br/>
Ans: Context API is a React feature that allows components to share data without passing props manually through intermediate components.

Q2. **What is prop drilling?**  <br/>
Ans: Prop drilling is the process of passing props through multiple intermediate components that do not directly need those props.

Q3. **What is `useContext()`?**  <br/>
Ans: `useContext()` is a React Hook that allows a component to consume a value from the nearest matching Context Provider.

Q4. **What happens if a component uses Context without a Provider?**  <br/>
Ans: It receives the default value supplied to `createContext(defaultValue)`. If no default value was supplied, the value is undefined.

Q5. **Is Context API a replacement for Redux?**  <br/>
Ans: Not necessarily. Context is useful for sharing values across components, while Redux provides a more structured state-management approach with additional tools for complex applications.

---
</details>
<!-------------------------------->


<details>
  <summary> 8. <b> Context performance: An important point </b> </summary>

<br/>

When a Context Provider's value changes, components consuming that Context are updated.

For example:
```js
<ThemeContext.Provider value={{ theme, setTheme }}>
```
This creates a new object whenever the provider renders.

For larger applications, consider:
- Splitting unrelated contexts.
- Memoizing provider values when appropriate.
- Keeping state close to where it is used.
- Avoiding unnecessary global state.

> **Context is useful, but it should not automatically be used for every piece of state.**

---
</details>
<!-------------------------------->


<details>
  <summary> 9. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - User Context

Create a `UserContext` and provide:
```js
{
  name: "Amit",
  age: 25,
  city: "Patna"
}
```
Display all three values inside a deeply nested `Profile` component without passing props.

**Solution**

1. Create `UserContext.jsx`
```js
import { createContext } from "react";

export const UserContext = createContext();
```

2. Create `App.jsx`
```js
import { UserContext } from "./UserContext";
import Dashboard from "./Dashboard";

function App() {
  const user = {
    name: "Amit",
    age: 25,
    city: "Patna"
  };

  return (
    <UserContext.Provider value={user}>
      <Dashboard />
    </UserContext.Provider>
  );
}

export default App;
```

3. Create `Dashboard.jsx`
```js
import Profile from "./Profile";

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Profile />
    </div>
  );
}

export default Dashboard;
```


4. Create `Profile.jsx`
```js
import { useContext } from "react";
import { UserContext } from "./UserContext";

function Profile() {
  const user = useContext(UserContext);

  return (
    <div>
      <h2>User Profile</h2>
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
      <p>City: {user.city}</p>
    </div>
  );
}

export default Profile;
```

**Expected Output**:

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/801ee528-62ac-4533-94d5-792c574a5979" />


Let's understand the flow:
1. `createContext()` creates the shared context.
2. `App` provides the user object.
3. `Dashboard` renders `Profile` without receiving any props.
4. `Profile` retrieves the object using `useContext(UserContext)`.

> Context API avoids unnecessary prop drilling.

---

#### Exercise 2 - Theme Switcher

Create a Context that stores the theme.

Requirements:
- Initial theme: `"light"`.
- Display the current theme.
- Add a button to switch between light and dark.
- Change the background and text colors.

Solution:

Create `App.jsx`:
```js
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext();

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Dashboard />
    </ThemeContext.Provider>
  );
}

function Dashboard() {
  return <Theme />;
}

function Theme() {
  const { theme, setTheme } = useContext(ThemeContext);

  const isLight = theme === "light";

  return (
    <div
      style={{
        backgroundColor: isLight ? "white" : "#222",
        color: isLight ? "black" : "white",
        padding: "30px"
      }}
    >
      <h2>Current Theme: {theme}</h2>

      <button
        onClick={() =>
          setTheme(isLight ? "dark" : "light")
        }
      >
        Change Theme
      </button>
    </div>
  );
}

export default App;
```
**How does it work?** <br/>
Initially:
```js
const [theme, setTheme] = useState("light");
```
The theme is light. <br/>
When the button is clicked:
```js
setTheme(isLight ? "dark" : "light");
```

If the current theme is light, it changes to dark. Otherwise, it changes back to light.

| Expected Output |
| :-------------: |
| <img width="540" height="80" alt="image" src="https://github.com/user-attachments/assets/96e1187b-12a7-4f87-8bd5-4ec69b92a96e" /> |


> Imp: Notice that `Dashboard` and `Theme` do not need to receive theme props. The `Theme` component directly accesses the Context.


---

#### Exercise 3 - Login Context

Create an authentication Context.

Requirements:
- Initially, the user is logged out.
- Display `Please Login` when logged out.
- Add a Login button.
- After login, display `Welcome Rahul`.
- Add a Logout button.

Create `App.jsx`:
```js
import { createContext, useContext, useState } from "react";

const AuthContext = createContext();

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  const login = () => {
    setIsLoggedIn(true);
  };

  const logout = () => {
    setIsLoggedIn(false);
  };

  return (
    <AuthContext.Provider value={{ isLoggedIn, login, logout }}>
      <Dashboard />
    </AuthContext.Provider>
  );
}

function Dashboard() {
  return <Profile />;
}

function Profile() {
  const { isLoggedIn, login, logout } = useContext(AuthContext);

  return (
    <div>
      {isLoggedIn ? (
        <>
          <h2>Welcome Rahul</h2>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <>
          <h2>Please Login</h2>
          <button onClick={login}>Login</button>
        </>
      )}
    </div>
  );
}

export default App;
```

| Execution Flow |
| :------------: |
| <img width="182" height="300" alt="image" src="https://github.com/user-attachments/assets/36d5708e-03c9-4c29-9ff7-360543541cbb" /> |

> Imp point: Context can share both data and functions. Here, we share `isLoggedIn`, `login`, and `logout`.

In a real application, authentication must also be validated securely by the backend. A frontend boolean alone does not provide security.

---

#### Exercise 4 - Shopping Cart

Create a Cart Context that stores an array:
```js
const initialCart = [
  { id: 1, name: "Laptop", price: 50000 },
  { id: 2, name: "Mouse", price: 1000 }
];
```
Display all products and calculate the total price using `reduce()`.

Solution

Create `App.jsx`:
```js
import { createContext, useContext } from "react";

const CartContext = createContext();

function App() {
  const initialCart = [
    { id: 1, name: "Laptop", price: 50000 },
    { id: 2, name: "Mouse", price: 1000 }
  ];

  return (
    <CartContext.Provider value={initialCart}>
      <ShoppingCart />
    </CartContext.Provider>
  );
}

function ShoppingCart() {
  const cart = useContext(CartContext);

  const totalPrice = cart.reduce((total, product) => {
    return total + product.price;
  }, 0);

  return (
    <div>
      <h2>Shopping Cart</h2>

      {cart.map((product) => (
        <p key={product.id}>
          {product.name} - ₹{product.price}
        </p>
      ))}

      <h3>Total Price: ₹{totalPrice}</h3>
    </div>
  );
}

export default App;
```
| Expected Output |
| :-------------: |
| <img width="668" height="156" alt="image" src="https://github.com/user-attachments/assets/af1cf107-cd93-4b4e-9769-3b77d16df31d" /> |

Let's understand `reduce()` carefully
```js
const totalPrice = cart.reduce((total, product) => {
  return total + product.price;
}, 0);
```
| Iteration	| Previous total | Product price | New total |
|-----------|----------------|---------------|-----------|
| 1	        | 0	             | 50,000	       | 50,000    |
| 2	        | 50,000	       | 1,000	       | 51,000    |

The final result is `51000`.

Imp: This exercise uses a fixed cart. In a real shopping cart, you would usually manage the cart with `useState` inside the Provider so products can be added or removed.

---

#### Exercise 5 - Predict the Output

What will this application display after clicking the button once?
```js
import { createContext, useContext, useState } from "react";

const CountContext = createContext();

function App() {
  const [count, setCount] = useState(10);

  return (
    <CountContext.Provider value={count}>
      <Counter />
      <button onClick={() => setCount(count + 5)}>
        Increase
      </button>
    </CountContext.Provider>
  );
}

function Counter() {
  const count = useContext(CountContext);

  return <h2>Count: {count}</h2>;
}
```
Options: 
- [ ] A. Count: 10
- [x] B. Count: 15
- [ ] C. Count: 5
- [ ] D. Count: undefined

Solution:

Initial output:
```text
Count: 10
```
After clicking Increase once:
```text
Count: 15
```

Why? <br/>
Step 1: The state is initialized:
```js
const [count, setCount] = useState(10);
```
Step 2: Context receives the current count:
```js
<CountContext.Provider value={count}>
```
Step 3: The button updates state:
```js
onClick={() => setCount(count + 5)}
```
Calculation: `10 + 5 = 15`

Step 4: React re-renders `App`, updates the Provider value, and `Counter` receives the new value through `useContext()`.


---
</details>
<!-------------------------------->


<details>
  <summary> 10. <b> Quick Recap - React Context API </b> </summary>

<br/>

| Concept	          | Description                                               |
|-------------------|-----------------------------------------------------------|
| `createContext()`	| Creates Context                                           |
| Provider	        | Shares the value                                          |
| `useContext()`	  | Reads the value                                           |
| Prop drilling	    | Passing props through unnecessary intermediate components |
| Context	          | Shares data across descendants                            |
| Context update	  | Consumers receive the updated value                       |
| Default value	    | Used when no matching Provider exists                     |
 
Question: **How do we avoid prop drilling in React?** <br/>
Answer: We use the React Context API when multiple components need access to shared data. We create a Context using `createContext()`, provide the shared value using its Provider, and access that value in child components using `useContext()`. This avoids passing props through unnecessary intermediate components.


</details>
<!-------------------------------->

---

### 12. `useReducer` Hook

<details>
  <summary> Contents </summary>

Goal: Learn how to manage complex component state using the `useReducer` Hook.

Previously, we used `useState` to manage state such as counters, forms, and themes.

But what happens when a component has multiple state values and several actions that update them? <br/>
This is where `useReducer` becomes useful.

- Why `useReducer` is useful.
- `useReducer()` syntax.
- Reducer functions and actions.
- State management with multiple actions.
- Counter and shopping cart examples.
- `useState` vs `useReducer`.


</details>

<details>
  <summary> 1. <b> What is <code>useReducer</code>? </b> </summary>

<br/>

> **`useReducer` is a React Hook used to manage component state through a reducer function.**

It is especially useful when:
- State has multiple related values.
- State updates involve complex logic.
- Several actions can modify the same state.
- You want state-update logic organized in one place.

Think of it like a bank account:
- Current balance = State.
- Deposit or withdraw = Action.
- Banking rules = Reducer.
- Dispatch = Request to perform an action.

---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> <code>useReducer</code> syntax</b> </summary>

<br/>

```js
const [state, dispatch] = useReducer(reducer, initialState);
```

Let's understand each part.
| Part	         | Meaning                                 |
|----------------|-----------------------------------------|
| `state`	       | Current state value                     |
| `dispatch`	   | Sends an action to the reducer          |
| `reducer`	     | Function that decides how state changes |
| `initialState` | Starting state                          |

A reducer function generally looks like this:
```js
function reducer(state, action) {
  switch (action.type) {
    case "ACTION_NAME":
      return newState;

    default:
      return state;
  }
}
```

Imp: A reducer should be a pure function. It should calculate and return the next state without directly modifying the existing state.

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> Example - Counter using <code>useReducer</code> </b> </summary>

<br/>

Let's create a counter with three operations:
- Increase
- Decrease
- Reset

code:
```js
import { useReducer } from "react";

// Step 1: Initial state
const initialState = {
  count: 0
};

// Step 2: Reducer function
function reducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { count: state.count + 1 };

    case "DECREMENT":
      return { count: state.count - 1 };

    case "RESET":
      return initialState;

    default:
      return state;
  }
}

// Step 3: Component
function App() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  return (
    <div>
      <h2>Count: {state.count}</h2>

      <button onClick={() => dispatch({ type: "INCREMENT" })}>
        Increase
      </button>

      <button onClick={() => dispatch({ type: "DECREMENT" })}>
        Decrease
      </button>

      <button onClick={() => dispatch({ type: "RESET" })}>
        Reset
      </button>
    </div>
  );
}

export default App;
```
**How does it work?**

When the user clicks Increase:
```js
dispatch({ type: "INCREMENT" });
```
React sends this action to the reducer.

The reducer receives two arguments:
```js
function reducer(state, action)
```

For example:
```js
state = { count: 0 };

action = { type: "INCREMENT" };
```
The reducer checks:
```js
case "INCREMENT":
  return { count: state.count + 1 };
```
It returns:
```js
{ count: 1 }
```

React uses this as the next state and re-renders the component.

<img width="674" height="321" alt="image" src="https://github.com/user-attachments/assets/aae9bfbe-90df-4c79-ba48-0a400d2e7f57" />


---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Understanding Actions </b> </summary>

<br/>

> **An action is an object that describes what we want to do**.

Example:
```js
dispatch({ type: "INCREMENT" });
```

Another example:
```js
dispatch({
  type: "ADD",
  payload: 100
});
```
Here:
- `type` identifies the operation.
- `payload` contains additional data needed for that operation.

We can name the extra property `payload`, `amount`, or anything meaningful. `payload` is a common convention.

---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> Example - Bank Account </b> </summary>

<br/>

Let's implement deposit and withdrawal operations.

Code:
```js
import { useReducer } from "react";

const initialState = {
  balance: 1000
};

function bankReducer(state, action) {
  switch (action.type) {
    case "DEPOSIT":
      return {
        balance: state.balance + action.payload
      };

    case "WITHDRAW":
      if (action.payload > state.balance) {
        return state;
      }

      return {
        balance: state.balance - action.payload
      };

    case "RESET":
      return initialState;

    default:
      return state;
  }
}

function App() {
  const [state, dispatch] = useReducer(
    bankReducer,
    initialState
  );

  return (
    <div>
      <h2>Bank Balance: ₹{state.balance}</h2>

      <button
        onClick={() =>
          dispatch({ type: "DEPOSIT", payload: 500 })
        }
      >
        Deposit ₹500
      </button>

      <button
        onClick={() =>
          dispatch({ type: "WITHDRAW", payload: 200 })
        }
      >
        Withdraw ₹200
      </button>

      <button onClick={() => dispatch({ type: "RESET" })}>
        Reset
      </button>
    </div>
  );
}

export default App;
```
Execution 

Initial balance = ₹1,000.
| Operation	    | Calculation	  | Balance |
|---------------|---------------|---------|
| Initial	      | —	            | ₹1,000  |
| Deposit ₹500  | 1,000 + 500	  | ₹1,500  |
| Withdraw ₹200	| 1,500 - 200	  | ₹1,300  |
| Reset	        | Initial state | ₹1,000  |

> Imp concept: We use `action.payload` to pass the deposit or withdrawal amount to the reducer.

---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b> Multiple state values with <code>useReducer</code> </b> </summary>

<br/>

One major advantage is that we can manage related state values together.

Example: Student management.
```js
import { useReducer } from "react";

const initialState = {
  name: "Rahul",
  age: 22,
  course: "Computer Science"
};

function studentReducer(state, action) {
  switch (action.type) {
    case "UPDATE_NAME":
      return {
        ...state,
        name: action.payload
      };

    case "UPDATE_AGE":
      return {
        ...state,
        age: action.payload
      };

    case "UPDATE_COURSE":
      return {
        ...state,
        course: action.payload
      };

    default:
      return state;
  }
}

function App() {
  const [student, dispatch] = useReducer(
    studentReducer,
    initialState
  );

  return (
    <div>
      <h2>Student Details</h2>

      <p>Name: {student.name}</p>
      <p>Age: {student.age}</p>
      <p>Course: {student.course}</p>

      <button
        onClick={() =>
          dispatch({ type: "UPDATE_NAME", payload: "Amit" })
        }
      >
        Update Name
      </button>

      <button
        onClick={() =>
          dispatch({ type: "UPDATE_AGE", payload: 25 })
        }
      >
        Update Age
      </button>

      <button
        onClick={() =>
          dispatch({
            type: "UPDATE_COURSE",
            payload: "Data Science"
          })
        }
      >
        Update Course
      </button>
    </div>
  );
}

export default App;
```
Notice this:
```js
return {
  ...state,
  name: action.payload
};
```
Why use the **spread operator**? <br/>
Because we want to update only the name while preserving age and course.

Without spreading the previous state, the other properties would be lost.

---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> <code>useState</code> vs <code>useReducer</code> </b> </summary>

<br/>

| Feature	  | `useState`	           | `useReducer`            |
|-----------|------------------------|-------------------------|
| Best for	| Simple state	         | Complex state logic     |
| Updates	  | Direct setter	         | Dispatch actions        |
| Logic	    | Often inside component | Centralized in reducer  |
| Structure	| Simpler	               | More organized          |
| Example	  | Toggle, counter	       | Forms, carts, workflows |

**When should you use `useState`?**  <br/>
For a simple counter, boolean toggle, or individual input.

**When should you use `useReducer`?**  <br/>
When multiple actions update related state or when the update logic becomes complicated.

Neither Hook is universally better. Choose based on the complexity of your state.

---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> <code>useReducer</code> with Context API </b> </summary>

<br/>

We have now learned two important Hooks:
- `useContext` shares data across components.
- `useReducer` manages state using actions and a reducer.

They can be combined to share complex state across an application.

For example:
```js
const [cart, dispatch] = useReducer(cartReducer, initialCart);
```

We can then provide both values:
```js
<CartContext.Provider value={{ cart, dispatch }}>
  {children}
</CartContext.Provider>
```
Any descendant can read the cart and dispatch actions.

This pattern is useful for shopping carts, authentication state, and other shared application state.

---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> Questions Answers </b> </summary>

<br/>

Q1. **What is `useReducer`?**  <br/>
Ans: `useReducer` is a React Hook used for managing state through a reducer function. It is useful when state transitions involve multiple actions or complex logic.

Q2. **What is a reducer function?**  <br/>
Ans: A reducer is a function that receives the current state and an action, then returns the next state.

Q3. **What is dispatch?**  <br/>
Ans: dispatch is a function used to send an action to the reducer to request a state update.

Q4. **What is an action?**  <br/>
Ans: An action is an object describing what should happen. It commonly contains a type property and may contain a payload.

Q5. **Can we modify state directly inside a reducer?**  <br/>
Ans: No. We should return a new state instead of mutating the existing state. Reducers should be pure functions.

Q6. **Can we use `useReducer` with Context API?**   <br/>
Ans: Yes. We can provide the reducer-managed state and dispatch function through Context so multiple components can access and update shared state.

---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> Coding Practice </b> </summary>

<br/>

#### Exercise 1 - Counter Application

Build a counter using `useReduce`r.

Requirements:
- Initial count: 0.
- Increase by 1.
- Decrease by 1.
- Reset to 0.
- Do not allow the count to go below 0.


Create `App.jsx`:
```js
import { useReducer } from "react";

const initialState = {
  count: 0
};

function counterReducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return {
        count: state.count + 1
      };

    case "DECREMENT":
      return {
        count: Math.max(0, state.count - 1)
      };

    case "RESET":
      return initialState;

    default:
      return state;
  }
}

function App() {
  const [state, dispatch] = useReducer(
    counterReducer,
    initialState
  );

  return (
    <div>
      <h2>Count: {state.count}</h2>

      <button onClick={() => dispatch({ type: "INCREMENT" })}>
        Increase
      </button>

      <button onClick={() => dispatch({ type: "DECREMENT" })}>
        Decrease
      </button>

      <button onClick={() => dispatch({ type: "RESET" })}>
        Reset
      </button>
    </div>
  );
}

export default App;
```
Let's understand the important logic
```js
count: Math.max(0, state.count - 1)
```
`Math.max()` returns the larger of the two numbers.

For example:
```js
Math.max(0, 5 - 1); // 4
Math.max(0, 1 - 1); // 0
Math.max(0, 0 - 1); // 0
```
Therefore, the counter never becomes negative.

Expected Output:
| Operation | Count |
|-----------|-------|
| Initial	  | 0     |
| Increase	| 1     |
| Increase	| 2     |
| Decrease	| 1     |
| Decrease	| 0     |
| Decrease	| 0     |
| Reset	    | 0     |

> Remember: `dispatch()` sends an action; the reducer calculates the next state.

---

#### Exercise 2 - Shopping Cart

Create a shopping cart using `useReducer`.
```js
Initial state:
const initialState = {
  cart: []
};
```

Requirements:
- Add products.
- Remove products.
- Calculate total price.
- Use `action.payload` to pass product information.

Example product:
```js
{
  id: 1,
  name: "Laptop",
  price: 50000
}
```

Solution

Create `App.jsx`:
```js
import { useReducer } from "react";

const initialState = {
  cart: []
};

function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_PRODUCT":
      return {
        ...state,
        cart: [...state.cart, action.payload]
      };

    case "REMOVE_PRODUCT":
      return {
        ...state,
        cart: state.cart.filter(
          product => product.id !== action.payload
        )
      };

    default:
      return state;
  }
}

function App() {
  const [state, dispatch] = useReducer(
    cartReducer,
    initialState
  );

  const products = [
    { id: 1, name: "Laptop", price: 50000 },
    { id: 2, name: "Mouse", price: 1000 },
    { id: 3, name: "Keyboard", price: 2000 }
  ];

  const totalPrice = state.cart.reduce(
    (total, product) => total + product.price,
    0
  );

  return (
    <div>
      <h2>Available Products</h2>

      {products.map(product => (
        <div key={product.id}>
          {product.name} - ₹{product.price}

          <button
            onClick={() =>
              dispatch({
                type: "ADD_PRODUCT",
                payload: product
              })
            }
          >
            Add to Cart
          </button>
        </div>
      ))}

      <hr />

      <h2>Shopping Cart</h2>

      {state.cart.map(product => (
        <div key={product.id}>
          {product.name} - ₹{product.price}

          <button
            onClick={() =>
              dispatch({
                type: "REMOVE_PRODUCT",
                payload: product.id
              })
            }
          >
            Remove
          </button>
        </div>
      ))}

      <h3>Total Price: ₹{totalPrice}</h3>
    </div>
  );
}

export default App;
```
Let's understand the reducer

**Adding a product**:
```js
case "ADD_PRODUCT":
  return {
    ...state,
    cart: [...state.cart, action.payload]
  };
```
Suppose the existing cart contains:
```js
[
  { id: 1, name: "Laptop", price: 50000 }
]
```
When we add a Mouse, the new cart becomes:
```js
[
  { id: 1, name: "Laptop", price: 50000 },
  { id: 2, name: "Mouse", price: 1000 }
]
```
We use the spread operator to create a new array rather than modifying the original array.

**Removing a product**:
```js
cart: state.cart.filter(
  product => product.id !== action.payload
)
```
If `action.payload` is `2`, the product with ID 2 is removed.

Calculating total price:
```js
const totalPrice = state.cart.reduce(
  (total, product) => total + product.price,
  0
);
```

| Expected Output |
|  :-----------:  |
| <img width="769" height="221" alt="image" src="https://github.com/user-attachments/assets/287a9e6d-66ed-4811-b4c3-14738ee911de" /> |



Note: This example allows adding the same product more than once. A production cart might instead increase the product quantity.

---

#### Exercise 3 - Student Management

Create a reducer to manage:
```js
const initialState = {
  name: "Rahul",
  age: 22,
  course: "Computer Science"
};
```

Requirements:
- Update student name.
- Update student age.
- Update course.
- Reset all details to initial values.

Solution:
```js
import { useReducer } from "react";

const initialState = {
  name: "Rahul",
  age: 22,
  course: "Computer Science"
};

function studentReducer(state, action) {
  switch (action.type) {
    case "UPDATE_NAME":
      return {
        ...state,
        name: action.payload
      };

    case "UPDATE_AGE":
      return {
        ...state,
        age: action.payload
      };

    case "UPDATE_COURSE":
      return {
        ...state,
        course: action.payload
      };

    case "RESET":
      return initialState;

    default:
      return state;
  }
}

function App() {
  const [student, dispatch] = useReducer(
    studentReducer,
    initialState
  );

  return (
    <div>
      <h2>Student Details</h2>

      <p>Name: {student.name}</p>
      <p>Age: {student.age}</p>
      <p>Course: {student.course}</p>

      <button
        onClick={() =>
          dispatch({
            type: "UPDATE_NAME",
            payload: "Amit"
          })
        }
      >
        Update Name
      </button>

      <button
        onClick={() =>
          dispatch({
            type: "UPDATE_AGE",
            payload: 25
          })
        }
      >
        Update Age
      </button>

      <button
        onClick={() =>
          dispatch({
            type: "UPDATE_COURSE",
            payload: "Data Science"
          })
        }
      >
        Update Course
      </button>

      <button onClick={() => dispatch({ type: "RESET" })}>
        Reset
      </button>
    </div>
  );
}

export default App;
```
Let's understand the spread operator

Consider:
```js
case "UPDATE_NAME":
  return {
    ...state,
    name: action.payload
  };
```
Initially:
```js
{
  name: "Rahul",
  age: 22,
  course: "Computer Science"
}
```
After updating the name:
```js
{
  name: "Amit",
  age: 22,
  course: "Computer Science"
}
```
Why?
- `...state` copies all existing properties.
-   name: action.payload   replaces the name.
- Age and course remain unchanged.

**Expected output after all three updates Student Details**
```text
Student Details

Name: Amit

Age: 25

Course: Data Science
```
After clicking Reset:
```text
Name: Rahul
Age: 22
Course: Computer Science
```

> Always return a new object when updating object state in a reducer. Avoid directly changing `state.name`.

---

#### Exercise 4 - Login Management

Create a login system using `useReducer`.

Requirements:
- Initial status: logged out.
- `LOGIN` action changes status to logged in.
- `LOGOUT` action changes status to logged out.
- Display the correct message based on login status.

Solution:
```js
import { useReducer } from "react";

const initialState = {
  isLoggedIn: false
};

function authReducer(state, action) {
  switch (action.type) {
    case "LOGIN":
      return {
        isLoggedIn: true
      };

    case "LOGOUT":
      return {
        isLoggedIn: false
      };

    default:
      return state;
  }
}

function App() {
  const [state, dispatch] = useReducer(
    authReducer,
    initialState
  );

  return (
    <div>
      {state.isLoggedIn ? (
        <>
          <h2>Welcome Rahul!</h2>

          <button
            onClick={() => dispatch({ type: "LOGOUT" })}
          >
            Logout
          </button>
        </>
      ) : (
        <>
          <h2>Please Login</h2>

          <button
            onClick={() => dispatch({ type: "LOGIN" })}
          >
            Login
          </button>
        </>
      )}
    </div>
  );
}

export default App;
```
Let's understand the logic

Initially:
```js
isLoggedIn: false
```
The condition:
```js
state.isLoggedIn ? (
  <h2>Welcome Rahul!</h2>
) : (
  <h2>Please Login</h2>
)
```
Since the value is false, React displays:
```text
Please Login
```
After clicking Login:
```js
dispatch({ type: "LOGIN" });
```
The reducer returns:
```js
{
  isLoggedIn: true
}
```
Now React displays:
```text
Welcome Rahul!
```

<img width="781" height="211" alt="image" src="https://github.com/user-attachments/assets/2bbbdff4-2eb5-40ca-a2d8-bd738e71abf8" />


> In a real application, actual login credentials and authentication must be handled securely by the backend.

---

#### Exercise 5 - Predict the Output

Read this code:
```js
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "ADD":
      return state + action.payload;

    case "SUBTRACT":
      return state - action.payload;

    default:
      return state;
  }
}

function App() {
  const [count, dispatch] = useReducer(reducer, 10);

  return (
    <div>
      <h2>{count}</h2>

      <button
        onClick={() =>
          dispatch({ type: "ADD", payload: 5 })
        }
      >
        Add
      </button>

      <button
        onClick={() =>
          dispatch({ type: "SUBTRACT", payload: 3 })
        }
      >
        Subtract
      </button>
    </div>
  );
}
```
What will the count be after these operations in order?
1. Click Add.
2. Click Add again.
3. Click Subtract.

Choose the answer
- [ ] A. 12
- [x] B. 17
- [ ] C. 20
- [ ] D. 15

Solution:

Initial state:
```js
const [count, dispatch] = useReducer(reducer, 10);
```
Therefore:
```text
count = 10
```
The reducer has two operations:
```js
case "ADD":
  return state + action.payload;

case "SUBTRACT":
  return state - action.payload;
```

Step-by-step execution
| Operation	 | Calculation | Result |
|------------|-------------|--------|
| Initial	   | —	         | 10     |
| First Add	 | 10 + 5	     | 15     |
| Second Add | 15 + 5	     | 20     |
| Subtract	 | 20 - 3	     | 17     |

> The reducer receives the latest state for each dispatched action.

Unlike directly using a stale state value from a render, reducer actions are processed against the current reducer state.

---
</details>
<!-------------------------------->

<details>
  <summary> 11. <b> Quick Recap: <code>useReducer</code> </b> </summary>

<br/>

| Term	          | Meaning                                 | 
|-----------------|-----------------------------------------|
| `useReducer`	  | Hook for reducer-based state management |
| Reducer	        | Function that calculates the next state |
| State	          | Current data                            |
| Action	        | Describes the operation                 |
| Dispatch	      | Sends the action                        |
| Payload	        | Additional data carried by an action    |
| Initial state	  | Starting state                          |
| Spread operator	| Helps create updated objects and arrays |


1. **What is `useReducer`?** <br/>
Ans: A Hook for managing state through a reducer function.

2. **What is dispatch?**  <br/> 
Ans: A function that sends an action to the reducer.

3. **What is payload?**  <br/> 
Ans: Additional information required for a state update.

4. **Why should reducers be pure?**  <br/> 
Ans: To make state transitions predictable and avoid side effects.

5. **Can `useReducer` be combined with Context?**  <br/> 
Ans: Yes, to share complex state across multiple components.


</details>
<!-------------------------------->

---

### 13. Custom Hooks

<details>
  <summary> Contents </summary>

Goal: Learn how to create reusable logic in React and share it between multiple components.

So far, we've learned built-in React Hooks:
- `useState`
- `useEffect`
- `useRef`
- `useMemo`
- `useCallback`
- `useContext`
- `useReducer`

Now let's learn how to create our own Hooks.

- What are Custom Hooks?
- Why do we need them?
- Rules of Custom Hooks.
- Creating `useCounter()`.
- Creating `useFetch()`.
- Sharing reusable logic between components.
- Custom Hooks vs regular functions.

</details>

<details>
  <summary> 1. <b> What is a Custom Hook? </b> </summary>

<br/>

> **A Custom Hook is a JavaScript function that uses React Hooks and allows us to reuse stateful logic across multiple components.**

For example, suppose two components need counter functionality.

Without Custom Hooks, we might repeat the same `useState` and event-handler logic in both components.

With a Custom Hook, we write the logic once and reuse it.

**Real-life analogy**: <br/>
Think of a calculator function. Instead of writing addition logic every time, we create one reusable function and call it wherever needed.

Custom Hooks work similarly, but they can also reuse React state, effects, and other Hooks.

---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> Rules of Custom Hooks </b> </summary>

<br/>

There are two important rules.

**Rule 1: Custom Hook names must start with `use`.**

Valid examples:
```js
useCounter()
useFetch()
useAuth()
useLocalStorage()
```

Invalid example:
```js
counter()
```

**Rule 2: Follow the Rules of Hooks.**

Call Hooks:
- At the top level of a React component or Custom Hook.
- Not inside loops, conditions, or nested functions.
- Not inside ordinary JavaScript functions.

> Remember: A Custom Hook is still a Hook, so the same rules apply.

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> First Custom Hook - <code>useCounter()</code> </b> </summary>

<br/>

Let's create a reusable counter Hook.

**Step 1: Create `useCounter.js`**
```js
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  const decrement = () => {
    setCount(prev => prev - 1);
  };

  const reset = () => {
    setCount(initialValue);
  };

  return {
    count,
    increment,
    decrement,
    reset
  };
}

export default useCounter;
```

**Step 2: Use it in `App.jsx`**
```js
import useCounter from "./useCounter";

function App() {
  const { count, increment, decrement, reset } =
    useCounter(10);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={increment}>Increase</button>

      <button onClick={decrement}>Decrease</button>

      <button onClick={reset}>Reset</button>
    </div>
  );
}

export default App;
```

| Expected output | 
|  :----------:   |
| <img width="1067" height="172" alt="image" src="https://github.com/user-attachments/assets/4ac3ade6-c179-4b85-b83e-c91d45010239" /> |


Let's understand the code
```js
function useCounter(initialValue = 0)
```
This creates a Custom Hook with a default initial value of zero.
```js
const [count, setCount] = useState(initialValue);
```
The Hook manages its own state.
```js
return {
  count,
  increment,
  decrement,
  reset
};
```
It returns the state and functions so the component can use them.

> Imp: The Custom Hook shares logic, not one shared state instance. Each component calling `useCounter()` gets its own independent state.


---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Reusing one Custom Hook in multiple components </b> </summary>

<br/>

Imagine we need two counters in the same application.

```js
import useCounter from "./useCounter";

function FirstCounter() {
  const { count, increment } = useCounter(0);

  return (
    <div>
      <h3>First Counter: {count}</h3>
      <button onClick={increment}>Increase First</button>
    </div>
  );
}

function SecondCounter() {
  const { count, increment } = useCounter(100);

  return (
    <div>
      <h3>Second Counter: {count}</h3>
      <button onClick={increment}>Increase Second</button>
    </div>
  );
}

function App() {
  return (
    <>
      <FirstCounter />
      <SecondCounter />
    </>
  );
}

export default App;
```

Expected initial output:
```text
First Counter: 0
Second Counter: 100
```
If you click Increase First:
```text
First Counter: 1
Second Counter: 100
```
The second counter does not change.

Why?  <br/>
Each component has its own independent `useState` instance.

If we want multiple components to share the same state, you can use Context API or another state-management approach.

---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> Practical Custom Hook - <code>useFetch()</code> </b> </summary>

<br/>

One common requirement in React applications is fetching data from an API.

Suppose three components need to fetch data.

Instead of writing `useEffect`, loading, error, and fetch logic repeatedly, we can create a reusable Hook.

**Step 1: Create `useFetch.js`**
```js
import { useEffect, useState } from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchData() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(url, {
          signal: controller.signal
        });

        if (!response.ok) {
          throw new Error("Failed to fetch data");
        }

        const result = await response.json();

        setData(result);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchData();

    return () => {
      controller.abort();
    };
  }, [url]);

  return { data, loading, error };
}

export default useFetch;
```
**Step 2: Use it in `App.jsx`**
```js
import useFetch from "./useFetch";

function App() {
  const {
    data: users,
    loading,
    error
  } = useFetch("https://jsonplaceholder.typicode.com/users");

  if (loading) {
    return <h2>Loading...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h2>User List</h2>

      {users.map(user => (
        <p key={user.id}>
          {user.name} - {user.email}
        </p>
      ))}
    </div>
  );
}

export default App;
```

Expected output after a successful request
```text
User List

Leanne Graham - Sincere@april.biz
Ervin Howell - Shanna@melissa.tv
Clementine Bauch - Nathan@yeswework.org
...
```
The actual result comes from the API.

Let's understand the three important states
| State	    | Purpose                              |
|-----------|--------------------------------------|
| `data`	  | Stores API response                  |
| `loading`	| Indicates whether request is running |
| `error`	  | Stores an error message              |

**Why do we use `AbortController`?** <br/>
If the component unmounts or the URL changes, the previous request can be cancelled. This helps avoid unnecessary work and outdated responses.

Also notice:
```js
if (!response.ok) {
  throw new Error("Failed to fetch data");
}
```
`fetch()` does not automatically reject its Promise for HTTP errors such as 404 or 500. We check `response.ok` ourselves.


---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b> Custom Hook - <code>useLocalStorage()</code> </b> </summary>

<br/>

Another useful example is saving state in browser local storage.

We can create a Hook that keeps React state synchronized with local storage.

Create `useLocalStorage.js`:
```js
import { useState } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const storedValue = localStorage.getItem(key);

      return storedValue !== null
        ? JSON.parse(storedValue)
        : initialValue;
    } catch {
      return initialValue;
    }
  });

  const updateValue = (newValue) => {
    setValue(newValue);

    try {
      localStorage.setItem(key, JSON.stringify(newValue));
    } catch (error) {
      console.error("Unable to save value:", error);
    }
  };

  return [value, updateValue];
}

export default useLocalStorage;
```
Use it:
```js
import useLocalStorage from "./useLocalStorage";

function App() {
  const [name, setName] = useLocalStorage(
    "username",
    "Rahul"
  );

  return (
    <div>
      <h2>Hello, {name}</h2>

      <button onClick={() => setName("Amit")}>
        Change Name
      </button>
    </div>
  );
}

export default App;
```
**How does it work?**
1. First, it checks local storage for the saved username.
2. If a value exists, it loads that value.
3. Otherwise, it uses `"Rahul"`.
4. When `setName()` is called, React state and local storage are updated.

This simple implementation is suitable for a single component using the Hook. If multiple components must stay synchronized, additional coordination is needed.

Note: Don't store passwords, access tokens, or other sensitive authentication information in local storage without carefully considering security risks.


---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> Custom Hook vs Normal Function </b> </summary>

<br/>

| Feature	             | Normal Function	       | Custom Hook           |
|----------------------|-------------------------|-----------------------|
| Naming	             | Any valid function name | Must start with `use` |
| Can use React Hooks? | No, not directly	       | Yes                   |
| Can manage state?	   | Not through Hooks	     | Yes                   |
| Can use useEffect?	 | No	                     | Yes                   |
| Main purpose	       | General reusable logic	 | Reusable React logic  |

Example of a normal function:
```js
function add(a, b) {
  return a + b;
}
```

Example of a Custom Hook:
```js
function useCounter() {
  const [count, setCount] = useState(0);

  return [count, setCount];
}
```

The second function uses a React Hook, so it must follow the Rules of Hooks.

---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> Questions Answers </b> </summary>

<br/>

Q1. **What is a Custom Hook in React?**  <br/>
Ans: A Custom Hook is a JavaScript function whose name starts with use and which can use React Hooks to share reusable stateful logic between components.

Q2. **Why do we use Custom Hooks?**  <br/>
Ans: To avoid repeating logic, improve code organization, and make stateful behavior reusable.

Q3. **Can a Custom Hook return multiple values?**  <br/>
Ans: Yes. It can return an array, object, function, or any other JavaScript value.

Q4. **Does a Custom Hook share state between components automatically?**  <br/>
Ans: No. Each component calling the Hook gets its own independent Hook state. Shared state requires a common state owner, such as Context.

Q5. **Can we call a Custom Hook inside a condition?**  <br/>
Ans: No. Hooks must be called at the top level of a React component or another Custom Hook.

Q6. **Can a Custom Hook use another Custom Hook?**  <br/>
Ans: Yes. A Custom Hook can use built-in Hooks and other Custom Hooks.

---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> Coding Practice </b> </summary>


#### Exercise 1 - Create `useCounter()`

Requirements:
- Create a Custom Hook named useCounter.
- Initial value should be configurable.
- Provide increment, decrement, and reset functions.
- Use the Hook inside an App component.

**Step 1: Create `useCounter.js`**
```js
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  const decrement = () => {
    setCount(prev => prev - 1);
  };

  const reset = () => {
    setCount(initialValue);
  };

  return {
    count,
    increment,
    decrement,
    reset
  };
}

export default useCounter;
```

**Step 2: Use it in `App.jsx`**
```js
import useCounter from "./useCounter";

function App() {
  const {
    count,
    increment,
    decrement,
    reset
  } = useCounter(10);

  return (
    <div>
      <h2>Counter: {count}</h2>

      <button onClick={increment}>Increase</button>
      <button onClick={decrement}>Decrease</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

export default App;
```
Expected output:

<img width="763" height="83" alt="image" src="https://github.com/user-attachments/assets/d432efac-689c-4552-8811-5d72ecb5bcb3" />


Here:
- `useCounter(10)` initializes the counter with 10.
- `increment()` increases the value.
- `decrement()` decreases the value.
- `reset()` restores the initial value.


> Imp: The Custom Hook contains reusable stateful logic. The component decides how to display it.


---

#### Exercise 2 - Create `useToggle()`

Requirements:
- Create a Hook named `useToggle`.
- Initial value should be `false`.
- Return the current boolean value and a toggle function.
- Build a Show/Hide component using this Hook.

Step 1: Create `useToggle.js`
```js
import { useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => {
    setValue(prev => !prev);
  };

  return [value, toggle];
}

export default useToggle;
```

Step 2: Use it in `App.jsx`
```js
import useToggle from "./useToggle";

function App() {
  const [isVisible, toggleVisibility] = useToggle(false);

  return (
    <div>
      <button onClick={toggleVisibility}>
        {isVisible ? "Hide" : "Show"}
      </button>

      {isVisible && (
        <h2>Hello! Welcome to React Custom Hooks.</h2>
      )}
    </div>
  );
}

export default App;
```
Expected behavior:

<img width="970" height="297" alt="image" src="https://github.com/user-attachments/assets/3b350d10-68c9-4bfc-99f5-6544beaab355" />

Let's understand this logic
```js
setValue(prev => !prev);
```
The `!` operator reverses a boolean value:
| Previous value | New value |
|----------------|-----------|
| `false`	       | `true`    |
| `true`         | `false`   |

This is a common pattern for:
- Show/hide passwords.
- Open/close modals.
- Expand/collapse sections.
- Toggle menus.


---

#### Exercise 3 - Create `useFetch()`

Requirements:
- Create a reusable API-fetching Hook.
- Manage data, loading, and error.
- Use `useEffect` and `fetch`.
- Display a list of users using the Hook.

API:
```text
https://jsonplaceholder.typicode.com/users
```

Step 1: Create `useFetch.js`
```js
import { useEffect, useState } from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchData() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(url, {
          signal: controller.signal
        });

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const result = await response.json();

        setData(result);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchData();

    return () => {
      controller.abort();
    };
  }, [url]);

  return { data, loading, error };
}

export default useFetch;
```

Step 2: Use it in `App.jsx`
```js
import useFetch from "./useFetch";

function App() {
  const {
    data: users,
    loading,
    error
  } = useFetch("https://jsonplaceholder.typicode.com/users");

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h2>User List</h2>

      {users.map(user => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Expected output after successful API response:
```text
User List

Leanne Graham
Sincere@april.biz

Ervin Howell
Shanna@melissa.tv

Clementine Bauch
Nathan@yeswework.org

...
```

<img width="878" height="451" alt="image" src="https://github.com/user-attachments/assets/a071dbb4-dd61-4a3f-a136-bbae58ff72ed" />

Important concepts:
1. `useEffect` runs the API request after rendering.
2. `fetch()` returns a Promise.
3. `await` waits for the response.
4. `response.ok` checks HTTP success.
5. `AbortController` cancels outdated or unneeded requests.
6. `finally` handles the loading state after success or failure.

---

#### Exercise 4 - Create `useLocalStorage()`

Requirements:
- Create a Custom Hook that stores a username.
- Read the saved username from local storage.
- Update the saved username when the user clicks a button.
- Display the updated username.

Step 1: Create `useLocalStorage.js`
```js
import { useState } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const storedValue = localStorage.getItem(key);

      return storedValue !== null
        ? JSON.parse(storedValue)
        : initialValue;
    } catch {
      return initialValue;
    }
  });

  const updateValue = (newValue) => {
    setValue(newValue);

    try {
      localStorage.setItem(
        key,
        JSON.stringify(newValue)
      );
    } catch (error) {
      console.error("Unable to save:", error);
    }
  };

  return [value, updateValue];
}

export default useLocalStorage;
```

Step 2: Use it in `App.jsx`
```js
import useLocalStorage from "./useLocalStorage";

function App() {
  const [name, setName] = useLocalStorage(
    "username",
    "Rahul"
  );

  return (
    <div>
      <h2>Hello, {name}!</h2>

      <button onClick={() => setName("Amit")}>
        Change Username
      </button>

      <button onClick={() => setName("Priya")}>
        Change to Priya
      </button>
    </div>
  );
}

export default App;
```
**Expected behavior**:

Initially:
```text
Hello, Rahul!
```
After clicking Change Username:
```text
Hello, Amit!
```
The browser's local storage contains:
```js
localStorage.getItem("username");
// '"Amit"'
```
Notice that the stored value is JSON-serialized, which is why the string includes quotation marks.


Important concepts
| Method	                 | Purpose                               |
|--------------------------|---------------------------------------|
| `localStorage.getItem()` | Read stored data                      |
| `localStorage.setItem()` | Save data                             |
| `JSON.stringify()`	     | Convert JavaScript value to JSON      |
| `JSON.parse()`	         | Convert JSON back to JavaScript value |

> Unlike React state, local storage persists data after a browser refresh. However, this example does not synchronize updates made by other components or browser tabs.

---

#### Exercise 5 - Predict the Output

Read this code:
```js
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  return { count, increment };
}

function App() {
  const counter1 = useCounter();
  const counter2 = useCounter();

  return (
    <div>
      <h2>Counter 1: {counter1.count}</h2>
      <h2>Counter 2: {counter2.count}</h2>

      <button onClick={counter1.increment}>
        Increase Counter 1
      </button>
    </div>
  );
}
```
What will the output be after clicking Increase Counter 1 twice?

Choose answer
- [ ] A. Counter 1: 2, Counter 2: 2
- [x] B. Counter 1: 2, Counter 2: 0
- [ ] C. Counter 1: 0, Counter 2: 2
- [ ] D. Counter 1: 1, Counter 2: 1

Let's understand the given code.

```js
function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  return { count, increment };
}
```
Inside `App`:
```js
const counter1 = useCounter();
const counter2 = useCounter();
```
Each call creates an independent state instance.

Step-by-step execution
| Stage	       | Counter 1 | Counter 2 |
|--------------|-----------|-----------|
| Initial	     | 0	       | 0         |
| First click	 | 1	       | 0         |
| Second click | 2	       | 0         |

Output:
```text
Counter 1: 2
Counter 2: 0
```

Why? <br/>
A Custom Hook reuses logic, not the same state instance.

---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> Quick Recap </b> </summary>

<br/>


Que: What is a Custom Hook?	<br/>
Ans: A reusable function that uses React Hooks.

Que: Why use Custom Hooks?	 <br/>
Ans: To reuse stateful logic.

Que: Naming convention?	<br/>
Ans: Must start with use.

Que: Can Custom Hooks use `useState`?	<br/>
Ans: Yes.

Que: Can Custom Hooks use `useEffect`?	<br/>
Ans: Yes.

Que: Do they share state automatically?	<br/>
Ans: No, each call has independent state.

Que: Can one Custom Hook call another?	<br/>
Ans: Yes.


Que: What is the **difference between a Custom Hook and a React component**? <br/>
Ans: A React component returns JSX to describe UI, whereas a Custom Hook returns values and functions containing reusable logic. Both can use React Hooks, but a Custom Hook is not itself a UI component.

</details>


---

### 14. React Router and Navigation

<details>
  <summary> Contents </summary>

We'll learn how to navigate between different pages in a React application without reloading the entire browser page.

This is an important topic for Full Stack Development because almost every real-world React application needs multiple pages.

1. What is React Router and why do we need it?
2. Installing React Router.
3. BrowserRouter, Routes and Route.
4. Link vs NavLink.
5. `useNavigate` Hook.
6. `useParams` Hook and dynamic routes.
7. Nested routes and Outlet.
8. Protected routes.


</details>

<details>
  <summary> 1. <b> What is React Router? </b> </summary>

<br/>

> **React Router** is a library used to handle navigation and routing in React applications.

Imagine you're building a student management application. It may have these pages:
- Home
- About
- Students
- Student Details
- Login
- Dashboard

Without React Router, we would need to manually manage which component appears. <br/>
React Router makes this easier by matching the browser URL to the correct component.

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/0133d413-f623-424f-8d60-e1ce6b8d87b4" />


**Why do we need React Router?**
1. Navigate between pages without a full page reload.
2. Create multiple routes.
3. Pass dynamic values through URLs.
4. Build nested layouts.
5. Protect pages that require authentication.

---
</details>
<!-------------------------------->


<details>
  <summary> 2. <b> Install React Router </b> </summary>

<br/>

Open React project in VS Code terminal and run:
```bash
npm install react-router
```

We'll use the modern `react-router` package API.

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> BrowserRouter, Routes and Route </b> </summary>

<br/>

These are the fundamental building blocks.
- `BrowserRouter`: Enables browser-based routing.
- `Routes`: Groups your route definitions.
- `Route`: Connects a URL path to a component.

**Step 1: Create components**

Create a `pages` folder inside `src`.

`Home.jsx`
```js
function Home() {
  return <h1>Welcome to Home Page</h1>;
}

export default Home;
```

`About.jsx`
```js
function About() {
  return <h1>This is About Page</h1>;
}

export default About;
```

`Contact.jsx`
```js
function Contact() {
  return <h1>This is Contact Page</h1>;
}

export default Contact;
```

**Step 2: Configure routing in `App.jsx`**

```js
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import Home from "./pages/Home";
import About from "./pages/About";
import Contact from "./pages/Contact";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />

        <Route
          path="/about"
          element={<About />}
        />

        <Route
          path="/contact"
          element={<Contact />}
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**How does it work?**

| Browser URL	| Component displayed |
|-------------|---------------------|
| `/`	        | Home                |
| `/about`	  | About               |
| `/contact`	| Contact             |

Imp: `element` receives JSX, so we write `element={<Home />}`, not `element={Home}`.


---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Link vs NavLink </b> </summary>

<br/>

Suppose we want to create a navigation menu.

React Router provides two important components:
- `Link`: Navigates to another route without reloading the page.
- `NavLink`: Does the same, but also provides an active state for the current route.


**Example using Link**
```js
import { Link } from "react-router";

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/contact">Contact</Link>
    </nav>
  );
}

export default Navbar;
```

**Example using NavLink**
```js
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav>
      <NavLink
        to="/"
        className={({ isActive }) =>
          isActive ? "active" : ""
        }
      >
        Home
      </NavLink>

      <NavLink to="/about">
        About
      </NavLink>
    </nav>
  );
}

export default Navbar;
```

CSS:
```css
.active {
  color: blue;
  font-weight: bold;
}
```

> Note: Use `NavLink` when we want to highlight the currently active navigation item.

---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> <code>useNavigate</code> Hook </b> </summary>

<br/>

Sometimes we want to navigate programmatically instead of clicking a link.

For example:
- After successful login, redirect to dashboard.
- After submitting a form, redirect to another page.
- After logout, redirect to login.

Use the `useNavigate()` hook.

```js
import { useNavigate } from "react-router";

function Login() {
  const navigate = useNavigate();

  function handleLogin() {
    // Login logic
    navigate("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}

export default Login;
```

We can also go back:
```js
navigate(-1);
```
Or go forward:
```js
navigate(1);
```

---

</details>
<!-------------------------------->

<details>
  <summary> 6. <b> Dynamic Routing and <code>useParams</code> </b> </summary>

<br/>

Sometimes a route needs a dynamic value.

For example, a student management application may have:
- `/students/101`
- `/students/102`
- `/students/103`

Instead of creating a separate route for every student, use a dynamic route.

**Step 1: Define the route**
```js
<Route
  path="/students/:id"
  element={<StudentDetails />}
/>
```
Here, `:id` is a dynamic URL parameter.

**Step 2: Read the parameter using `useParams`**

`StudentDetails.jsx`
```js
import { useParams } from "react-router";

function StudentDetails() {
  const { id } = useParams();

  return (
    <h1>Student ID: {id}</h1>
  );
}

export default StudentDetails;
```
When the browser URL is:
```text
/students/101
```
Output:
```text
Student ID: 101
```
When the URL is `/students/102`, the output becomes `Student ID: 102`.

---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> Nested Routing and Outlet </b> </summary>

<br/>

Nested routing allows us to display child pages inside a common parent layout.

For example:
```text
/dashboard
/dashboard/profile
/dashboard/settings
```
All three pages can share the same dashboard sidebar and layout.


**`DashboardLayout.jsx`**
```js
import { Link, Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div>
      <h1>Dashboard</h1>

      <nav>
        <Link to="/dashboard/profile">
          Profile
        </Link>

        <Link to="/dashboard/settings">
          Settings
        </Link>
      </nav>

      <hr />

      <Outlet />
    </div>
  );
}

export default DashboardLayout;
```

Configure nested routes
```js
<Routes>
  <Route
    path="/dashboard"
    element={<DashboardLayout />}
  >
    <Route
      path="profile"
      element={<h2>My Profile</h2>}
    />

    <Route
      path="settings"
      element={<h2>Settings Page</h2>}
    />
  </Route>
</Routes>
```

**What is Outlet**? <br/>
`Outlet` is a placeholder where the matching child route component gets rendered.

<img width="880" height="237" alt="image" src="https://github.com/user-attachments/assets/f5c11cd3-42f9-4c94-b525-0bbbd28b5ac8" />


---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> Protected Routes </b> </summary>

<br/>

A protected route is a page that only authenticated users should be allowed to access.

For example:
- Dashboard
- Profile
- Admin Panel

Here is a basic authentication example:
```js
import { Navigate } from "react-router";

function ProtectedRoute({ isLoggedIn, children }) {
  if (!isLoggedIn) {
    return <Navigate to="/login" replace />;
  }

  return children;
}

export default ProtectedRoute;
```
Use it like this:
```js
<Route
  path="/dashboard"
  element={
    <ProtectedRoute isLoggedIn={isLoggedIn}>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```
If `isLoggedIn` is false, the user is redirected to `/login`.

Note: This is only frontend route protection. Real security must also be enforced by the backend through authentication and authorization checks. Hiding a page in React does not secure its API.

---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is React Router?**  <br/>
Ans: React Router is a library used to manage navigation and routing in React applications without requiring a full page reload for each route transition.

Q2. What is the **difference between Link and NavLink?**  <br/>
Ans: Link navigates between routes. NavLink additionally provides information about whether its route is currently active.

Q3. **What is `useNavigate`?**  <br/>
Ans: `useNavigate` is a React Router hook used to navigate programmatically, such as redirecting users after login.

Q4. **What is `useParams`?**  <br/>
Ans: `useParams` retrieves dynamic parameters from the current URL.

Q5. **What is Outlet?**  <br/>
Ans: Outlet renders the matching child route inside a parent route's layout.

Q6. **What is BrowserRouter?**  <br/>
Ans: It enables routing using the browser's History API and URL paths.

Q7. What is the **difference between client-side and traditional server-side navigation?**  <br/>
Ans: Client-side navigation updates the displayed React UI without a full document reload. Traditional navigation generally requests a new document from the server.

---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> Coding Practice </b> </summary>

<br/>

We'll create a React project with Vite.

Before starting: Install React Router if you haven't already:
```bash
npm install react-router
```

#### Exercise 1 - Basic Routing

Create Home, About and Contact components. <br/>
Configure routes for `/`, `/about` and `/contact`.

**Step 1: Create three components** <br/>

`src/pages/Home.jsx`
```js
function Home() {
  return <h1>Welcome to Home Page</h1>;
}

export default Home;
```

`src/pages/About.jsx`
```js
function About() {
  return <h1>Welcome to About Page</h1>;
}

export default About;
```

`src/pages/Contact.jsx`
```js
function Contact() {
  return <h1>Welcome to Contact Page</h1>;
}

export default Contact;
```

**Step 2: Configure `App.jsx`**

```js
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import Home from "./pages/Home";
import About from "./pages/About";
import Contact from "./pages/Contact";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />

        <Route
          path="/about"
          element={<About />}
        />

        <Route
          path="/contact"
          element={<Contact />}
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**Expected result**:
| URL	                     | Display                 |
|--------------------------|-------------------------|
| `localhost:5173/`	       | Welcome to Home Page    |
| `localhost:5173/about`	 | Welcome to About Page   |
| `localhost:5173/contact` | Welcome to Contact Page |
 
**React Router checks the browser URL and renders the component matching the route.**

---

#### Exercise 2 - Navigation Menu

Create a Navbar using Link or NavLink. Add Home, Students and About links. <br/>
Highlight the active route.

Solution:

`src/components/Navbar.jsx`
```js
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav>
      <NavLink to="/">Home</NavLink>

      {" | "}

      <NavLink to="/students">Students</NavLink>

      {" | "}

      <NavLink to="/about">About</NavLink>
    </nav>
  );
}

export default Navbar;
```

**Add CSS** <br/>
`src/App.css`
```css
nav {
  display: flex;
  gap: 20px;
}

nav a {
  text-decoration: none;
  color: black;
}

nav a.active {
  color: blue;
  font-weight: bold;
}
```

**Create the pages**
```js
// Students.jsx
function Students() {
  return <h1>Students Page</h1>;
}

export default Students;
```

`Update App.jsx`
```js
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import Navbar from "./components/Navbar";

import Home from "./pages/Home";
import Students from "./pages/Students";
import About from "./pages/About";

function App() {
  return (
    <BrowserRouter>
      <Navbar />

      <Routes>
        <Route path="/" element={<Home />} />

        <Route
          path="/students"
          element={<Students />}
        />

        <Route
          path="/about"
          element={<About />}
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**Expected result**:

<img width="761" height="125" alt="image" src="https://github.com/user-attachments/assets/05908d85-f376-4dcf-8a3b-787fe8368dea" />

> Imp: `NavLink` automatically applies the `active` class to the matching route by default.
---

#### Exercise 3 - Dynamic Routing

Create `/students/:id`. Use useParams to display the student ID from the URL.

Solution

`StudentDetails.jsx`
```js
import { useParams } from "react-router";

function StudentDetails() {
  const { id } = useParams();

  return (
    <div>
      <h1>Student Details</h1>
      <h2>Student ID: {id}</h2>
    </div>
  );
}

export default StudentDetails;
```

**Configure the route**
```js
import StudentDetails from "./pages/StudentDetails";

<Route
  path="/students/:id"
  element={<StudentDetails />}
/>
```

**Test in browser** <br/>
Try these URLs:
```text
http://localhost:5173/students/101
http://localhost:5173/students/102
http://localhost:5173/students/103
```

Expected output for `/students/101`:
```text
Student Details
Student ID: 101
```
Here:
1. The browser opens `/students/101`.
2. React Router matches `/students/:id`.
3. `useParams()` reads the dynamic parameter.
4. The value `101` is stored in `id`.
5. React displays the `student ID`.

> **URL parameters are strings. If we need a number, convert it using `Number(id)`**.

---

#### Exercise 4 - Programmatic Navigation

Create a Login component. <br/>
When the user clicks Login, navigate to `/dashboard` using `useNavigate`.

Solution

`Login.jsx`
```js
import { useNavigate } from "react-router";

function Login() {
  const navigate = useNavigate();

  function handleLogin() {
    // Example login action
    navigate("/dashboard");
  }

  return (
    <div>
      <h1>Login Page</h1>

      <button onClick={handleLogin}>
        Login
      </button>
    </div>
  );
}

export default Login;
```

Create `Dashboard.jsx`
```js
function Dashboard() {
  return <h1>Welcome to Dashboard!</h1>;
}

export default Dashboard;
```

**Configure routes**
```js
<Route
  path="/login"
  element={<Login />}
/>

<Route
  path="/dashboard"
  element={<Dashboard />}
/>
```

**Expected behavior**:

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/1d04a804-52c7-477d-b5cf-b5fc9a7f4573" />

Here:
- `useNavigate()` returns a navigation function.
- `navigate("/dashboard")` changes the current route.
- The dashboard component is rendered without a full page reload.

Real-world Note: This example demonstrates navigation only. A real login must verify credentials and authentication with a backend before allowing access.

---

#### Exercise 5 - Nested Routing

Create a Dashboard layout with Profile and Settings child routes. <br/>
Display the child page using Outlet.

**Step 1: Create `DashboardLayout.jsx`**

```js
import {
  Link,
  Outlet
} from "react-router";

function DashboardLayout() {
  return (
    <div>
      <h1>Dashboard</h1>

      <nav>
        <Link to="/dashboard/profile">
          Profile
        </Link>

        {" | "}

        <Link to="/dashboard/settings">
          Settings
        </Link>
      </nav>

      <hr />

      <Outlet />
    </div>
  );
}

export default DashboardLayout;
```

**Step 2: Create `Profile.jsx`**

```js
function Profile() {
  return <h2>My Profile Page</h2>;
}

export default Profile;
```

**Step 3: Create `Settings.jsx`**

```js
function Settings() {
  return <h2>My Settings Page</h2>;
}

export default Settings;
```

**Step 4: Configure nested routes in `App.jsx`**

```js
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import DashboardLayout from "./pages/DashboardLayout";
import Profile from "./pages/Profile";
import Settings from "./pages/Settings";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/dashboard"
          element={<DashboardLayout />}
        >
          <Route
            path="profile"
            element={<Profile />}
          />

          <Route
            path="settings"
            element={<Settings />}
          />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**Expected behavior**:

| URL	                  | Output inside Outlet |
|-----------------------|----------------------|
| `/dashboard/profile`	| My Profile Page      |
| `/dashboard/settings`	| My Settings Page     |

Let's understand the structure:

<img width="765" height="200" alt="image" src="https://github.com/user-attachments/assets/0b664e44-d5c9-43ea-a8f3-c315aaedf9a5" />

The parent layout remains visible while the matching child page changes.

---

#### Exercise 6 - Protected Route

Create a ProtectedRoute component. Redirect unauthenticated users to `/login` and allow authenticated users to see Dashboard.

**Step 1: Create `ProtectedRoute.jsx`**

```js
import { Navigate } from "react-router";

function ProtectedRoute({ isLoggedIn, children }) {
  if (!isLoggedIn) {
    return <Navigate to="/login" replace />;
  }

  return children;
}

export default ProtectedRoute;
```

**Step 2: Create `Login.jsx`**

```js
function Login() {
  return <h1>Please Login First</h1>;
}

export default Login;
```

**Step 3: Create `Dashboard.jsx`**

```js
function Dashboard() {
  return <h1>Welcome to Dashboard!</h1>;
}

export default Dashboard;
```

**Step 4: Configure `App.jsx`**

```js
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import ProtectedRoute from "./ProtectedRoute";
import Login from "./Login";
import Dashboard from "./Dashboard";

function App() {
  // Example authentication state
  const isLoggedIn = false;

  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/login"
          element={<Login />}
        />

        <Route
          path="/dashboard"
          element={
            <ProtectedRoute isLoggedIn={isLoggedIn}>
              <Dashboard />
            </ProtectedRoute>
          }
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Let's understand the output

Case 1: `isLoggedIn = false`
```text
User visits /dashboard
        |
        v
ProtectedRoute checks authentication
        |
        v
isLoggedIn is false
        |
        v
Redirect to /login
```

Case 2: `isLoggedIn = true`
```text
User visits /dashboard
        |
        v
ProtectedRoute checks authentication
        |
        v
isLoggedIn is true
        |
        v
Dashboard is displayed
```

Imp Concept: `Navigate` performs declarative navigation. The `replace` prop replaces the current history entry so the user does not simply go back to the protected page using the browser Back button.

For real applications, authentication state should come from a reliable authentication flow, and backend APIs must independently verify permissions.

---
</details>
<!-------------------------------->

<details>
  <summary> 11. <b> Quiz: React Router </b> </summary>

<br/>

Q1. **Which component groups route definitions?**
- [ ] A. BrowserRouter
- [x] B. **Routes**
- [ ] C. Link
- [ ] D. Outlet

> ***Routes groups Route definitions and renders the matching route.***

Q2. **Which hook reads dynamic URL parameters?**
- [ ] A. `useNavigate`
- [ ] B. `useState`
- [x] C. **`useParams`**
- [ ] D. `useEffect`

> ***`useParams` reads values such as the id in `/students/:id`.***

Q3. **Which component renders nested child routes?**
- [x] A. **Outlet**
- [ ] B. Link
- [ ] C. Navigate
- [ ] D. BrowserRouter

> ***Outlet is the placeholder for the matching child route.***

Q4. **Which component highlights the active navigation route?**
- [ ] A. Link
- [ ] B. Route
- [x] C. **NavLink**
- [ ] D. Navigate

> ***NavLink exposes `isActive` so you can style the active link.***

Q5. **What does `useNavigate` do?**
- [ ] A. Creates components
- [x] B. **Navigates programmatically**
- [ ] C. Reads URL parameters
- [ ] D. Renders nested routes

> ***`useNavigate` returns a function that lets you change routes from code.***


#### Quick Recap - React Router

| Concept	      | Purpose                      |
|---------------|------------------------------|
| BrowserRouter	| Enables browser routing      |
| Routes	      | Groups route definitions     |
| Route	        | Maps URL to component        |
| Link	        | Navigates between pages      |
| NavLink	      | Navigation with active state |
| useNavigate	  | Programmatic navigation      |
| useParams	    | Reads URL parameters         |
| Outlet	      | Displays nested child routes |
| Navigate	    | Redirects to another route   |


</details>
<!-------------------------------->

---

### 15. API Integration in React using Fetch and Axios.

<details>
  <summary> Contents </summary>

So far, we've learned how to build React components, manage state, handle forms, and navigate between pages.

Now we'll learn how to connect React with a backend server and retrieve real data.

</details>



<details>
  <summary> 1. <b> What is API Integration? </b> </summary>

<br/>

> API stands for **Application Programming Interface**. <br/>
> An API **allows two applications to communicate with each other**.

For example, imagine we're building a Student Management System. <br/>
Our React frontend needs student information, but the information is stored in a backend database.

The communication flow looks like this:

<img width="452" height="426" alt="image" src="https://github.com/user-attachments/assets/4f3f7d6c-ed2d-4e79-90de-49478dc4ed23" />


**Example API response**

A backend API might return:
```json
{
  "id": 101,
  "name": "Rahul",
  "course": "Computer Science",
  "age": 22
}
```
React receives this JSON data and displays it on the screen.


---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> What is an HTTP Request? </b> </summary>

<br/>

> **HTTP is a communication protocol used between clients and servers.**

In API integration, we commonly use these HTTP methods:
| Method	 | Purpose	             | Example            |
|----------|-----------------------|--------------------|
| `GET`	   | Retrieve data	       | Get all students   |
| `POST`	 | Create data	         | Add a student      |
| `PUT`	   | Replace/update data   | Update student     |
| `PATCH`	 | Partially update data | Change student age |
| `DELETE` | Delete data	         | Remove student     |

> **`GET` retrieves information, `POST` creates resources, `PUT` generally replaces a resource, `PATCH` partially updates it, and `DELETE` removes it.**

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> What is Fetch API? </b> </summary>

<br/>

> **The Fetch API is a built-in JavaScript feature used to make HTTP requests.**

It **returns a Promise**.

Basic syntax
```js
fetch("https://api.example.com/students")
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.log(error);
  });
```
Let's understand each step:
1. `fetch()` sends the HTTP request.
2. `response` contains the server response.
3. `response.json()` reads and parses the response body as JSON.
4. `data` contains the parsed data.
5. `catch()` handles network-level errors and other rejected promises in the chain.

> Imp: Fetch does not automatically reject its Promise for HTTP errors such as 404 or 500. You should check `response.ok`.


---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Using Fetch API in React with <code>useEffect</code> </b> </summary>

<br/>

Let's create a application that fetches student-like user data from an API.

We'll use this public testing API: <br/>
`https://jsonplaceholder.typicode.com/users`

**Complete example**

``App.jsx``
```js
import { useState, useEffect } from "react";

function App() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h1>User List</h1>

      {users.map(user => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Let's understand the code step by step

**Step 1: Create state variables**
```js
const [users, setUsers] = useState([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState("");
```
We need three state variables:
- `users`: Stores API data.
- `loading`: Indicates whether data is being fetched.
- `error`: Stores an error message if something goes wrong.

**Step 2: Call API inside `useEffect`**
```js
useEffect(() => {
  fetchUsers();
}, []);
```

**Why use `useEffect`?** <br/>
Bcuz fetching data is a side effect. The empty dependency array means the effect runs after the initial mount (with an additional development setup/cleanup cycle possible in StrictMode).

**Step 3: Parse API response**
```js
const response = await fetch(url);
const data = await response.json();

setUsers(data);
```
Here, the API response is converted into JavaScript data and saved in React state.

**Step 4: Handle loading and errors**
```js
if (loading) {
  return <h2>Loading users...</h2>;
}

if (error) {
  return <h2>Error: {error}</h2>;
}
```
This ensures the user sees a meaningful message instead of a blank screen.

**Step 5: Display data using `map()`**
```js
users.map(user => (
  <div key={user.id}>
    <h3>{user.name}</h3>
    <p>{user.email}</p>
  </div>
))
```
We use `map()` to convert every user object into JSX.

---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> What is Axios? </b> </summary>

<br/>

> Axios is a popular third-party JavaScript library used to make HTTP requests.

It simplifies API communication and provides features such as automatic JSON response transformation and request/response interceptors.

**Install Axios** <br/>
Open your VS Code terminal:
```bash
npm install axios
```

**Basic Axios GET request**
```js
import axios from "axios";

async function getUsers() {
  try {
    const response = await axios.get(
      "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response.data);
  } catch (error) {
    console.log(error.message);
  }
}
```

Notice this difference:

Fetch:
```js
const response = await fetch(url);
const data = await response.json();
```

Axios:
```js
const response = await axios.get(url);
const data = response.data;
```

Axios exposes the parsed response body through `response.data`.


---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b> Fetch vs Axios </b> </summary>

<br/>

| Feature	             | Fetch	             | Axios                                |
|----------------------|---------------------|--------------------------------------|
| Installation	       | Built-in	           | Install required                     |
| JSON handling	       | Call `.json()`	     | Automatic response transformation    |
| HTTP errors	         | Check `response.ok` | Rejects non-2xx responses by default |
| Interceptors	       | Not built in	       | Supported                            |
| Request timeout	     | AbortSignal	       | Timeout configuration                |
| Request cancellation | AbortController	   | AbortSignal supported                |

Que: **Which is better, Fetch or Axios?** <br/>
Ans: There is no universal winner. Fetch is built into JavaScript and works well for many applications. <br/> 
Axios provides convenient features such as interceptors and automatic error handling for non-2xx responses.


---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> Making POST Requests in React </b> </summary>

<br/>

Suppose we want to add a new student to our backend.

A POST request sends data to the server.

**Using Fetch**
```js
async function addStudent() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users",
      {
        method: "POST",

        headers: {
          "Content-Type": "application/json"
        },

        body: JSON.stringify({
          name: "Rahul",
          email: "rahul@example.com"
        })
      }
    );

    if (!response.ok) {
      throw new Error("Failed to add student");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}
```
Let's understand important properties
- `method`: Defines the HTTP method.
- `headers`: Specifies the content type.
- `body`: Contains the request data.
- `JSON.stringify()`: Converts a JavaScript object into a JSON string.


**Using Axios**
```js
import axios from "axios";

async function addStudent() {
  try {
    const response = await axios.post(
      "https://jsonplaceholder.typicode.com/users",
      {
        name: "Rahul",
        email: "rahul@example.com"
      }
    );

    console.log(response.data);
  } catch (error) {
    console.log(error.message);
  }
}
```
Axios automatically serializes a plain JavaScript object into JSON for this request.

Note: **JSONPlaceholder is a testing API. Its POST requests simulate creation and do not permanently save data.**


---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> PUT, PATCH and DELETE Requests </b> </summary>

<br/>

These methods are used when working with existing records.

**PUT - Update a complete resource**
```js
await axios.put(
  "https://jsonplaceholder.typicode.com/users/1",
  {
    name: "Rahul Kumar",
    email: "rahul@example.com"
  }
);
```

**PATCH - Update selected fields**
```js
await axios.patch(
  "https://jsonplaceholder.typicode.com/users/1",
  {
    name: "Rahul Singh"
  }
);
```

**DELETE - Remove a resource**
```js
await axios.delete(
  "https://jsonplaceholder.typicode.com/users/1"
);
```

---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> Imp Concept - Loading, Error and Data States </b> </summary>

<br/>

In real-world applications, API integration usually needs three states:

**1. `Loading`**: Request is in progress <br/>
Example: Display "Loading users..." while waiting for the API.

**2. `Success`**: Data received successfully <br/>
Example: Display the list of users.

**3. `Error`**: Request failed <br/>
Example: Display "Unable to load users. Please try again."

<img width="652" height="271" alt="image" src="https://github.com/user-attachments/assets/f93ee755-7256-45c8-b354-7d7d68e4f890" />


Que: **Why do we use `useEffect` for API calls?** <br/>
Ans: We use `useEffect` bcuz API requests are side effects. It lets us perform the request after rendering and control when it runs through the dependency array.

Que: **Why do we use `useState` for API data?**  <br/>
Ans: We use `useState` bcuz when API data changes, React needs to re-render the component to display the updated information.

---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> Questions and Answers </b> </summary>

<br/>

Que1. **What is API integration in React?** <br/>
Ans: API integration is **the process of connecting a React frontend with a backend service to send and receive data using HTTP requests**.

Que2. **What is the Fetch API?** <br/>
Ans: Fetch is a ***built-in JavaScript API that makes HTTP requests and returns a Promise***.

Que3. **What is Axios?** <br/>
Ans: Axios is ***a third-party HTTP client library that simplifies API requests and provides features such as interceptors and automatic response transformation***.

Que4. **Why do we use `response.json()` in Fetch?** <br/>
Ans: It reads the response body and parses JSON into a JavaScript value. It returns a Promise.

Que5. **What is the difference between POST and PUT?** <br/>
Ans: POST commonly creates a resource. PUT generally replaces an existing resource.

Que6. **Why do we use `JSON.stringify()`?** <br/>
Ans: It converts a JavaScript value into a JSON string, which is commonly sent as an HTTP request body.

Que7. **What is CORS?** <br/>
Ans: ***CORS stands for `Cross-Origin Resource Sharing`***. It is a browser security mechanism that controls whether a webpage can access resources from another origin.

Que8. **What is an API interceptor in Axios?** <br/>
Ans: An interceptor allows us to run logic before a request is sent or after a response is received. It is commonly used for authentication headers and centralized error handling.

---
</details>
<!-------------------------------->

<details>
  <summary> 11. <b> Coding Practice </b> </summary>

<br/>

We'll use **React + Fetch + Axios + `useState` + `useEffect`**.

Before starting, install Axios:
```bash
npm install axios
```
Our testing API: `https://jsonplaceholder.typicode.com/users`

#### Exercise 1 - Fetch API

Fetch users from `https://jsonplaceholder.typicode.com/users` and display their name and email using `map()`.

Solution

`App.jsx`
```js
import { useState, useEffect } from "react";

function App() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        console.log(error.message);
      }
    }

    fetchUsers();
  }, []);

  return (
    <div>
      <h1>User List</h1>

      {users.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Here:

1. Create state
```js
const [users, setUsers] = useState([]);
```
Initially, users is an empty array.

2. Fetch API data
```js
const response = await fetch(url);
const data = await response.json();
```
First, we send the request. Then we convert the response into JavaScript data.

3. Update state
```js
setUsers(data);
```
React receives the updated state and renders the user list.

4. Display users
```js
users.map((user) => (
  <h3 key={user.id}>{user.name}</h3>
))
```
The `map()` method creates one JSX element for every user.

Expected Ouput:

<img width="667" height="267" alt="image" src="https://github.com/user-attachments/assets/6e88e99d-1013-4b93-ba34-84b9ff7864c7" />


---
#### Exercise 2 - Loading and Error Handling

Create a component that displays Loading..., shows API data on success, and displays an error message if the request fails.

Solution

`App.jsx`
```js
import { useState, useEffect } from "react";

function App() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Something went wrong!");
        }

        const data = await response.json();

        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) {
    return <h2>Loading...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h1>Users</h1>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default App;
```
Let's understand the three states
| State	   | Meaning	               | UI            |
|----------|-------------------------|---------------|
| loading	 | API request in progress | Loading...    |
| error	   | Request failed	         | Error message |
| users	   | Data received	         | User list     |

**Why use finally?** </br>
```js
finally {
  setLoading(false);
}
```
The `finally` block executes whether the request succeeds or fails. <br/>
This ensures the loading indicator stops in either case.

**What is the difference between `catch()` and `finally()`?**
- `catch()` handles a rejected Promise or thrown error.
- `finally()` runs after success or failure, typically for cleanup.

---
#### Exercise 3 - Axios GET Request

Install Axios, fetch users from JSONPlaceholder, and display their names, emails and phone numbers.

Solution:

```js
import { useState, useEffect } from "react";
import axios from "axios";

function App() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await axios.get(
          "https://jsonplaceholder.typicode.com/users"
        );

        setUsers(response.data);
      } catch (error) {
        console.log(error.message);
      }
    }

    fetchUsers();
  }, []);

  return (
    <div>
      <h1>User Details</h1>

      {users.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>

          <p>Email: {user.email}</p>

          <p>Phone: {user.phone}</p>

          <hr />
        </div>
      ))}
    </div>
  );
}

export default App;
```
Important difference

With Fetch:
```js
const response = await fetch(url);
const data = await response.json();
setUsers(data);
```

With Axios:
```js
const response = await axios.get(url);
setUsers(response.data);
```

Axios automatically transforms JSON response data, so you don't need to call `.json()`.

**Expected result**

<img width="713" height="263" alt="image" src="https://github.com/user-attachments/assets/079911b1-96f8-4d63-bd55-afc335fb5445" />


---
#### Exercise 4 - POST Request

Create a form with name and email inputs.  <br/>
Submit the data to JSONPlaceholder using Axios POST and display the returned response.

Solution:

`App.jsx`
```js
import { useState } from "react";
import axios from "axios";

function App() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [message, setMessage] = useState("");

  async function handleSubmit(e) {
    e.preventDefault();

    try {
      const response = await axios.post(
        "https://jsonplaceholder.typicode.com/users",
        {
          name: name,
          email: email
        }
      );

      setMessage(
        `Student added! ID: ${response.data.id}`
      );

      console.log(response.data);

    } catch (error) {
      setMessage("Failed to add student");
    }
  }

  return (
    <div>
      <h1>Add Student</h1>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          placeholder="Enter name"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
        />

        <br /><br />

        <input
          type="email"
          placeholder="Enter email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />

        <br /><br />

        <button type="submit">
          Add Student
        </button>
      </form>

      <h3>{message}</h3>
    </div>
  );
}

export default App;
```
Here:
1. Controlled inputs
```js
value={name}
onChange={(e) => setName(e.target.value)}
```
This prevents the browser's default form submission behavior.

3. Send POST request
```js
await axios.post(url, {
  name: name,
  email: email
});
```
The form data is sent to the backend API.

4. Read response
```js
response.data.id
```

JSONPlaceholder returns a simulated newly created user with an ID.

**Example output**

<img width="616" height="201" alt="image" src="https://github.com/user-attachments/assets/67985dbf-9562-426b-8655-ae65ae81f8fd" />

> Note: JSONPlaceholder simulates creation; it does not permanently store the new student.


---
#### Exercise 5 - DELETE Request

Fetch users and display a Delete button beside each user.   <br/>
When clicked, send an Axios DELETE request for that user's ID and remove that user from the displayed list after success.

CRUD means:
- Create
- Read
- Update
- Delete

Solution:
```js
import { useState, useEffect } from "react";
import axios from "axios";

function App() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await axios.get(
          "https://jsonplaceholder.typicode.com/users"
        );

        setUsers(response.data);
      } catch (error) {
        console.log(error.message);
      }
    }

    fetchUsers();
  }, []);

  async function deleteUser(id) {
    try {
      await axios.delete(
        `https://jsonplaceholder.typicode.com/users/${id}`
      );

      setUsers((previousUsers) =>
        previousUsers.filter(
          (user) => user.id !== id
        )
      );

    } catch (error) {
      console.log("Delete failed:", error.message);
    }
  }

  return (
    <div>
      <h1>User Management</h1>

      {users.map((user) => (
        <div key={user.id}>
          <span>{user.name}</span>

          {" "}

          <button onClick={() => deleteUser(user.id)}>
            Delete
          </button>
        </div>
      ))}
    </div>
  );
}

export default App;
```
Let's understand the important logic
```js
setUsers((previousUsers) =>
  previousUsers.filter(
    (user) => user.id !== id
  )
);
```
Let's understand it with an example.

Initially:
```js
[
  { id: 1, name: "Rahul" },
  { id: 2, name: "Amit" },
  { id: 3, name: "Priya" }
]
```
Suppose we delete user ID 2.

The filter condition is:
```js
user.id !== 2
```

It keeps all users except ID 2.

Result:
```js
[
  { id: 1, name: "Rahul" },
  { id: 3, name: "Priya" }
]
```
**Why use a functional state update?**
```js
setUsers((previousUsers) => ...)
```

It uses the latest state value, which is particularly useful when the next state depends on the previous state.

Imp: We update the UI only after the DELETE request succeeds. JSONPlaceholder simulates deletion, so the original server data isn't permanently changed.


---
#### Exercise 6 - Search and Filter API Data

Fetch users and add a search input.  <br/>
Filter the users by name as the user types.  <br/>
Use `useState` and `filter()`.  

Solution:
```js
import { useState, useEffect } from "react";
import axios from "axios";

function App() {
  const [users, setUsers] = useState([]);
  const [search, setSearch] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await axios.get(
          "https://jsonplaceholder.typicode.com/users"
        );

        setUsers(response.data);
      } catch (error) {
        console.log(error.message);
      }
    }

    fetchUsers();
  }, []);

  const filteredUsers = users.filter((user) =>
    user.name.toLowerCase().includes(
      search.toLowerCase()
    )
  );

  return (
    <div>
      <h1>Search Users</h1>

      <input
        type="text"
        placeholder="Search by name..."
        value={search}
        onChange={(e) => setSearch(e.target.value)}
      />

      {filteredUsers.length === 0 ? (
        <p>No users found</p>
      ) : (
        filteredUsers.map((user) => (
          <div key={user.id}>
            <h3>{user.name}</h3>
            <p>{user.email}</p>
          </div>
        ))
      )}
    </div>
  );
}

export default App;
```
Let's understand the filter logic
```js
user.name.toLowerCase().includes(
  search.toLowerCase()
)
```

Let's say the user types:
```text
rahul
```

The program:
1. Converts the user's name to lowercase.
2. Converts the search input to lowercase.
3. Checks whether the name contains the search text.
4. Returns only matching users.

**Why use `filter()` instead of `map()`?**
- `map()` transforms every array element.
- `filter()` selects only the elements that satisfy a condition.

**Example output**

<img width="895" height="247" alt="image" src="https://github.com/user-attachments/assets/c65545b9-119f-423e-bbfe-d7cc4b8f8d19" />


---
</details>
<!-------------------------------->

<details>
  <summary> 12. <b> Quiz: API Integration </b> </summary>

<br/>

Q1. **Which method is commonly used to retrieve data from an API**?
- [ ] A. POST
- [ ] B. **GET**
- [ ] C. DELETE
- [ ] D. PATCH

> ***GET is used to retrieve resources from a server.***

Q2. **What does `fetch()` return**?
- [ ] A. Array
- [ ] B. String
- [ ] C. **Promise**
- [ ] D. Boolean

> ***`fetch()` returns a Promise that resolves to a Response object.***

Q3. **How do you access the response body using Axios**?
- [ ] A. response.json()
- [ ] B. **`response.data`**
- [ ] C. response.body()
- [ ] D. response.value

> **Axios exposes the transformed response body through `response.data`.**

Q4. **Why do we use `JSON.stringify()` in a POST request**?
- [ ] A. To delete data
- [ ] B. **To convert an object into a JSON string**
- [ ] C. To fetch data
- [ ] D. To update React state

> `JSON.stringify()` serializes a JavaScript object into JSON text.

Q5. **Does Fetch reject automatically for HTTP 404 responses**?
- [ ] A. Yes, always
- [ ] B. **No, check `response.ok`**
- [ ] C. Only with POST
- [ ] D. Only with Axios

> ***Fetch resolves for HTTP error statuses; check `response.ok` and handle the error yourself***.

</details>
<!-------------------------------->

---

### 16. - React Performance Optimization, Code Splitting, Lazy Loading and Suspense.

<details>
  <summary> Contents </summary>

Imagine we're building an e-commerce application with:
- 1,000 products
- Product search
- Shopping cart
- User dashboard
- Admin panel

If our application performs unnecessary calculations, renders components repeatedly, or loads everything at once, it may become slow.

React provides several techniques to improve performance.

</details>

<details>
  <summary> 1. <b> What is Performance Optimization in React? </b> </summary>

<br/>

> Performance optimization means **improving the speed, responsiveness and efficiency of a React application**.

Common techniques include:
1. `React.memo()`
2. `useMemo()`
3. `useCallback()`
4. Lazy loading
5. Code splitting
6. Virtualization for large lists
7. Avoiding unnecessary re-renders

We have already seen `useMemo` and `useCallback`. Now we'll connect them with other optimization techniques.

---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> What is <code>React.memo()</code>? </b> </summary>

<br/>

> `React.memo()` is **a higher-order component that can prevent unnecessary re-renders of a functional component when its props have not changed.**

**Without `React.memo()`**
```js
import { useState } from "react";

function Child({ name }) {
  console.log("Child rendered");

  return <h2>Hello, {name}</h2>;
}

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <Child name="Rahul" />
    </div>
  );
}

export default App;
```
What happens?
1. Initially, App renders.
2. Child renders.
3. You click Increase.
4. App renders again because count changed.
5. Child also renders again.

But the child's `name` prop is still Rahul. </br>
So, its re-render may be unnecessary.

**With `React.memo()`**
```js
import { memo, useState } from "react";

const Child = memo(function Child({ name }) {
  console.log("Child rendered");

  return <h2>Hello, {name}</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <Child name="Rahul" />
    </div>
  );
}

export default App;
```

**Expected console output**:

Initial render:
```text
Child rendered
```
After clicking Increase several times:
```text
No additional Child rendered messages
```
Why? <br/>
Because the `name` prop has not changed, so `React.memo` can skip the child's re-render.

> Imp: `React.memo` performs a shallow comparison of props by default. If you pass a newly created object or function on every render, it may still consider that prop changed.

Also, `React.memo` does not prevent renders caused by the component's own state or consumed context changing.

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> What is <code>useMemo()</code>? </b> </summary>

<br/>

> `useMemo()` is a React Hook used to memoize the result of a calculation.

It can avoid repeating expensive calculations when dependencies haven't changed.

**Example without `useMemo`**
```js
import { useState } from "react";

function App() {
  const [number, setNumber] = useState(5);
  const [count, setCount] = useState(0);

  function calculateSquare() {
    console.log("Calculating...");
    return number * number;
  }

  const square = calculateSquare();

  return (
    <div>
      <h2>Square: {square}</h2>

      <button onClick={() => setNumber(number + 1)}>
        Change Number
      </button>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <p>Count: {count}</p>
    </div>
  );
}
```
Problem: </code>
Every time the component renders, `calculateSquare()` executes—even if only count changes.

**Example with `useMemo`**
```js
import { useState, useMemo } from "react";

function App() {
  const [number, setNumber] = useState(5);
  const [count, setCount] = useState(0);

  const square = useMemo(() => {
    console.log("Calculating...");
    return number * number;
  }, [number]);

  return (
    <div>
      <h2>Square: {square}</h2>

      <button onClick={() => setNumber(number + 1)}>
        Change Number
      </button>

      <button onClick={() => setCount(count + 1)}>
        Increase Count
      </button>

      <p>Count: {count}</p>
    </div>
  );
}

export default App;
```
How does it work? </code>
```js
useMemo(() => calculation, [dependencies]);
```
- First argument: Calculation function.
- Second argument: Dependency array.
- React recalculates when a dependency changes.
- Otherwise, React can reuse the cached result.

Example:
| Action	       | Calculation    |
|----------------|----------------|
| Initial render | Runs           |
| Increase Count | Does not rerun |
| Change Number	 | Runs again     |

---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> What is <code>useCallback()</code>? </b> </summary>

<br/>

> ***`useCallback()` memoizes a function reference.***

It is useful when passing callbacks to memoized child components.

**Example without `useCallback`**
```js
import { memo, useState } from "react";

const Child = memo(function Child({ handleClick }) {
  console.log("Child rendered");

  return (
    <button onClick={handleClick}>
      Child Button
    </button>
  );
});

function App() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Child button clicked");
  };

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <Child handleClick={handleClick} />
    </div>
  );
}

export default App;
```
Problem: </br>
Every time App renders, a new function reference is created.

`React.memo` sees that the function prop has changed and renders Child again.

**Example with `useCallback`**
```js
import {
  memo,
  useState,
  useCallback
} from "react";

const Child = memo(function Child({ handleClick }) {
  console.log("Child rendered");

  return (
    <button onClick={handleClick}>
      Child Button
    </button>
  );
});

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child button clicked");
  }, []);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <Child handleClick={handleClick} />
    </div>
  );
}

export default App;
```
Now the function reference remains stable across renders while its dependencies remain unchanged.

Imp Points:
- `useMemo()` caches a calculated value.
- `useCallback()` caches a function reference.
- `React.memo()` can skip a component re-render when its props are unchanged.

---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> What is Code Splitting? </b> </summary>

<br/>

> Code splitting means **dividing a large JavaScript application bundle into smaller chunks**.

Imagine your application contains:
- Home page
- Dashboard
- Reports
- Admin panel

If all the code is loaded together, the initial JavaScript bundle may become large.

Code splitting allows parts of the application to be loaded separately.

<img width="572" height="300" alt="image" src="https://github.com/user-attachments/assets/0c7011b6-edb3-4c33-9af7-316b4df47864" />

Benefits:
1. Reduces initial JavaScript loading.
2. Can improve initial page load.
3. Loads features on demand.
4. Helps manage large applications.

---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b> What is Lazy Loading in React? </b> </summary>

<br/>

Lazy loading means loading a component only when it is needed.

React provides `React.lazy()` for this.

Normal import
```js
import Dashboard from "./Dashboard";
```
The component is included in the application's normal static import graph.

Lazy import
```js
import { lazy } from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);
```
Now React can load the Dashboard component on demand.

However, lazy-loaded components must be rendered inside a Suspense boundary.


---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> What is Suspense? </b> </summary>

<br/>

> `Suspense` **displays a fallback UI while a lazy-loaded component is waiting to load.**

Example:

`Dashboard.jsx`
```js
function Dashboard() {
  return (
    <h1>Welcome to Dashboard</h1>
  );
}

export default Dashboard;
```

`App.jsx`
```js
import {
  lazy,
  Suspense
} from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);

function App() {
  return (
    <div>
      <h1>My Application</h1>

      <Suspense fallback={<h2>Loading...</h2>}>
        <Dashboard />
      </Suspense>
    </div>
  );
}

export default App;
```
What happens?
1. React renders the application.
2. Dashboard code is requested when React renders the lazy component.
3. While the component is loading, Suspense displays `Loading....`
4. Once the component loads, Dashboard is displayed.

<img width="967" height="292" alt="image" src="https://github.com/user-attachments/assets/1b855ac2-ff5a-46b0-abd4-d716ac814ad1" />

Imp: `Suspense` does not automatically handle every API request made using `fetch` or `Axios`. In this example, it handles the lazy component's loading. Data fetching with Suspense requires a compatible framework or supported Suspense-enabled data source.

---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> Lazy Loading with React Router </b> </summary>

<br/>

Imagine a website with Home, About and Dashboard pages.

We can lazy-load each page so that its code is loaded when needed.

```js
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import {
  lazy,
  Suspense
} from "react";

const Home = lazy(() => import("./pages/Home"));
const About = lazy(() => import("./pages/About"));
const Dashboard = lazy(() => import("./pages/Dashboard"));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<h2>Loading page...</h2>}>

        <Routes>
          <Route path="/" element={<Home />} />

          <Route path="/about" element={<About />} />

          <Route
            path="/dashboard"
            element={<Dashboard />}
          />
        </Routes>

      </Suspense>
    </BrowserRouter>
  );
}

export default App;
```

---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> What is List Virtualization? </b> </summary>

<br/>

Suppose an application displays 10,000 employee records. </br>
Rendering all 10,000 rows at once can consume significant browser resources.

List virtualization renders only the visible rows and a small buffer around them.

<img width="674" height="304" alt="image" src="https://github.com/user-attachments/assets/205f4a70-e19d-4a3d-8fc3-b2565c918ecf" />

Libraries such as `react-window` can help implement virtualization.

> **List virtualization improves performance by rendering only the visible portion of a large list instead of creating DOM elements for every item.**

---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> React Performance Optimization - Comparison </b> </summary>

<br/>

| Technique	      | Purpose                              |
|-----------------|--------------------------------------|
| `React.memo`	  | Avoid unnecessary component renders  |
| `useMemo`	      | Cache calculation results            |
| `useCallback`	  | Cache function references            |
| `React.lazy`	  | Load components on demand            |
| `Suspense`	    | Display fallback while content loads |
| Code splitting	| Divide application code into chunks  |
| Virtualization	| Render only visible list items       |

---
</details>
<!-------------------------------->

<details>
  <summary> 11. <b> Questions and Answers </b> </summary>

<br/>

Q1. What is React.memo()?

React.memo is a higher-order component that can skip re-rendering a functional component when its props are unchanged.

Q2. What is the difference between useMemo and useCallback?

useMemo caches a calculated value, whereas useCallback caches a function reference.

Q3. What is lazy loading?

Lazy loading means loading a component or resource only when it is needed rather than loading everything initially.

Q4. What is Suspense?

Suspense is a React component that displays fallback content while its children are waiting for supported code or data to load.

Q5. What is code splitting?

Code splitting divides a large JavaScript bundle into smaller chunks that can be loaded separately.

Q6. Does React.memo prevent all re-renders?

No. A component can still re-render when its own state or consumed context changes. Changed props can also trigger a render.

Q7. When should you use useMemo?

Use it when a calculation is expensive and its inputs do not change on every render.

Q8. What is list virtualization?

It is a technique for rendering only the visible items of a large list to reduce rendering and DOM overhead.

Q9. Does lazy loading always improve performance?

Not necessarily. It can reduce initial loading work, but excessive splitting can create more network requests and loading delays. Use it where it provides a meaningful benefit.

---
</details>
<!-------------------------------->

<details>
  <summary> 12. <b> Coding Practice </b> </summary>

#### Exercise 1 - `React.memo`, Prevent unnecessary child re-rendering

Create a Parent component with a count state and a Child component receiving a name prop.  <br/>
Use `React.memo` to prevent unnecessary Child renders when only count changes.

Solution:
```js
import { useState, memo } from "react";

const Child = memo(function Child({ name }) {
  console.log("Child rendered");

  return <h2>Student Name: {name}</h2>;
});

function Parent() {
  const [count, setCount] = useState(0);

  console.log("Parent rendered");

  return (
    <div>
      <h1>Counter: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <Child name="Rahul" />
    </div>
  );
}

export default Parent;
```
How it works:
1. Initially, Parent renders.
2. Child renders and displays Rahul.
3. Click Increase.
4. Parent renders again because its state changed.
5. React.memo compares the Child's previous and current props.
6. Both props contain `"Rahul"`, so Child skips re-rendering.

> **`React.memo` prevents unnecessary re-renders when a component receives the same props.**

---
#### Exercise 2 - `useMemo`, Cache expensive calculations

Create two state variables: number and count.  <br/>
Calculate the square of number using useMemo.  <br/>
Verify that increasing count does not repeat the calculation.

Solution:
```js
import { useState, useMemo } from "react";

function App() {
  const [number, setNumber] = useState(5);
  const [count, setCount] = useState(0);

  const square = useMemo(() => {
    console.log("Calculating square...");

    return number * number;
  }, [number]);

  return (
    <div>
      <h2>Number: {number}</h2>
      <h2>Square: {square}</h2>

      <button onClick={() => setNumber(number + 1)}>
        Change Number
      </button>

      <h2>Counter: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Counter
      </button>
    </div>
  );
}

export default App;
```
How it works:
- Initially, number = 5, square = 25.
- Click Increase Counter: only count changes; square calculation is reused.
- Click Change Number: number becomes 6; square recalculates to 36.

Expected console output:
```text
Calculating square...
```
This appears initially and again whenever `number` changes.

> **`useMemo` caches a calculated value and recalculates it when its dependencies change.**

---
#### Exercise 3 - `useCallback`, Prevent unnecessary function recreation

Create a memoized Child component receiving a button click function.  <br/>
Use `useCallback` in the Parent to keep the function reference stable.

Problem: Pass a function from Parent to a memoized Child. Prevent the Child from re-rendering when an unrelated counter changes.

Solution:
```js
import { useState, useCallback, memo } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Me
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    alert("Hello from Child!");
  }, []);

  return (
    <div>
      <h2>Counter: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase Counter
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}

export default Parent;
```
How it works:
- `useCallback` preserves the function reference between renders.
- `React.memo` compares the Child's props.
- The `onClick` reference remains the same.
- Therefore, changing the Parent counter does not require Child to re-render.

Important difference:
| Hook	        | What it caches     |
|---------------|--------------------|
| `useMemo`	    | Calculated value   |
| `useCallback`	| Function reference |



---
#### Exercise 4 - `React.lazy` and `Suspense` - Lazy loading components

Create a Dashboard component and lazy-load it using `React.lazy`.  <br/>
Display 'Loading Dashboard...' using Suspense while it loads.

Problem: Load the Dashboard component only when it is needed.

Step 1: Create `Dashboard.jsx`
```js
function Dashboard() {
  return (
    <div>
      <h1>Welcome to Dashboard!</h1>
      <p>This component was loaded lazily.</p>
    </div>
  );
}

export default Dashboard;
```
Step 2: Create `App.jsx`
```js
import { lazy, Suspense, useState } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  const [showDashboard, setShowDashboard] = useState(false);

  return (
    <div>
      <h1>My React Application</h1>

      <button onClick={() => setShowDashboard(true)}>
        Open Dashboard
      </button>

      {showDashboard && (
        <Suspense fallback={<h2>Loading Dashboard...</h2>}>
          <Dashboard />
        </Suspense>
      )}
    </div>
  );
}

export default App;
```
How it works:
1. Dashboard is not loaded as part of the initial component rendering.
2. Click Open Dashboard.
3. React starts loading the Dashboard module.
4. Suspense displays `Loading Dashboard...` while it loads.
5. Once loaded, Dashboard appears.

Main Points
- `React.lazy()` loads a component dynamically.
- `Suspense` displays fallback UI while the lazy component is loading.
- Lazy loading helps reduce the initial JavaScript bundle size.


---
#### Exercise 5 - React Router Lazy Loading

Create Home, About and Dashboard pages.  <br/>
Configure React Router and lazy-load all three pages with Suspense.

Problem: Lazy-load Home, About, and Dashboard pages using React Router.

**Step 1: Create three components**

`Home.jsx`
```js
export default function Home() {
  return <h1>Home Page</h1>;
}
```

`About.jsx`
```js
export default function About() {
  return <h1>About Page</h1>;
}
```

`Dashboard.jsx`
```js
export default function Dashboard() {
  return <h1>Dashboard Page</h1>;
}
```

**Step 2: Create `App.jsx`**

```js
import { lazy, Suspense } from "react";
import {
  BrowserRouter,
  Routes,
  Route,
  Link
} from "react-router";

const Home = lazy(() => import("./Home"));
const About = lazy(() => import("./About"));
const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> |
        <Link to="/about">About</Link> |
        <Link to="/dashboard">Dashboard</Link>
      </nav>

      <Suspense fallback={<h2>Loading Page...</h2>}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/dashboard" element={<Dashboard />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}

export default App;
```
How it works:
- Each page is loaded when its route is visited.
- React Router handles navigation.
- React.lazy loads the page module.
- Suspense displays the loading message.

> Imp: This example uses the modern `react-router` package. If your project uses a React Router version or tutorial based on `react-router-dom`, use the corresponding imports from that package.


---
#### Exercise 6 - Large List Optimization

Create an employee list containing 1,000 records.  <br/>
Explore how list virtualization can render only visible items using a suitable virtualization library.

Problem: You have 1,000 employee records. Rendering all records at once can affect performance.

One solution is list virtualization.

Instead of rendering all 1,000 employees, virtualization renders only the visible items and a small buffer.

Install:
```bash
npm install react-window
```

Example using the `react-window` v1 API:
```js
import { FixedSizeList } from "react-window";

const employees = Array.from(
  { length: 1000 },
  (_, index) => ({
    id: index + 1,
    name: `Employee ${index + 1}`
  })
);

function EmployeeRow({ index, style }) {
  const employee = employees[index];

  return (
    <div style={style}>
      {employee.id} - {employee.name}
    </div>
  );
}

function App() {
  return (
    <div>
      <h1>Employee List</h1>

      <FixedSizeList
        height={400}
        width={400}
        itemCount={employees.length}
        itemSize={35}
      >
        {EmployeeRow}
      </FixedSizeList>
    </div>
  );
}

export default App;
```
How it works:
- `height={400}` defines the visible list height.
- `itemCount` tells the list how many employees exist.
- `itemSize={35}` sets each row's height.
- `EmployeeRow` renders the employee at the requested index.
- Only visible rows need to be mounted.


> List virtualization improves performance when displaying large datasets by rendering only the visible portion of a list.
  
---
</details>
<!-------------------------------->

<details>
  <summary> 13. <b> Quiz: React Performance  </b> </summary>

<br/>

Q1. **Which tool can prevent unnecessary child component renders when props are unchanged?**
- [ ] A. `useEffect`
- [x] B. **`React.memo`**
- [ ] C. `useState`
- [ ] D. `useParams`

> ***`React.memo` can skip rendering when the component's props are unchanged.***

Q2. **Which Hook memoizes a calculated value?**
- [ ] A. `useCallback`
- [ ] B. `useEffect`
- [x] C. **`useMemo`**
- [ ] D. `useRef`

> ***`useMemo` caches the result of a calculation.***

Q3. **Which Hook memoizes a function reference?**
- [ ] A. `useMemo`
- [x] B. **`useCallback`**
- [ ] C. `useState`
- [ ] D. `useContext`

> ***`useCallback` caches a function reference between renders.***

Q4. **Which React feature displays fallback content while a lazy component loads?**
- [ ] A. `React.memo`
- [ ] B. `useReducer`
- [x] C. **`Suspense`**
- [ ] D. `Outlet`

> ***`Suspense` displays fallback content until its supported children are ready.***

Q5. **What is the main purpose of code splitting?**
- [ ] A. Increase bundle size
- [x] B. **Divide code into smaller chunks**
- [ ] C. Remove React components
- [ ] D. Replace useState

> ***Code splitting creates smaller chunks that can be loaded separately.***

**Quick Recap**

Que: What does `React.memo` do?	  <br/>
Ans: Memoizes a component based on its props.

Que: What does `useMemo` cache?   <br/>
Ans: A calculated value.

Que: What does `useCallback` cache?   <br/>
Ans: A function reference.

Que: What is `React.lazy`?	  <br/>
Ans: Dynamically loads a component.

Que: What is `Suspense`?	  <br/>
Ans: Displays fallback UI while supported content loads.

Que: What is list virtualization?	  <br/>
Ans: Renders only visible list items.


</details>
<!-------------------------------->

---

### 17.  React Project Structure, Environment Variables, Build and Deployment.

<details>
  <summary> Contents </summary>

As a Full Stack Developer companies expect you to understand how to organize, configure, build, and deploy a React application not just write components.

So, knowing how to prepare a React application for production is important.

</details>

<details>
  <summary> 1. <b> Organizing a React project </b> </summary>

<br/>

When we create a React application using Vite, the initial structure looks like this:

```text
my-react-app/
│
├── node_modules/
├── public/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   ├── context/
│   ├── utils/
│   │
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
│
├── .env
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

Let's understand the important folders.
| Folder	      | Purpose	                 | Example        |
|---------------|--------------------------|----------------|
| `components/` | Reusable UI components	 | Navbar, Button |
| `pages/`	    | Full application pages	 | Home, Login    |
| `assets/`	    | Images, fonts, icons	   | logo.png       |
| `hooks/`	    | Custom React Hooks	     | useFetch       |
| `services/`	  | API communication	       | userService.js |
| `context/`	  | Shared application state | AuthContext    |
| `utils/` 	    | Helper functions	       | formatDate.js  |

**Why do we organize projects this way?** <br/>
Imagine you're developing an e-commerce application.

Without proper organization, all your components, API calls, and helper functions might be placed inside one large file.

This makes the application difficult to maintain.

With proper organization:
- Components can be reused.
- API logic stays separate from UI logic.
- Bugs are easier to identify.
- Multiple developers can work on different parts.

**Example: Creating reusable components**

`src/components/Navbar.jsx`
```js
function Navbar() {
  return (
    <nav>
      <h2>My Shopping App</h2>
    </nav>
  );
}

export default Navbar;
```

`src/pages/Home.jsx`
```js
import Navbar from "../components/Navbar";

function Home() {
  return (
    <div>
      <Navbar />
      <h1>Welcome to Home Page</h1>
    </div>
  );
}

export default Home;
```

`src/App.jsx`
```js
import Home from "./pages/Home";

function App() {
  return <Home />;
}

export default App;
```

Remember: A folder structure is a convention, not a strict React requirement. We can organize files according to our application's size and needs.


---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> What are Environment Variables? </b> </summary>

<br/>

Environment variables are configuration values that can change depending on the environment in which your application runs.

For example:
- Development environment: local backend API.
- Production environment: deployed backend API.

Suppose your development API is:
```text
http://localhost:5000/api
```

And your production API is:
```text
https://api.myapp.com/api
```

Instead of hardcoding the URL throughout our application, we can use an environment variable.


**Environment variables in Vite**

Vite uses environment files such as:
| File	             | Purpose                                             |
|--------------------|-----------------------------------------------------|
| `.env`	           | Available in all environments                       |
| `.env.development` | Development-specific configuration                  |
| `.env.production`	 | Production-specific configuration                   |
| `.env.local`	     | Local configuration, generally not committed to Git |

Create a `.env` file in your project root:
```env
VITE_API_URL=http://localhost:5000/api
```
Impo: Vite only exposes environment variables prefixed with `VITE_` to frontend code by default.


**Access environment variables**

We can access them using:
```js
const apiUrl = import.meta.env.VITE_API_URL;

console.log(apiUrl);
```
Syntax:
```js
import.meta.env
```
It is different from Node.js:
```js
process.env
```


**Development and production configuration**

`.env.development`
```env
VITE_API_URL=http://localhost:5000/api
```

`.env.production`
```env
VITE_API_URL=https://api.myapp.com/api
```

Now, when we run:
```bash
npm run dev
```

Vite uses development configuration.

When we run:
```bash
npm run build
```

**Vite uses production configuration by default.**

> **Important security rule**  <br/>
> Never store passwords, database credentials, private API keys, or secret tokens in frontend environment variables.
> <br/> Anything exposed through VITE_ can become visible to users in the browser's built JavaScript. <br/>
> Keep private credentials on your backend.

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> Using Environment Variables with Axios </b> </summary>

<br/>

In real-world projects, we usually avoid writing the API URL repeatedly.

Instead, we create a reusable Axios instance.

First, install Axios:
```bash
npm install axios
```

Create: `src/services/api.js`

```js
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000
});

export default api;
```

Now create: `src/services/userService.js`

```js
import api from "./api";

export const getUsers = async () => {
  const response = await api.get("/users");

  return response.data;
};
```
Use this service inside our component: `src/pages/Users.jsx`
```js
import { useEffect, useState } from "react";
import { getUsers } from "../services/userService";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const data = await getUsers();
        setUsers(data);
      } catch (error) {
        console.error("Error fetching users:", error);
      }
    }

    fetchUsers();
  }, []);

  return (
    <div>
      <h1>Users</h1>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```

**Why is this approach useful?**
1. API configuration is centralized.
2. We can change the API URL without editing every component.
3. API logic is separated from UI logic.
4. We can reuse API functions across multiple pages.



---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Development Build vs Production Build </b> </summary>

<br/>

When developing an application, we use the development server.

```bash
npm run dev
```

But we should not deploy our development environment directly to users. <br/>
Instead, we create a production build.

**What is a production build?** <br/>
A production build prepares your application for deployment.

It generally includes:
- Bundling JavaScript and CSS.
- Minification of code.
- Asset optimization.
- Generating production-ready files.
- Splitting code into chunks where appropriate.


**Create a production build**

Run:
```bash
npm run build
```

Vite generates a `dist/` directory.

Example:
```text
my-react-app/
│
├── src/
├── public/
├── dist/
│   ├── assets/
│   │   ├── index-abc123.js
│   │   └── index-xyz456.css
│   │
│   └── index.html
│
├── package.json
└── vite.config.js
```
The `dist` folder contains the files you deploy.


**Preview the production build**

Run:
```bash
npm run preview
```
This starts a local server to preview your production build.

**Remember these three commands:**

| Command	          | Purpose                          |
|-------------------|----------------------------------|
| `npm run dev`	    | Start development server         |
| `npm run build`	  | Generate production files        |
| `npm run preview` | Preview production build locally |

> The `dist` directory is Vite's default production output directory. It is not the same as our development source folder.


---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> What is Deployment? </b> </summary>

<br/>

> **Deployment means making your application available to users over the internet.**

For example, during development, we access our React application through:
```text
http://localhost:5173
```

After deployment, users might access it through:
```bash
https://my-react-app.vercel.app
```


**Popular deployment platforms**

| 1. Vercel |
| :----: |
| <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/d5609d5e-4312-48cc-a20c-684f60aaade5" /> |
| Popular for React, Next.js and frontend deployments.      |
| [Vercel website](https://vercel.com/) |

| 2. Netlify |
| :--------: |
| <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/ae28b6bd-6a57-4d98-a429-b3e4545568b3" /> |
| Supports static sites and frontend deployment workflows.   |
| [Netlify website](https://www.netlify.com/) |



| 3. GitHub Pages |
| :-------------: |
| <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/fb62276f-c4d7-4481-b7f3-fed7173b2188" /> |
| Can host static websites and React production builds.    |
| [GitHub Pages website](https://pages.github.com/) |


**Typical deployment workflow**
1. Develop your React application in VS Code.
2. Test your application locally.
3. Push the project to GitHub.
4. Connect your GitHub repository to a hosting platform.
5. Configure environment variables in the hosting platform.
6. Set the build command to `npm run build`.
7. Set the output directory to `dist`.
8. Deploy and test the live application.

**Imp: React Router and 404 errors**

Suppose our application has these routes:
```text
/
 /about
 /dashboard
```
We navigate to:
```text
https://myapp.com/dashboard
```
It works when navigating inside React. <br/>
But when you refresh the browser, you might receive a 404 error.

**Why?** <br/>
Because the hosting server may look for an actual /dashboard file or directory instead of serving your React application's `index.html`.

Solution: Configure the hosting platform to rewrite application routes to `index.html` (history fallback).

For example, with Netlify, create: `public/_redirects`
```text
/* /index.html 200
```
This tells Netlify to serve the React entry page for application routes, allowing React Router to handle navigation.

---
</details>
<!-------------------------------->


<details>
  <summary> 6. <b>  Build and Deployment: Example </b> </summary>

<br/>

Suppose we have finished a React project.

Our deployment checklist should look like this:
- [x] 1. Check that the application runs locally.
- [x] 2. Test all routes and forms.
- [x] 3. Configure production API URL.
- [x] 4. Remove unnecessary debugging logs.
- [x] 5. Check that no secrets are exposed.
- [x] 6. Run `npm run build`.
- [x] 7. Fix any build errors.
- [x] 8. Test using `npm run preview`.
- [x] 9. Push code to GitHub.
- [x] 10. Configure hosting settings and environment variables.
- [x] 11. Deploy and test the live URL.

---
</details>
<!-------------------------------->


<details>
  <summary> 7. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is a good folder structure for a React project?** </br>
Ans: A good folder structure separates components, pages, hooks, services, assets, context, and utility functions. This improves maintainability, reusability, and readability.

Q2. **What are environment variables?** </br>
Ans: Environment variables are configuration values used to customize an application for different environments, such as development and production.

Q3. **How do you access environment variables in Vite?** </br>
Ans: Using:
```js
import.meta.env.VITE_API_URL
```

Q4. **Why do Vite environment variables need the `VITE_` prefix?** </br>
Ans: Vite exposes only variables with the configured public prefix (default `VITE_`) to frontend code. This helps control which environment variables become available in the browser.

Q5. What is the **difference between development and production builds?** </br>
Ans: Development builds support development workflows such as fast refresh and debugging. Production builds are optimized and generated for deployment.

Q6. **What is the purpose of the `dist` folder?** </br>
Ans: It contains the production-ready output generated by Vite's build process.

Q7. **What is deployment?** </br>
Ans: Deployment is the process of publishing an application to a hosting environment so users can access it.

Q8. **Why does refreshing a React Router page sometimes return 404?** </br>
Ans: The server does not automatically recognize client-side routes. A rewrite or history fallback configuration is needed to serve `index.html`.

---
</details>
<!-------------------------------->


<details>
  <summary> 8. <b> Coding Practice </b> </summary>


#### Exercise 1 - Project Structure

Create a React project structure containing:
- `components/Navbar.jsx`
- `pages/Home.jsx`
- `pages/About.jsx`
- `services/api.js`
- `utils/formatDate.js`

Import Navbar into Home and Home into App.

Solution: Organize a React project

**Step 1: Create the folder structure**
```text
src/
│
├── components/
│   └── Navbar.jsx
│
├── pages/
│   ├── Home.jsx
│   └── About.jsx
│
├── services/
│   └── api.js
│
├── utils/
│   └── formatDate.js
│
├── App.jsx
└── main.jsx
```

**Step 2: Create `Navbar.jsx`**

`src/components/Navbar.jsx`
```jsx
function Navbar() {
  return (
    <nav>
      <h2>My React Application</h2>

      <ul>
        <li>Home</li>
        <li>About</li>
      </ul>
    </nav>
  );
}

export default Navbar;
```
Here: Navbar is a reusable component. We can import it into multiple pages.

**Step 3: Create `Home.jsx`**

`src/pages/Home.jsx`
```jsx
import Navbar from "../components/Navbar";

function Home() {
  return (
    <div>
      <Navbar />

      <h1>Welcome to Home Page</h1>
      <p>Learning React Project Structure.</p>
    </div>
  );
}

export default Home;
```

**Step 4: Create `About.jsx`**

`src/pages/About.jsx`
```jsx
function About() {
  return (
    <div>
      <h1>About Us</h1>
      <p>This is our React application.</p>
    </div>
  );
}

export default About;
```

**Step 5: Import Home into `App.jsx`**

`src/App.jsx`
```jsx
import Home from "./pages/Home";

function App() {
  return (
    <div>
      <Home />
    </div>
  );
}

export default App;
```

**Expected browser output**:

<img width="680" height="147" alt="image" src="https://github.com/user-attachments/assets/73f90301-c775-45dc-a6bd-3272e09ae840" />

What did we learn?
- `components/` stores reusable UI components.
- `pages/` stores complete pages.
- `services/` stores API-related logic.
- `utils/` stores helper functions.

---
#### Exercise 2 - Environment Variables in Vite

Create a `.env` file containing:
```env
VITE_API_URL=https://api.example.com
```
Read the URL using `import.meta.env` and display it in your browser.

Task: Creating a `.env` file and access its value inside React.

**Step 1: Create `.env`** <br/>
Place this file in your project root, alongside `package.json`.
```env
VITE_API_URL=https://api.example.com
```

**Step 2: Access the environment variable** <br/>
`src/App.jsx`
```jsx
function App() {
  const apiUrl = import.meta.env.VITE_API_URL;

  return (
    <div>
      <h1>Environment Variables</h1>

      <p>API URL: {apiUrl}</p>
    </div>
  );
}

export default App;
```
Expected browser output:
```text
Environment Variables

API URL: https://api.example.com
```

**Step 3: Development and production environments** <br/>
`.env.development`
```env
VITE_API_URL=http://localhost:5000/api
```

`.env.production`
```env
VITE_API_URL=https://api.example.com/api
```
Vite loads the appropriate file for the selected mode.

Imp: Restart the development server after changing environment files.

> **Security tip** <br/>
Never put database passwords, private API keys, or secret credentials in `VITE_` variables. Frontend environment values are exposed in the browser bundle.

---
#### Exercise 3 - Axios Configuration

Create a reusable Axios instance using the environment variable as its `baseURL`. <br/>
Then create a `getUsers()` function to fetch users from `/users`.


**Step 1: Install Axios**

Open your VS Code terminal:
```bash
npm install axios
```

**Step 2: Create `api.js`**

`src/services/api.js`
```js
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000
});

export default api;
```
Here:
- `axios.create()` creates a reusable Axios instance.
- `baseURL` defines the common API URL.
- `timeout: 10000` means a request can time out after 10 seconds.

**Step 3: Create `userService.js`**

`src/services/userService.js`
```js
import api from "./api";

export const getUsers = async () => {
  const response = await api.get("/users");

  return response.data;
};
```
We use `api.get("/users")` rather than repeating the entire API URL.

**Step 4: Use it inside `Users.jsx`**

`src/pages/Users.jsx`
```jsx
import { useEffect, useState } from "react";
import { getUsers } from "../services/userService";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        const data = await getUsers();

        setUsers(data);
      } catch (err) {
        setError("Unable to fetch users.");
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>{error}</h2>;
  }

  return (
    <div>
      <h1>Users List</h1>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```

**Step 5: Display Users in `App.jsx`**

```jsx
import Users from "./pages/Users";

function App() {
  return <Users />;
}

export default App;
```

**Execution flow**:

<img width="232" height="260" alt="image" src="https://github.com/user-attachments/assets/cd870544-5180-4914-8b33-3856ee966f10" />

This is a common pattern in professional React applications.


---
#### Exercise 4 - Production Build

Explain and execute the following commands:
```bash
npm run dev
npm run build
npm run preview
```
Identify what each command does and what the `dist` folder contains.

**Step 1: Start the development server**

```bash
npm run dev
```

What happens?
- Vite starts its development server.
- You can access your application in the browser.
- Changes are reflected using Hot Module Replacement (HMR).

Typical URL:
```text
http://localhost:5173
```

**Step 2: Generate a production build**

```bash
npm run build
```

Vite generates a `dist` folder.

Example:
```text
dist/
│
├── assets/
│   ├── index-abc123.js
│   └── index-xyz456.css
│
└── index.html
```

What happens during the build?
1. React application source files are processed.
2. JavaScript and CSS are bundled and optimized.
3. Assets are prepared for production.
4. Production files are generated inside `dist/`.

**Step 3: Preview the production build**

```bash
npm run preview
```
This lets you test the production build locally before deployment.

#### Points to remember:

| Command	          | Purpose                          |
|-------------------|----------------------------------|
| `npm run dev`	    | Develop the application          |
| `npm run build`	  | Generate production files        |
| `npm run preview`	| Preview production files locally |

**Practical exercise in VS Code**

Run these commands one by one:
```bash
npm run dev
```
Stop the server using `Ctrl + C`. <br/>
Then:
```bash
npm run build
```
Finally:
```bash
npm run preview
```
Open the preview URL shown in your terminal.


---
#### Exercise 5 - Deployment

Assume you have completed a React project. <br/>
Explain how you would deploy it using Vercel or Netlify, including the build command, output directory, and production API URL.

Task: Deploying our completed React application.

Let's understand the Vercel deployment workflow.

<img width="642" height="357" alt="image" src="https://github.com/user-attachments/assets/e6cc739b-c1bc-45d6-aff7-5d0e1f62c866" />

**Step 1: Prepare your project**

Before deployment, execute:
```bash
npm run build
```
Ensure there are no build errors.

**Step 2: Push your project to GitHub**

Create a GitHub repository and push your project. <br/>
Commands:
```bash
git init
git add .
git commit -m "Initial React project"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```
Replace the repository URL with your actual GitHub repository URL.

**Step 3: Open Vercel**

Visit [Vercel](https://vercel.com/)
1. Sign in.
2. Select Add New Project.
3. Import your GitHub repository.
4. Select your React project.

**Step 4: Configure build settings**

| Typical Vite deployment settings |
| :------------------------------: |
| Framework preset <br/> Vite             |
| Build command <br/> ```npm run build``` |
| Output directory <br/> `dist`           |
| Install command ```npm install```       |

**Step 5: Configure environment variables**

In Vercel project settings, add:
| Key	           | Value                         |
|----------------|-------------------------------|
| `VITE_API_URL` | `https://api.example.com/api` |

Save the configuration and redeploy.

Remember: frontend environment variables are public. Never put private credentials here.

**Step 6: Deployment completed**

Vercel provides a public URL, for example:
```text
https://my-react-app.vercel.app
```
Users can now access our application.

**What about Netlify?** <br/>
The workflow is similar:
- Connect your GitHub repository.
- Set build command to `npm run build`.
- Set publish directory to `dist`.
- Configure environment variables.
- Deploy.

[Netlify deployment documentation](https://docs.netlify.com/)

---
#### Exercise 6 - Debugging a Deployment Problem

Your React application works on the home page, but refreshing /dashboard returns a 404 error.

Explain why this happens and how you would fix it.

**Fix React Router 404 on page refresh**

**Problem**: <br/>
Our application works when navigating from Home to Dashboard, but refreshing this URL causes a 404:
```text
https://myapp.com/dashboard
```

**Why does this happen?** <br/>
Suppose your React application has the following routes:
```js
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
  <Route path="/dashboard" element={<Dashboard />} />
</Routes>
```
When we navigate from Home to Dashboard using React Router, React handles the navigation in the browser. <br/>
However, when we refresh /dashboard, the browser sends a new request to the hosting server. <br/>
The server might search for a physical /dashboard file or directory. <br/>
It cannot find one, so it returns 404.


Solution: **Configure a fallback to `index.html`**

For Netlify, create a file named `_redirects` inside our `public` folder.

Project structure:
```text
my-react-app/
│
├── public/
│   └── _redirects
│
├── src/
├── package.json
└── vite.config.js
```
Inside `public/_redirects`, write:
```text
/* /index.html 200
```
What does this do?
- Any unmatched URL is rewritten to `index.html`.
- React loads normally.
- React Router identifies the requested route.
- The correct component is displayed.


For Vercel, you can instead create `vercel.json` in our project root:
```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

Expected result:
| Action	                 | Result         |
|--------------------------|----------------|
| Open `/`	               | Home page      |
| Navigate to `/dashboard` | Dashboard page |
| Refresh `/dashboard`	   | Dashboard page |
| Open `/about` directly	 | About page     |

> For a Single Page Application using React Router, configure server-side fallback or rewrite rules so that client-side routes resolve to index.html.


---
</details>
<!-------------------------------->


<details>
  <summary> 9. <b> Quiz: Project Structure, Environment and Deployment </b> </summary>

<br/>


Q1. **Which folder generally contains reusable React components?**
- [ ] A. pages
- [x] B. **components**
- [ ] C. services
- [ ] D. utils

> ***The components folder contains reusable UI elements.***

Q2. **How do you access a Vite environment variable in React?**
- [ ] A. `process.env.API_URL`
- [x] B. **`import.meta.env.VITE_API_URL`**
- [ ] C. `window.env.API_URL`
- [ ] D. `React.env.API_URL`

> ***Vite exposes configured client-side variables through `import.meta.env.`***

Q3. **Which prefix is required by default for Vite client-side environment variables?**
- [ ] A. `REACT_`
- [ ] B. `NODE_`
- [x] C. **`VITE_`**
- [ ] D. `APP_`

> ***`VITE_` is the default public environment-variable prefix.***

Q4. **Which command generates a production build in Vite?**
- [ ] A. `npm run dev`
- [ ] B. `npm run start`
- [x] C. **`npm run build`**
- [ ] D. `npm run install`

> ***`npm run build` invokes Vite's production build.***

Q5. **Which folder is generated by Vite's default build?**
- [ ] A. build
- [x] B. **`dist`**
- [ ] C. output
- [ ] D. release

> ***Vite outputs production files into `dist` by default.***

Q6. **Which command previews a Vite production build locally?**
- [x] A. **`npm run preview`**
- [ ] B. `npm run dev`
- [ ] C. `npm run test`
- [ ] D. `npm run serve`

> ***`npm run preview` serves the built output locally.***

Q7. **Should private database passwords be stored in `VITE_` variables?**
- [ ] A. Yes
- [x] B. **No**
- [ ] C. Only in production
- [ ] D. Only in development

> ***Frontend variables are visible to users. Keep secrets on the backend.***

Q8. **What is the purpose of a services folder?**
- [ ] A. Store images
- [x] B. Store API communication logic
- [ ] C. Store page CSS only
- [ ] D. Store HTML files

> ***Services commonly centralize API requests and related logic.***

Q9. **Why can refreshing a nested React Router URL produce a 404?**
- [ ] A. React cannot render pages
- [x] B. **The server lacks a fallback for client-side routes**
- [ ] C. CSS is missing
- [ ] D. useState failed

> ***Configure the host to rewrite client-side routes to `index.html`.***

Q10. **What is the purpose of deployment?**
- [ ] A. Writing JSX
- [ ] B. Creating components
- [x] C. **Publishing the application for users**
- [ ] D. Installing Node.js

> ***Deployment publishes your application to a hosting environment.***

Quick Recap

| Concept	              | Important point                                            |
|-----------------------|------------------------------------------------------------|
| Project structure	    | Separates components, pages, services, hooks and utilities |
| Environment variables	| Store environment-specific configuration                   |
| Vite prefix	          | `VITE_`                                                    |
| Access variable	      | `import.meta.env`                                          |
| Axios instance	      | Centralizes API configuration                              |
| Development command	  | `npm run dev`                                              |
| Production command	  | `npm run build`                                            |
| Preview command	      | `npm run preview`                                          |
| Build output	        | `dist/`                                                    |
| Deployment	          | Publishes the application online                           |
| SPA routing	          | Requires server fallback configuration                     |



</details>
<!-------------------------------->

---

### 18. State Management with Redux Toolkit.

<details>
  <summary> Contents </summary>

We'll cover Redux, Store, Actions, Reducers, `useSelector`, `useDispatch`, Redux Toolkit, and API integration using `createAsyncThunk`

This is an important for Full Stack Developer, especially when working with medium-sized and large React applications.

So far, we've learned:
- `useState` for component-level state.
- `useContext` for sharing state across components.
- `useReducer` for managing more complex state logic.

Now we'll learn Redux Toolkit, a popular solution for managing global application state.


</details>

<details>
  <summary> 1. <b> What is State Management? </b> </summary>

<br/>

First, let's understand the problem.

Imagine we're building an e-commerce application.

Our application has:
- Navbar
- Product List
- Product Details
- Shopping Cart
- Checkout Page
- User Profile
- 
Suppose a user adds a product to the cart.

The cart information needs to be available in multiple components.

<img width="712" height="407" alt="image" src="https://github.com/user-attachments/assets/8399d6f0-3ea2-4b46-aec4-61fa389c7b1a" />

Without centralized state management, we might pass data through multiple components using props. <br/>
This is called prop drilling.

**What is prop drilling?** <br/>
Prop drilling means **passing data from a parent component through intermediate components to reach a deeply nested child.**

Example:
```js
function App() {
  const [user, setUser] = useState("Rahul");

  return <Dashboard user={user} />;
}

function Dashboard({ user }) {
  return <Profile user={user} />;
}

function Profile({ user }) {
  return <h2>Welcome, {user}</h2>;
}
```
Here, Dashboard doesn't actually need the user data. It only passes it to Profile. <br/>
This can become difficult to maintain in large applications.

Solution: **Use centralized state management such as Redux Toolkit.**


---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> What is Redux? </b> </summary>

<br/>

Redux is a state management library that provides a centralized store for application state.

Instead of passing data through multiple components, components can access shared state from a common store.

**Important Redux concepts**
| Concept	 | Meaning                                       |
|----------|-----------------------------------------------|
| Store	   | Holds the global application state            |
| Action	 | Describes what happened                       |
| Reducer	 | Determines how state changes                  |
| Dispatch | Sends an action to the store                  |
| Selector | Reads data from the store                     |
| Slice	   | Groups state, reducers, and generated actions |

**Redux data flow**

<img width="481" height="287" alt="image" src="https://github.com/user-attachments/assets/ffed55cd-bbd3-489d-99be-195dd768e1ec" />

Let's understand the flow:
1. User clicks a button.
2. Component dispatches an action.
3. Redux processes that action using a reducer.
4. Store updates its state.
5. Components subscribed to changed state receive updates and re-render.

> Imp: **Redux follows a predictable, one-way data flow.**

---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b> What is Redux Toolkit? </b> </summary>

<br/>

> Redux Toolkit (RTK) **is the official recommended way to write Redux logic.**

Traditional Redux often required a lot of repetitive code, such as manually defining action types, action creators, and reducers.

Redux Toolkit simplifies this.

It provides:
- `configureStore()`
- `createSlice()`
- `createAsyncThunk()`
- Built-in Redux DevTools integration.
- Immer integration for writing simpler immutable updates.

> **Redux Toolkit is the recommended modern approach for writing Redux applications.**

---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b> Install Redux Toolkit in React </b> </summary>

<br/>

Open VS Code terminal.

Run:
```bash
npm install @reduxjs/toolkit react-redux
```

What are these packages?
- `@reduxjs/toolkit`: Provides Redux Toolkit functionality.
- `react-redux`: Connects Redux with React components.

---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b> Create First Redux Application - Counter Example </b> </summary>

<br/>

Let's create a simple counter using Redux Toolkit.

**Step 1: Create the folder structure**

```text
src/
│
├── app/
│   └── store.js
│
├── features/
│   └── counter/
│       └── counterSlice.js
│
├── App.jsx
└── main.jsx
```

**Step 2: Create a Redux Slice**

File: `src/features/counter/counterSlice.js`
```js
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  count: 0
};

const counterSlice = createSlice({
  name: "counter",

  initialState,

  reducers: {
    increment: (state) => {
      state.count += 1;
    },

    decrement: (state) => {
      state.count -= 1;
    },

    reset: (state) => {
      state.count = 0;
    }
  }
});

export const { increment, decrement, reset } =
  counterSlice.actions;

export default counterSlice.reducer;
```
Let's understand this code.

`createSlice()`

Creates a slice containing:
- Slice name.
- Initial state.
- Reducer functions.
- Automatically generated action creators.

`initialState`
```js
const initialState = {
  count: 0
};
```
This is the initial value of our counter.

`reducers`
```js
increment: (state) => {
  state.count += 1;
}
```
This defines how the counter changes when the increment action is dispatched.

We might wonder: Why are we directly modifying `state.count`? <br/>
Redux Toolkit uses Immer internally to convert these draft-style mutations into safe immutable updates.

**Step 3: Create the Redux Store**

File: `src/app/store.js`
```js
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "../features/counter/counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});
```

What is the Store? <br/>
The Store holds your application's global Redux state.

Here:
```js
reducer: {
  counter: counterReducer
}
```
We register the counter reducer under the `counter` key.

Our global state will look like:
```js
{
  counter: {
    count: 0
  }
}
```

**Step 4: Provide the Store to React**

File: `src/main.jsx`
```jsx
import React from "react";
import ReactDOM from "react-dom/client";

import { Provider } from "react-redux";
import { store } from "./app/store";

import App from "./App";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```
What does Provider do? <br/>
Provider makes the Redux store available to the React component tree.

Without Provider, components outside a matching Redux context cannot use the store through React Redux hooks.

**Step 5: Access Redux State in a Component**

File: `src/App.jsx`
```jsx
import { useSelector, useDispatch } from "react-redux";

import {
  increment,
  decrement,
  reset
} from "./features/counter/counterSlice";

function App() {
  const count = useSelector(
    (state) => state.counter.count
  );

  const dispatch = useDispatch();

  return (
    <div>
      <h1>Redux Counter</h1>

      <h2>Count: {count}</h2>

      <button onClick={() => dispatch(increment())}>
        Increment
      </button>

      <button onClick={() => dispatch(decrement())}>
        Decrement
      </button>

      <button onClick={() => dispatch(reset())}>
        Reset
      </button>
    </div>
  );
}

export default App;
```


#### Understand the two important hooks

**1. `useSelector()`**
> Reads data from the Redux store.
```js
const count = useSelector(
  (state) => state.counter.count
);
```
Here:
- `state` represents the global Redux state.
- `state.counter` accesses our counter slice.
- `state.counter.count` accesses the actual count.

**2. `useDispatch()`**
> Returns the dispatch function.
```js
const dispatch = useDispatch();
```

We use it to send actions:
```js
dispatch(increment());
```
This tells Redux to execute the increment reducer.

**Expected browser Output**:

<img width="572" height="133" alt="image" src="https://github.com/user-attachments/assets/247bdf71-007b-4a2f-8636-be22b7886c9e" />


The demo above illustrates the counter behavior; the React code you create in VS Code uses the actual Redux store.

---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b> Redux Toolkit - Payload and Actions </b> </summary>

<br/>

So far, our actions increment and decrement the counter by one. <br/>
What if we want to increment it by five? <br/>
For that, we use payload.

A payload is the data passed along with an action.

Update `counterSlice.js`:
```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",

  initialState: {
    count: 0
  },

  reducers: {
    incrementByAmount: (state, action) => {
      state.count += action.payload;
    }
  }
});

export const { incrementByAmount } =
  counterSlice.actions;

export default counterSlice.reducer;
```
Now dispatch:
```js
dispatch(incrementByAmount(5));
```
The reducer receives:
```js
action.payload === 5
```
And the counter increases by five.

Que: **What is the difference between an action and a payload?**
- **Action** describes what happened.
- **Payload** contains additional data associated with that action.


---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b> Multiple Redux Slices </b> </summary>

<br/>

Real-world applications usually have multiple types of global state.

For example:
- Authentication state.
- Cart state.
- Product state.
- User state.

We can create separate slices for each feature.

Example:
```text
features/
│
├── counter/
│   └── counterSlice.js
│
├── auth/
│   └── authSlice.js
│
└── cart/
    └── cartSlice.js
```

Register them in one store:
```js
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "../features/counter/counterSlice";
import authReducer from "../features/auth/authSlice";
import cartReducer from "../features/cart/cartSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
    auth: authReducer,
    cart: cartReducer
  }
});
```

Our global state might look like:
```js
{
  counter: {
    count: 0
  },

  auth: {
    isLoggedIn: false
  },

  cart: {
    items: []
  }
}
```
Each slice manages its own part of the global state.




---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b> Redux Toolkit - Asynchronous API Calls with <code>createAsyncThunk</code> </b> </summary>

<br/>

Suppose we need to fetch users from a backend API.

An API request can have three main states:
1. **`Loading`** - request is in progress.
2. **`Success`** - data is received.
3. **`Error`** - request failed.

Redux Toolkit provides `createAsyncThunk()` for creating asynchronous actions.

**Step 1: Create `userSlice.js`**

```js
import {
  createSlice,
  createAsyncThunk
} from "@reduxjs/toolkit";

export const fetchUsers = createAsyncThunk(
  "users/fetchUsers",

  async () => {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    return await response.json();
  }
);

const userSlice = createSlice({
  name: "users",

  initialState: {
    users: [],
    loading: false,
    error: null
  },

  reducers: {},

  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })

      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.users = action.payload;
      })

      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});

export default userSlice.reducer;
```
Understand the three async states
| Action	    | When it happens	What we do             |
|-------------|----------------------------------------|
| `pending`	  | Request starts	Set loading to true    |
| `fulfilled`	| Request succeeds	Store received users |
| `rejected`	| Request fails	Store error message      |

**Step 2: Register the reducer in `store.js`**

```js
import { configureStore } from "@reduxjs/toolkit";

import userReducer from "../features/users/userSlice";

export const store = configureStore({
  reducer: {
    users: userReducer
  }
});
```

**Step 3: Use the API action in `Users.jsx`**

```js
import { useEffect } from "react";

import { useSelector, useDispatch } from "react-redux";

import { fetchUsers } from "../features/users/userSlice";

function Users() {
  const dispatch = useDispatch();

  const { users, loading, error } = useSelector(
    (state) => state.users
  );

  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h1>Users List</h1>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```

How does this work?

<img width="663" height="360" alt="image" src="https://github.com/user-attachments/assets/e4cf2b59-3f9b-4530-8d88-e20f8c6b345b" />


---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b> Redux vs Context API vs useReducer </b> </summary>

<br/>

| Feature	            | useState	                 |  Context API	             | useReducer	        |Redux Toolkit|
|---------------------|----------------------------|---------------------------|--------------------|-------------|
| Local state	        | Yes	                       | Possible	                  | Yes	              | Possible    |
| Shared state	      | Limited	                   | Yes	                      | With Context	    | Yes         |
| Central store	      | No	No                     | built-in store	            | No built-in store	| Yes         |
| Complex state logic	| Limited	                   | Depends on design	        | Good 	            | Good        |
| DevTools support    | No built-in Redux DevTools | No built-in Redux DevTools	| No built-in Redux DevTools | Yes|
| Async workflow	    | Effects / other tools	     | Effects / other tools	    | Effects / other tools	| `createAsyncThunk` etc. |

**When should you use Redux Toolkit?** <br/>
Use it when an application has complex shared state, multiple features need access to the same data, or centralized state management and debugging are valuable.

Not every React application needs Redux. <br/>
For simple applications, useState and Context may be enough.


---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b> Imp Redux Questions Answers </b> </summary>

<br/>

Q1. **What is Redux?** <br/>
Ans: Redux is a predictable state management library that stores application-wide state in a centralized store.

Q2. **What is Redux Toolkit?** <br/>
Ans: Redux Toolkit is the official recommended approach for writing Redux logic with less boilerplate.

Q3. **What is a Redux Store?** <br/>
Ans: A store holds the global application state.

Q4. **What is a Reducer?** <br/>
Ans: A reducer determines the next state based on the current state and an action.

Q5. **What is Dispatch?** <br/>
Ans: Dispatch sends an action to the Redux store.

Q6. **What is `useSelector`?** <br/>
Ans: `useSelector` reads selected state from the Redux store.

Q7. **What is `useDispatch`?** <br/>
Ans: `useDispatch` returns the function used to dispatch Redux actions.

Q8. **What is `createSlice`?** <br/>
Ans: `createSlice` generates action creators and a reducer from a slice name, initial state, and reducer functions.

Q9. **What is `createAsyncThunk`?** <br/>
Ans: It generates lifecycle actions for asynchronous operations, such as API calls: **`pending`, `fulfilled`, and `rejected`**.

Q10. **What is the difference between Redux and Redux Toolkit?** <br/>
Ans: Redux is the state management library; Redux Toolkit is the recommended set of tools that simplifies writing Redux applications.

---
</details>
<!-------------------------------->

<details>
  <summary> 11. <b> Coding Practice </b> </summary>

<details>
  <summary> Before-hand </summary>

We'll use the same Vite + React + Redux Toolkit project throughout, so we can practise these examples in VS Code.

**Project structure**

```text
src/
│
├── app/
│   └── store.js
│
├── features/
│   ├── counter/
│   │   └── counterSlice.js
│   ├── student/
│   │   └── studentSlice.js
│   ├── cart/
│   │   └── cartSlice.js
│   ├── auth/
│   │   └── authSlice.js
│   └── users/
│       └── userSlice.js
│
├── App.jsx
└── main.jsx
```

Install the required packages if we haven't already:
```bash
npm install @reduxjs/toolkit react-redux
```

Each exercise below is a separate example. We can add its reducer to the store and render its component to practise it independently.

</details>

#### Exercise 1 - Redux Counter

Create a Redux counter with:
- Increment
- Decrement
- Reset
- Increment by a custom amount

Use `createSlice`, `configureStore`, `Provider`, `useSelector`, and `useDispatch`.

<details>
  <summary> Solution </summary>

**Step 1: Create `counterSlice.js`**

`src/features/counter/counterSlice.js`
```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",

  initialState: {
    count: 0
  },

  reducers: {
    increment: (state) => {
      state.count += 1;
    },

    decrement: (state) => {
      state.count -= 1;
    },

    reset: (state) => {
      state.count = 0;
    },

    incrementByAmount: (state, action) => {
      state.count += action.payload;
    }
  }
});

export const {
  increment,
  decrement,
  reset,
  incrementByAmount
} = counterSlice.actions;

export default counterSlice.reducer;
```

**Step 2: Create `store.js`**

`src/app/store.js`
```js
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "../features/counter/counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});
```

**Step 3: Connect Provider in `main.jsx`**

```js
import React from "react";
import ReactDOM from "react-dom/client";

import { Provider } from "react-redux";
import { store } from "./app/store";

import App from "./App";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

**Step 4: Create `Counter.jsx`**

```js
import { useSelector, useDispatch } from "react-redux";

import {
  increment,
  decrement,
  reset,
  incrementByAmount
} from "./features/counter/counterSlice";

function Counter() {
  const count = useSelector(
    (state) => state.counter.count
  );

  const dispatch = useDispatch();

  return (
    <div>
      <h1>Redux Counter</h1>

      <h2>Count: {count}</h2>

      <button onClick={() => dispatch(increment())}>
        Increment
      </button>

      <button onClick={() => dispatch(decrement())}>
        Decrement
      </button>

      <button onClick={() => dispatch(reset())}>
        Reset
      </button>

      <button
        onClick={() => dispatch(incrementByAmount(5))}
      >
        Increment by 5
      </button>
    </div>
  );
}

export default Counter;
```

Render it from `App.jsx`:
```js
import Counter from "./Counter";

function App() {
  return <Counter />;
}

export default App;
```

How it works? <br/>
Suppose the initial count is 0.
| Action	       | Count |
|----------------|-------|
| Initial	       | 0     |
| Increment	     | 1     |
| Increment	     | 2     |
| Decrement	     | 1     |
| Increment by 5 | 6     |
| Reset	         | 0     |

Important concept:
```js
dispatch(incrementByAmount(5));
```
Here, `5` becomes `action.payload` inside the reducer.


</details>

---
#### Exercise 2 - Student Management

Create a student slice with:
```js
{
  name: "Rahul",
  age: 22,
  course: "Computer Science"
}
```
Implement actions to:
- Change name.
- Change age.
- Change course.
- Reset student details.

<details>
  <summary> Solution </summary>

**Step 1: Create `studentSlice.js`**

`src/features/student/studentSlice.js`
```js
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  name: "Rahul",
  age: 22,
  course: "Computer Science"
};

const studentSlice = createSlice({
  name: "student",

  initialState,

  reducers: {
    updateName: (state, action) => {
      state.name = action.payload;
    },

    updateAge: (state, action) => {
      state.age = action.payload;
    },

    updateCourse: (state, action) => {
      state.course = action.payload;
    },

    resetStudent: () => {
      return initialState;
    }
  }
});

export const {
  updateName,
  updateAge,
  updateCourse,
  resetStudent
} = studentSlice.actions;

export default studentSlice.reducer;
```

**Step 2: Register the reducer**

Add it to `src/app/store.js`:
```js
import { configureStore } from "@reduxjs/toolkit";

import studentReducer from "../features/student/studentSlice";

export const store = configureStore({
  reducer: {
    student: studentReducer
  }
});
```
If we're practising multiple exercises in the same application, retain the other reducer entries too.

**Step 3: Create `Student.jsx`**

```jsx
import { useSelector, useDispatch } from "react-redux";

import {
  updateName,
  updateAge,
  updateCourse,
  resetStudent
} from "./features/student/studentSlice";

function Student() {
  const student = useSelector(
    (state) => state.student
  );

  const dispatch = useDispatch();

  return (
    <div>
      <h1>Student Management</h1>

      <h2>Name: {student.name}</h2>
      <h2>Age: {student.age}</h2>
      <h2>Course: {student.course}</h2>

      <button
        onClick={() => dispatch(updateName("Amit"))}
      >
        Change Name
      </button>

      <button
        onClick={() => dispatch(updateAge(25))}
      >
        Change Age
      </button>

      <button
        onClick={() =>
          dispatch(updateCourse("Data Science"))
        }
      >
        Change Course
      </button>

      <button onClick={() => dispatch(resetStudent())}>
        Reset
      </button>
    </div>
  );
}

export default Student;
```

Expected behavior:

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/3d50d917-1532-433b-b1ce-308b8c01beba" />

What did we learn?
- `action.payload` carries the new student information.
- Each reducer updates a particular field.
- `resetStudent()` restores the original state.


</details>

---
#### Exercise 3 - Shopping Cart with Redux Toolkit

Create a cart slice that supports:
- Add product.
- Remove product.
- Increase quantity.
- Decrease quantity.
- Calculate total price.

Example product:
```js
{
  id: 1,
  name: "Laptop",
  price: 50000,
  quantity: 1
}
```

<details>
  <summary> Solution </summary>

**Step 1: Create `cartSlice.js`**

`src/features/cart/cartSlice.js`
```js
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  items: []
};

const cartSlice = createSlice({
  name: "cart",

  initialState,

  reducers: {
    addProduct: (state, action) => {
      const existingProduct = state.items.find(
        (item) => item.id === action.payload.id
      );

      if (existingProduct) {
        existingProduct.quantity += 1;
      } else {
        state.items.push({
          ...action.payload,
          quantity: 1
        });
      }
    },

    removeProduct: (state, action) => {
      state.items = state.items.filter(
        (item) => item.id !== action.payload
      );
    },

    increaseQuantity: (state, action) => {
      const product = state.items.find(
        (item) => item.id === action.payload
      );

      if (product) {
        product.quantity += 1;
      }
    },

    decreaseQuantity: (state, action) => {
      const product = state.items.find(
        (item) => item.id === action.payload
      );

      if (product && product.quantity > 1) {
        product.quantity -= 1;
      }
    }
  }
});

export const {
  addProduct,
  removeProduct,
  increaseQuantity,
  decreaseQuantity
} = cartSlice.actions;

export default cartSlice.reducer;
```

**Step 2: Register cartReducer**

Add it to `store.js`:
```js
import cartReducer from "../features/cart/cartSlice";

export const store = configureStore({
  reducer: {
    cart: cartReducer
  }
});
```
Keep the other reducers registered if we're combining all exercises.

**Step 3: Create `Cart.jsx`**

```jsx
import { useSelector, useDispatch } from "react-redux";

import {
  addProduct,
  removeProduct,
  increaseQuantity,
  decreaseQuantity
} from "./features/cart/cartSlice";

function Cart() {
  const items = useSelector(
    (state) => state.cart.items
  );

  const dispatch = useDispatch();

  const totalPrice = items.reduce(
    (total, item) =>
      total + item.price * item.quantity,
    0
  );

  const laptop = {
    id: 1,
    name: "Laptop",
    price: 50000
  };

  const mobile = {
    id: 2,
    name: "Mobile",
    price: 20000
  };

  return (
    <div>
      <h1>Shopping Cart</h1>

      <button onClick={() => dispatch(addProduct(laptop))}>
        Add Laptop
      </button>

      <button onClick={() => dispatch(addProduct(mobile))}>
        Add Mobile
      </button>

      <h2>Cart Items</h2>

      {items.map((item) => (
        <div key={item.id}>
          <h3>{item.name}</h3>

          <p>Price: ₹{item.price}</p>

          <p>Quantity: {item.quantity}</p>

          <button
            onClick={() =>
              dispatch(increaseQuantity(item.id))
            }
          >
            +
          </button>

          <button
            onClick={() =>
              dispatch(decreaseQuantity(item.id))
            }
          >
            -
          </button>

          <button
            onClick={() =>
              dispatch(removeProduct(item.id))
            }
          >
            Remove
          </button>
        </div>
      ))}

      <h2>Total: ₹{totalPrice}</h2>
    </div>
  );
}

export default Cart;
```
Let's understand the important logic

Adding a product:
```js
const existingProduct = state.items.find(
  (item) => item.id === action.payload.id
);
```
This checks whether the product already exists.
- If it exists, increase its quantity.
- Otherwise, add it with quantity 1.

Calculating the total:
```js
const totalPrice = items.reduce(
  (total, item) =>
    total + item.price * item.quantity,
  0
);
```
We multiply each product's price by its quantity and add all the results.

Example calculation

Suppose the cart contains:
| Product	| Price	  | Quantity | Subtotal  |
|---------|---------|----------|-----------|
| Laptop	| ₹50,000	| 2	       | ₹1,00,000 |
| Mobile	| ₹20,000	| 1	       | ₹20,000   |

```
Total cart value
₹1,20,000
₹50,000 × 2 + ₹20,000 × 1
```

> **Redux Toolkit can manage complex shared data such as shopping cart items, quantities, and product operations.**

</details>

---
#### Exercise 4 - Authentication with Redux Toolkit

Create an authentication slice with:
- Login.
- Logout.
- Store the user's name.
- Display the logged-in user's name.

<details>
  <summary> Solution </summary>

**Step 1: Create `authSlice.js`**

`src/features/auth/authSlice.js`
```js
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  isLoggedIn: false,
  user: null
};

const authSlice = createSlice({
  name: "auth",

  initialState,

  reducers: {
    login: (state, action) => {
      state.isLoggedIn = true;
      state.user = action.payload;
    },

    logout: (state) => {
      state.isLoggedIn = false;
      state.user = null;
    }
  }
});

export const { login, logout } = authSlice.actions;

export default authSlice.reducer;
```

**Step 2: Register `authReducer`**

```js
import authReducer from "../features/auth/authSlice";

export const store = configureStore({
  reducer: {
    auth: authReducer
  }
});
```

**Step 3: Create `Auth.jsx`**

```jsx
import { useSelector, useDispatch } from "react-redux";

import {
  login,
  logout
} from "./features/auth/authSlice";

function Auth() {
  const { isLoggedIn, user } = useSelector(
    (state) => state.auth
  );

  const dispatch = useDispatch();

  return (
    <div>
      <h1>Authentication</h1>

      {isLoggedIn ? (
        <>
          <h2>Welcome, {user.name}!</h2>

          <button onClick={() => dispatch(logout())}>
            Logout
          </button>
        </>
      ) : (
        <>
          <h2>Please Login</h2>

          <button
            onClick={() =>
              dispatch(login({ name: "Rahul" }))
            }
          >
            Login
          </button>
        </>
      )}
    </div>
  );
}

export default Auth;
```

**Expected behavior**

<img width="671" height="102" alt="image" src="https://github.com/user-attachments/assets/736a9ee6-e433-4ba4-8568-ae9c8019cf07" />

Important concepts:
- `isLoggedIn` determines the authentication UI.
- `user` stores the user's information.
- `login()` updates both values.
- `logout()` clears both values.

Que: **Why do we use Redux for authentication state?** <br/>
Because multiple components, such as Navbar, Profile, and Protected Routes, may need access to the current user's authentication status.

</details>

---
#### Exercise 5 - Fetch API using `createAsyncThunk`

Fetch users from: `https://jsonplaceholder.typicode.com/users`

Implement:
- Loading state.
- Success state.
- Error state.
- Display user names.

<details>
  <summary> Solution </summary>

**Step 1: Create `userSlice.js`**

`src/features/users/userSlice.js`
```js
import {
  createSlice,
  createAsyncThunk
} from "@reduxjs/toolkit";

// Async action
export const fetchUsers = createAsyncThunk(
  "users/fetchUsers",

  async (_, thunkAPI) => {
    try {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      if (!response.ok) {
        throw new Error("Failed to fetch users");
      }

      return await response.json();

    } catch (error) {
      return thunkAPI.rejectWithValue(error.message);
    }
  }
);

const userSlice = createSlice({
  name: "users",

  initialState: {
    users: [],
    loading: false,
    error: null
  },

  reducers: {},

  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })

      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.users = action.payload;
      })

      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload || action.error.message;
      });
  }
});

export default userSlice.reducer;
```

**Step 2: Register `userReducer`**

`src/app/store.js`
```js
import { configureStore } from "@reduxjs/toolkit";

import userReducer from "../features/users/userSlice";

export const store = configureStore({
  reducer: {
    users: userReducer
  }
});
```

**Step 3: Create `Users.jsx`**

`src/features/users/Users.jsx`
```jsx
import { useEffect } from "react";

import {
  useSelector,
  useDispatch
} from "react-redux";

import { fetchUsers } from "./userSlice";

function Users() {
  const dispatch = useDispatch();

  const { users, loading, error } = useSelector(
    (state) => state.users
  );

  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>Error: {error}</h2>;
  }

  return (
    <div>
      <h1>Users List</h1>

      {users.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default Users;
```

**Step 4: Render Users in `App.jsx`**

```jsx
import Users from "./features/users/Users";

function App() {
  return <Users />;
}

export default App;
```

Let's understand the three important states
| Action	               | What happens            |
|------------------------|-------------------------|
| `fetchUsers.pending`	 | Loading becomes true    |
| `fetchUsers.fulfilled` | Users are stored        |
| `fetchUsers.rejected`	 | Error message is stored |

Expected browser output: A list of users with names and email addresses from the API.


**What is the difference between `reducers` and `extraReducers`?**
| `reducers`                               | `extraReducers`                          |
|------------------------------------------|------------------------------------------|
| Handles actions defined inside the slice | Handles actions defined elsewhere        |
| Generates action creators automatically	 | Does not generate action creators        |
| Useful for regular state updates	       | Useful for async thunk lifecycle actions |

For API requests, `extraReducers` commonly handles `pending`, `fulfilled`, and `rejected`.


</details>


---
#### Exercise 6 - Predict the Output

Consider this reducer:
```js
increment: (state) => {
  state.count += 1;
},

decrement: (state) => {
  state.count -= 2;
}
```

Initial state:
```js
{ count: 5 }
```

Actions dispatched:
```js
dispatch(increment());
dispatch(increment());
dispatch(decrement());
```

What will be the final count?

<details>
  <summary> Solution </summary>

Step-by-step execution
| Step	      | Action	  | Calculation | Count |
|-------------|-----------|-------------|-------|
| Initial	    | —	        | —	          | 5     |
| 1	          | increment	| 5 + 1	      | 6     |
| 2	          | increment	| 6 + 1	      | 7     |
| 3	          | decrement	| 7 - 2	      | 5     |

```
Correct answer: 5

Final count = 5.
```
Why? <br/>
Each dispatched action is processed by the reducer, and the next action works with the updated state.

</details>


---
</details>
<!-------------------------------->

<details>
  <summary> 12. <b> Quiz: State Management with Redux Toolkit. </b> </summary>

<br/>

Q1. **What is Redux primarily used for**?
- [ ] A. Styling
- [x] B. **Global state management**
- [ ] C. Routing
- [ ] D. Database management

> **Redux centralizes application state.**

Q2. **Which function creates a Redux store in Redux Toolkit**?
- [ ] A. `createSlice`
- [ ] B. `useSelector`
- [x] C. **`configureStore`**
- [ ] D. `useDispatch`

> **`configureStore` creates and configures the Redux store.**

Q3. **Which function creates a Redux slice**?
- [x] A. **`createSlice`**
- [ ] B. `createStore`
- [ ] C. `createContext`
- [ ] D. `useReducer`

> ***`createSlice` creates reducer logic and action creators.***

Q4. **Which hook reads data from the Redux store**?
- [ ] A. `useDispatch`
- [x] B. **`useSelector`**
- [ ] C. `useState`
- [ ] D. `useEffect`

> ***`useSelector` selects data from the Redux store.***

Q5. **Which hook dispatches Redux actions**?
- [ ] A. `useSelector`
- [ ] B. `useMemo`
- [x] C. **`useDispatch`**
- [ ] D. `useRef`

> ***`useDispatch` provides the dispatch function.***

Q6. **What does an action payload contain**?
- [x] A. **Additional action data**
- [ ] B. CSS styles
- [ ] C. HTML markup
- [ ] D. The store itself

> ***Payload carries data associated with an action.***

Q7. **Which function is commonly used for async Redux operations**?
- [ ] A. `createSlice`
- [x] B. **`createAsyncThunk`**
- [ ] C. `configureStore`
- [ ] D. `createContext`

> ***`createAsyncThunk` handles async work and generates lifecycle actions.***

Q8. **Which lifecycle action means an async request has started**?
- [ ] A. `fulfilled`
- [ ] B. `rejected`
- [x] C. **`pending`**
- [ ] D. completed

> ***`pending` is dispatched when the async operation starts.***

Q9. **Which library connects Redux to React**?
- [ ] A. React Router
- [ ] B. Axios
- [x] C. **React Redux**
- [ ] D. React DOM

> ***React Redux provides Provider and hooks such as `useSelector` and `useDispatch`***.

Q10. **Does every React application need Redux?**
- [ ] A. Yes, always
- [x] B. **No, it depends on application needs**
- [ ] C. Only small apps
- [ ] D. Only apps using CSS

> ***Local state and Context may be sufficient for simpler applications.***


Important concepts:
 
Que: What is a Store?	<br/>
Ans: Holds global state

Que: What is a Slice?	<br/>
Ans: Groups reducers, state and actions

Que: What is an Action?	<br/>
Ans: Describes what happened

Que: What is Payload?	<br/>
Ans: Data carried by an action

Que: What is Dispatch?	<br/>
Ans: Sends an action to the store

Que: What is `useSelector`?	<br/>
Ans: Reads store data

Que: What is `useDispatch`?	<br/>
Ans: Dispatches actions

Que: What is `createAsyncThunk`?	<br/>
Ans: Handles asynchronous operations

Que: What is `extraReducers`?	<br/>
Ans: Handles externally defined actions

Que: What is Provider?	<br/>
Ans: Makes the Redux store available to React components

</details>
<!-------------------------------->

---

### 19. Redux Toolkit Advanced Concepts: RTK Query, API Caching, Mutations, and Optimistic Updates.

<details>
  <summary> Contents </summary>

We learned Redux Toolkit using `createSlice`, `configureStore`, and `createAsyncThunk`.

Now we'll learn RTK Query, a Redux Toolkit feature that makes API data fetching and caching much easier.

This is an important topic because real-world React applications frequently fetch, update, and cache server data.

</details>

<details>
  <summary> 1. <b> What is RTK Query? </b> </summary>

<br/>

> RTK Query is **a data-fetching and caching tool included in Redux Toolkit**.

It helps us:
- Fetch data from APIs.
- Manage loading and error states.
- Cache API responses.
- Avoid unnecessary duplicate API requests.
- Add, update, and delete server data.
- Automatically refetch data when cached information becomes outdated.

**Without RTK Query**: We often write `useEffect`, `useState`, loading logic, error handling, and API calls ourself.

**With RTK Query**: We define API endpoints once and use automatically generated React hooks.

---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b> RTK Query vs <code>createAsyncThunk</code> </b> </summary>

<br/>

| Feature	              | `createAsyncThunk`	     | RTK Query                   |
|-----------------------|--------------------------|-----------------------------|
| Main purpose	        | Handle async actions	   | Fetch and cache API data    |
| Loading state	        | Manage manually in slice | Built in                    |
| Error handling	      | Manage in reducers	     | Built in                    |
| API caching	          | Manual                   | Built in                    |
| Automatic refetch	    | Manual	                 | Supported                   |
| Generated React hooks	| No	                     | Yes, with React integration |

> `createAsyncThunk` is useful for custom asynchronous workflows, while RTK Query is designed specifically for fetching, caching, and synchronizing server data.


---
</details>
<!-------------------------------->


<details>
  <summary> 3. <b> Important RTK Query concepts </b> </summary>

<br/>

- `createApi`: Defines an API service.
- `fetchBaseQuery`: A lightweight wrapper around Fetch API.
- `reducerPath`: The key under which API state is stored in Redux.
- `baseQuery`: Defines the common API request mechanism.
- `endpoints`: Defines API operations.
- `builder.query`: Used to retrieve data.
- `builder.mutation`: Used to create, update, or delete data.
- `providesTags` and `invalidatesTags`: Help manage cache updates.


---
</details>
<!-------------------------------->


<details>
  <summary> 4. <b> Setting up RTK Query in a React project </b> </summary>

<br/>

We'll use the same **Vite + React + Redux Toolkit setup**

Install the required packages if they aren't already installed:
```bash
npm install @reduxjs/toolkit react-redux
```

Suggested folder structure:
```text
src/
├── app/
│   └── store.js
├── services/
│   └── userApi.js
├── components/
│   └── Users.jsx
├── App.jsx
└── main.jsx
```

**Step 1: Create the API using `createApi`**

File: `src/services/userApi.js`
```js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const userApi = createApi({
  reducerPath: "userApi",

  baseQuery: fetchBaseQuery({
    baseUrl: "https://jsonplaceholder.typicode.com/",
  }),

  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => "users",
    }),
  }),
});

export const { useGetUsersQuery } = userApi;
```
Let's understand the important parts:

`createApi()`
> Creates an API service containing all your API endpoints.

`reducerPath`
> Defines the name of the API reducer inside the Redux store.

`fetchBaseQuery()`
> Provides a simple way to make HTTP requests. Here, we define the common API base URL.

`endpoints`
> Contains the API operations.

`builder.query()`
> Defines an endpoint for retrieving data.

`useGetUsersQuery()`
> This hook is automatically generated by RTK Query. </br>
> We don't need to write our own `useEffect` or loading state for this request.


**Step 2: Configure the Redux store**

File: `src/app/store.js`
```js
import { configureStore } from "@reduxjs/toolkit";
import { userApi } from "../services/userApi";

export const store = configureStore({
  reducer: {
    [userApi.reducerPath]: userApi.reducer,
  },

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(userApi.middleware),
});
```
Two important things happen here:
1. `userApi.reducer` stores API-related state and cached responses in Redux.
2. `userApi.middleware` handles important RTK Query behavior, including caching, subscriptions, and cache invalidation.

> Registering the API reducer alone is not enough. We should also add its middleware to the Redux store.

**Step 3: Wrap our application with Provider**

File: `src/main.jsx`
```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { Provider } from "react-redux";

import App from "./App";
import { store } from "./app/store";

ReactDOM.createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```


**Step 4: Fetch users using the generated hook**

File: `src/components/Users.jsx`
```jsx
import { useGetUsersQuery } from "../services/userApi";

function Users() {
  const {
    data: users,
    error,
    isLoading,
    isFetching,
  } = useGetUsersQuery();

  if (isLoading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>Something went wrong!</h2>;
  }

  return (
    <div>
      <h2>User List</h2>

      {isFetching && <p>Refreshing data...</p>}

      {users?.map((user) => (
        <p key={user.id}>
          {user.name} - {user.email}
        </p>
      ))}
    </div>
  );
}

export default Users;
```

File: `src/App.jsx`
```jsx
import Users from "./components/Users";

function App() {
  return (
    <div>
      <h1>RTK Query Example</h1>
      <Users />
    </div>
  );
}

export default App;
```

**How does this work?**

<img width="572" height="305" alt="image" src="https://github.com/user-attachments/assets/eab97679-385e-4706-bedc-6a91604ce8e8" />

The component receives the data and automatically updates when the query state changes.

---
</details>
<!-------------------------------->


<details>
  <summary> 5. <b> Understanding RTK Query loading and error states </b> </summary>

<br/>

Some important properties returned by query hooks:
| Property	   | Meaning                          |
|--------------|----------------------------------|
| `data`	     | Latest successful response       |
| `error`	     | Error information                |
| `isLoading`	 | First request is loading         |
| `isFetching` | A request is currently running   |
| `isSuccess`	 | Request completed successfully   |
| `isError`	   | Request failed                   |
| `refetch`	   | Manually requests the data again |

Important difference:
- `isLoading` generally indicates the initial loading state when no data is available yet.
- `isFetching` indicates that a request is in progress, including background refetches where previous data may still be available.


We can manually refresh:
```js
const { data, refetch } = useGetUsersQuery();

return (
  <button onClick={refetch}>
    Refresh Users
  </button>
);
```


---
</details>
<!-------------------------------->


<details>
  <summary> 6. <b> Query vs Mutation </b> </summary>

<br/>

> **Query**: Used to retrieve data from the server.

> **Mutation**: Used to change server data.


| Operation	   | HTTP method | RTK Query          |
|--------------|-------------|--------------------|
| Get users	   | GET	       | `builder.query`    |
| Get one user | GET	       | `builder.query`    |
| Add user	   | POST	       | `builder.mutation` |
| Update user	 | PUT/PATCH	 | `builder.mutation` |
| Delete user	 | DELETE	     | `builder.mutation` |

Example: **Add a user using a mutation**

Update `userApi.js`:
```js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const userApi = createApi({
  reducerPath: "userApi",

  baseQuery: fetchBaseQuery({
    baseUrl: "https://jsonplaceholder.typicode.com/",
  }),

  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => "users",
    }),

    addUser: builder.mutation({
      query: (newUser) => ({
        url: "users",
        method: "POST",
        body: newUser,
      }),
    }),
  }),
});

export const {
  useGetUsersQuery,
  useAddUserMutation,
} = userApi;
```

Now use the generated mutation hook:

File: `src/components/AddUser.jsx`
```jsx
import { useState } from "react";
import { useAddUserMutation } from "../services/userApi";

function AddUser() {
  const [name, setName] = useState("");

  const [addUser, { isLoading, isSuccess, error }] =
    useAddUserMutation();

  const handleSubmit = async (e) => {
    e.preventDefault();

    try {
      await addUser({ name }).unwrap();
      setName("");
    } catch (err) {
      console.error("Failed to add user:", err);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter user name"
      />

      <button disabled={isLoading}>
        {isLoading ? "Adding..." : "Add User"}
      </button>

      {isSuccess && <p>User added successfully!</p>}
      {error && <p>Could not add user.</p>}
    </form>
  );
}

export default AddUser;
```
Let's understanding `.unwrap()`
```js
await addUser({ name }).unwrap();
```
- If the request succeeds, it returns the fulfilled result.
- If the request fails, it throws an error that you can catch using `try/catch`.

> Note: JSONPlaceholder simulates POST requests. It returns a response but does not permanently save the new user.

---
</details>
<!-------------------------------->


<details>
  <summary> 7. <b> API caching - one of the biggest advantages </b> </summary>

<br/>

Suppose two components call:
```js
useGetUsersQuery();
```
RTK Query can share the same cached result instead of making unnecessary duplicate requests. <br/>
It identifies a query using its endpoint and serialized arguments. This is called a **cache key**.

For example:
```js
useGetUsersQuery();
useGetUsersQuery();
```
Both calls use the same endpoint and arguments, so they can share cached data.

But:
```js
useGetUserQuery(1);
useGetUserQuery(2);
```
These have different arguments and therefore different cache entries.

**How long does RTK Query keep cached data?** <br/>
By default, RTK Query keeps unused cached data for 60 seconds after the last subscriber unsubscribes.

You can customize this:
```js
getUsers: builder.query({
  query: () => "users",
  keepUnusedDataFor: 120,
}),
```
This keeps unused cached data for 120 seconds.

> Remember: cache lifetime and automatic refetching are different concepts. Cached data may remain available without automatically making a new network request.

---
</details>
<!-------------------------------->


<details>
  <summary> 8. <b> Cache invalidation using Tags </b> </summary>

<br/>

Imagine we fetch users and display them.

Then we add a new user.

How will RTK Query know that the previous users list may now be outdated?

This is where providesTags and invalidatesTags help.
- **`providesTags`**: Identifies which data a query provides.
- **`invalidatesTags`**: Identifies which cached data should be considered outdated after a mutation.

Let's update `userApi.js`:
```js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const userApi = createApi({
  reducerPath: "userApi",

  baseQuery: fetchBaseQuery({
    baseUrl: "https://jsonplaceholder.typicode.com/",
  }),

  tagTypes: ["User"],

  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => "users",

      providesTags: ["User"],
    }),

    addUser: builder.mutation({
      query: (newUser) => ({
        url: "users",
        method: "POST",
        body: newUser,
      }),

      invalidatesTags: ["User"],
    }),
  }),
});

export const {
  useGetUsersQuery,
  useAddUserMutation,
} = userApi;
```
What happens now?

**1. Fetch users**
> `getUsers` retrieves users and provides the `User` tag.

**2. Add a user**
> `addUser` sends a POST request.

**3. Invalidate the tag**
> The mutation invalidates the `User` tag.

**4. Refetch active queries**
> RTK Query automatically refetches subscribed queries that provide the invalidated tag.

This is called automatic ***cache invalidation***.


**More precise tag invalidation**

For larger applications, we can use individual IDs:
```js
getUsers: builder.query({
  query: () => "users",

  providesTags: (result) =>
    result
      ? [
          ...result.map(({ id }) => ({
            type: "User",
            id,
          })),
          { type: "User", id: "LIST" },
        ]
      : [{ type: "User", id: "LIST" }],
}),
```
For example, an update mutation can invalidate only one user's cache:
```js
updateUser: builder.mutation({
  query: ({ id, ...patch }) => ({
    url: `users/${id}`,
    method: "PATCH",
    body: patch,
  }),

  invalidatesTags: (result, error, { id }) => [
    { type: "User", id },
  ],
}),
```
This gives us more control over which cached queries need refreshing.

---
</details>
<!-------------------------------->


<details>
  <summary> 9. <b> Optimistic Updates </b> </summary>

<br/>

An optimistic update means:
> **Update the UI immediately before the server confirms that the operation succeeded.**

For example, suppose a user changes their name.

Instead of waiting for the API response, the UI immediately displays the new name. If the request fails, we can roll back the change.

RTK Query supports this using:
- `onQueryStarted`
- `updateQueryData`
- `undo()`

Example:
```js
updateUser: builder.mutation({
  query: ({ id, ...patch }) => ({
    url: `users/${id}`,
    method: "PATCH",
    body: patch,
  }),

  async onQueryStarted(
    { id, ...patch },
    { dispatch, queryFulfilled }
  ) {
    const patchResult = dispatch(
      userApi.util.updateQueryData(
        "getUsers",
        undefined,
        (draft) => {
          const user = draft.find((user) => user.id === id);

          if (user) {
            Object.assign(user, patch);
          }
        }
      )
    );

    try {
      await queryFulfilled;
    } catch {
      patchResult.undo();
    }
  },
}),
```
Step-by-step execution:
1. User requests a name change.
2. The UI cache is updated immediately.
3. The API request runs in the background.
4. If successful, the new data remains.
5. If unsuccessful, `undo()` restores the previous cached data.


> **Optimistic updates improve perceived responsiveness, but they need careful rollback handling when multiple updates overlap.**



---
</details>
<!-------------------------------->


<details>
  <summary> 10. <b> Conditional fetching and polling </b> </summary>

<br/>

**Conditional fetching with `skip`**

Sometimes we should fetch data only when a condition is satisfied.

```js
const { data } = useGetUserQuery(userId, {
  skip: !userId,
});
```
If `userId` is missing, the query is skipped.


**Polling**

We can request fresh data at regular intervals:
```js
const { data } = useGetUsersQuery(undefined, {
  pollingInterval: 10000,
});
```
This polls every 10 seconds while the query is subscribed, subject to RTK Query's polling behavior and options.

Other useful query options include:
- `refetchOnMountOrArgChange`
- `refetchOnFocus`
- `refetchOnReconnect`

Focus and reconnect refetch behavior can be enabled at the API level using `setupListeners(store.dispatch)`.



---
</details>
<!-------------------------------->


<details>
  <summary> 11. <b> RTK Query vs <code>createAsyncThunk</code> - when to use each? </b> </summary>

<br/>

| Situation	                              | Recommended approach                   |
|-----------------------------------------|----------------------------------------|
| Fetch and cache user lists	            | RTK Query                              |
| Fetch product details	                  | RTK Query                              |
| Add, update, delete API records	        | RTK Query                              |
| Custom multi-step async workflow        | `createAsyncThunk`                     |
| Async process involving several         | Redux slices	Often `createAsyncThunk` |
| Server data synchronization and caching	| RTK Query                              |


RTK Query is a data-fetching and caching solution built into Redux Toolkit. 
It generates hooks, manages loading and error states, caches API responses, and supports automatic refetching through tag invalidation.  <br/>
`createAsyncThunk` is more flexible for custom asynchronous logic, but requires us to manage more of the state lifecycle ourselves."

---
</details>
<!-------------------------------->


<details>
  <summary> 12. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is RTK Query?** <br/>
Ans: RTK Query is a data-fetching and caching solution included in Redux Toolkit that simplifies API integration in React applications.

Q2. **What is `createApi()`?** <br/>
Ans: It creates an API service where we define the base query, endpoints, cache behavior, and other API configuration.

Q3. **What is the difference between query and mutation?** <br/>
Ans: **A query retrieves data**, while **a mutation changes server data**.

Q4. **What is `fetchBaseQuery()`?** <br/>
Ans: It is a lightweight wrapper around the Fetch API used as a base query in RTK Query.

Q5. **What are `providesTags` and `invalidatesTags`?** <br/>
Ans: They manage cache relationships. Queries provide tags, and mutations invalidate tags to trigger refetching of affected active queries.

Q6. **What is optimistic updating?** <br/>
Ans: It updates cached data immediately before the server confirms the request. If the request fails, the update can be rolled back.

Q7. **Does RTK Query replace Redux?** <br/>
Ans: No. 
- RTK Query is built on Redux Toolkit and uses the Redux store. 
- It handles server data, while regular Redux slices can manage other application state.

---
</details>
<!-------------------------------->

<details>
  <summary> 13. <b> Coding practice </b> </summary>

#### Exercise 1 - Fetch Users

Create an RTK Query API endpoint that:
- Fetches users from `https://jsonplaceholder.typicode.com/users`.
- Uses `builder.query()`.
- Displays name and email.
- Handles loading and error states.

<details>
  <summary> Solution </summary>

**Step 1: Create the API service**

File: `src/services/userApi.js`
```js

import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const userApi = createApi({
  reducerPath: "userApi",

  baseQuery: fetchBaseQuery({
    baseUrl: "https://jsonplaceholder.typicode.com/",
  }),

  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => "users",
    }),
  }),
});

export const { useGetUsersQuery } = userApi;
```

**Step 2: Configure Redux store**

File: `src/app/store.js`
```js

import { configureStore } from "@reduxjs/toolkit";
import { userApi } from "../services/userApi";

export const store = configureStore({
  reducer: {
    [userApi.reducerPath]: userApi.reducer,
  },

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(userApi.middleware),
});
```

**Step 3: Connect Redux Provider**

File: `src/main.jsx`
```jsx

import React from "react";
import ReactDOM from "react-dom/client";
import { Provider } from "react-redux";

import App from "./App";
import { store } from "./app/store";

ReactDOM.createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

**Step 4: Display users**

File: `src/components/Users.jsx`
```jsx
import { useGetUsersQuery } from "../services/userApi";

function Users() {
  const {
    data: users,
    isLoading,
    isError,
    error,
  } = useGetUsersQuery();

  if (isLoading) {
    return <h2>Loading users...</h2>;
  }

  if (isError) {
    return <p>Error: {error?.error || "Unable to fetch users"}</p>;
  }

  return (
    <div>
      <h2>User List</h2>

      {users?.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default Users;
```

File: `src/App.jsx`
```jsx
import Users from "./components/Users";

function App() {
  return (
    <div>
      <h1>RTK Query Practice</h1>
      <Users />
    </div>
  );
}

export default App;
```

**Expected result**

<img width="505" height="382" alt="image" src="https://github.com/user-attachments/assets/94ae9ca7-3dfe-44df-a5e4-33da1ca0472c" />

We should see a list of users with their names and email addresses.

Important: `useGetUsersQuery()` automatically handles the API request and subscribes the component to its result. We don't need to write `useEffect()` for this request.

</details>

---
#### Exercise 2 - Fetch a Single User

Create an endpoint that fetches a user by ID.

Example API:
```
https://jsonplaceholder.typicode.com/users/1
```
Use `useGetUserQuery(1)` to display the user's name, email, and city.

<details>
  <summary> Solution </summary>

**Step 1: Add an endpoint**

Update `userApi.js`:
```js
getUser: builder.query({
  query: (id) => `users/${id}`,
}),
```

Export the generated hook:
```js
export const {
  useGetUsersQuery,
  useGetUserQuery,
} = userApi;
```

**Step 2: Create UserDetails component**

File: `src/components/UserDetails.jsx`
```jsx
import { useGetUserQuery } from "../services/userApi";

function UserDetails() {
  const {
    data: user,
    isLoading,
    isError,
  } = useGetUserQuery(1);

  if (isLoading) {
    return <p>Loading user details...</p>;
  }

  if (isError) {
    return <p>Unable to load user.</p>;
  }

  return (
    <div>
      <h2>User Details</h2>

      <p>Name: {user.name}</p>
      <p>Email: {user.email}</p>
      <p>City: {user.address.city}</p>
    </div>
  );
}

export default UserDetails;
```

**Expected output**:

<img width="571" height="105" alt="image" src="https://github.com/user-attachments/assets/1354d466-bb34-4afe-8488-4ba64b984f80" />

Here: <br/>
`useGetUserQuery(1)` passes 1 as the endpoint argument. RTK Query constructs the URL:
```text
https://jsonplaceholder.typicode.com/users/1
```

The response is stored in the cache for that query.

</details>

---
#### Exercise 3 - Add a User

Create an `addUser` mutation that:
- Uses POST.
- Accepts name and email.
- Displays a loading message.
- Displays success or error feedback.

<details>
  <summary> Solution </summary>

**Step 1: Add mutation endpoint**

Inside endpoints in `userApi.js`:
```js
addUser: builder.mutation({
  query: (newUser) => ({
    url: "users",
    method: "POST",
    body: newUser,
  }),
}),
```
Export:
```js
export const {
  useGetUsersQuery,
  useGetUserQuery,
  useAddUserMutation,
} = userApi;
```

**Step 2: Create AddUser component**

File: `src/components/AddUser.jsx`
```jsx
import { useState } from "react";
import { useAddUserMutation } from "../services/userApi";

function AddUser() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  const [addUser, {
    isLoading,
    isSuccess,
    isError,
  }] = useAddUserMutation();

  const handleSubmit = async (e) => {
    e.preventDefault();

    try {
      await addUser({ name, email }).unwrap();

      setName("");
      setEmail("");
    } catch (error) {
      console.error("Failed to add user:", error);
    }
  };

  return (
    <div>
      <h2>Add New User</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          placeholder="Enter name"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
        />

        <br /><br />

        <input
          type="email"
          placeholder="Enter email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />

        <br /><br />

        <button disabled={isLoading}>
          {isLoading ? "Adding..." : "Add User"}
        </button>
      </form>

      {isSuccess && <p>User added successfully!</p>}
      {isError && <p>Failed to add user.</p>}
    </div>
  );
}

export default AddUser;
```

How does it work?
1. `useAddUserMutation()` provides the mutation trigger function.
2. `addUser({ name, email })` sends the POST request.
3. `.unwrap()` allows normal `try/catch` handling.
4. `isLoading` tracks the request.
5. `isSuccess` and `isError` indicate its result.

> Imp: JSONPlaceholder simulates the POST request. It doesn't permanently save your user.

</details>


---
#### Exercise 4 - Update a User

Create an `updateUser` mutation that:
- Uses PATCH.
- Accepts an ID and updated name.
- Invalidates the relevant user cache.
- Automatically refreshes the affected active query.

<details>
  <summary> Solution </summary>

**Step 1: Add the endpoint**

Add `User` to the API's `tagTypes` and configure `getUser` to provide its individual tag:
```js
tagTypes: ["User"],

getUser: builder.query({
  query: (id) => `users/${id}`,
  providesTags: (result, error, id) => [
    { type: "User", id },
  ],
}),
```
Now add the mutation:
```js
updateUser: builder.mutation({
  query: ({ id, ...patch }) => ({
    url: `users/${id}`,
    method: "PATCH",
    body: patch,
  }),

  invalidatesTags: (result, error, { id }) => [
    { type: "User", id },
  ],
}),
```
Export:
```js
export const {
  useGetUsersQuery,
  useGetUserQuery,
  useAddUserMutation,
  useUpdateUserMutation,
} = userApi;
```

**Step 2: Create UpdateUser component**

File: `src/components/UpdateUser.jsx`
```jsx
import { useState } from "react";
import { useUpdateUserMutation } from "../services/userApi";

function UpdateUser() {
  const [name, setName] = useState("");

  const [updateUser, {
    isLoading,
    isSuccess,
    isError,
  }] = useUpdateUserMutation();

  const handleUpdate = async (e) => {
    e.preventDefault();

    try {
      await updateUser({
        id: 1,
        name,
      }).unwrap();

      setName("");
    } catch (error) {
      console.error("Update failed:", error);
    }
  };

  return (
    <div>
      <h2>Update User</h2>

      <form onSubmit={handleUpdate}>
        <input
          value={name}
          onChange={(e) => setName(e.target.value)}
          placeholder="Enter new name"
          required
        />

        <button disabled={isLoading}>
          {isLoading ? "Updating..." : "Update User"}
        </button>
      </form>

      {isSuccess && <p>User updated successfully!</p>}
      {isError && <p>Update failed!</p>}
    </div>
  );
}

export default UpdateUser;
```
Example: Enter `Rahul Kumar`.

The request body will be:
```json
{
  "name": "Rahul Kumar"
}
```
The endpoint sends a PATCH request to `/users/1`.

**Why does the cache refresh?** <br/>
The query provides `{ type: "User", id: 1 }`. The mutation invalidates the same tag. RTK Query can then refetch active queries that provide that tag.

</details>

---
#### Exercise 5 - Delete a User

Create a `deleteUser` mutation that:
- Uses DELETE.
- Accepts a user ID.
- Invalidates the user list cache.
- Refreshes the list after successful deletion.

<details>
  <summary> Solution </summary>

**Step 1: Add a delete mutation**

Add this endpoint:
```js
deleteUser: builder.mutation({
  query: (id) => ({
    url: `users/${id}`,
    method: "DELETE",
  }),

  invalidatesTags: [
    { type: "User", id: "LIST" },
  ],
}),
```

For this to refresh the list, make sure `getUsers` provides the list tag:
```js
getUsers: builder.query({
  query: () => "users",

  providesTags: (result) =>
    result
      ? [
          ...result.map(({ id }) => ({
            type: "User",
            id,
          })),
          { type: "User", id: "LIST" },
        ]
      : [{ type: "User", id: "LIST" }],
}),
```
Export:
```js
export const {
  useGetUsersQuery,
  useGetUserQuery,
  useAddUserMutation,
  useUpdateUserMutation,
  useDeleteUserMutation,
} = userApi;
```

**Step 2: Create DeleteUser component**

File: `src/components/DeleteUser.jsx`
```jsx
import {
  useGetUsersQuery,
  useDeleteUserMutation,
} from "../services/userApi";

function DeleteUser() {
  const {
    data: users,
    isLoading,
    isError,
  } = useGetUsersQuery();

  const [deleteUser, {
    isLoading: isDeleting,
  }] = useDeleteUserMutation();

  const handleDelete = async (id) => {
    try {
      await deleteUser(id).unwrap();
    } catch (error) {
      console.error("Delete failed:", error);
    }
  };

  if (isLoading) {
    return <p>Loading users...</p>;
  }

  if (isError) {
    return <p>Unable to load users.</p>;
  }

  return (
    <div>
      <h2>Delete Users</h2>

      {users?.map((user) => (
        <div key={user.id}>
          <span>{user.name}</span>

          <button
            disabled={isDeleting}
            onClick={() => handleDelete(user.id)}
          >
            Delete
          </button>
        </div>
      ))}
    </div>
  );
}

export default DeleteUser;
```

Execution flow:
1. `useGetUsersQuery()` fetches the list.
2. Each user gets a Delete button.
3. Clicking Delete triggers `deleteUser(id)`.
4. The DELETE request is sent.
5. The list tag is invalidated.
6. The active users query refetches.

Note: JSONPlaceholder simulates DELETE too, so the server's underlying data won't actually be permanently deleted.


</details>

---
#### Exercise 6 - Predict the Output

```js
Consider this code:
const { data, isLoading, isFetching } =
  useGetUsersQuery();

console.log(isLoading);
console.log(isFetching);
```
Assume this is the first request and no cached data exists and the API request has just started.

Que: What will the two values initially be?

<details>
  <summary> Solution </summary>

```text
true
true
```
**Why?**
| Property	   | Value	| Reason                      |
|--------------|--------|-----------------------------|
| `isLoading`  | `true`	| Initial data hasn't arrived |
| `isFetching` | `true`	| API request is running      |

After a successful response, typically:
```text
isLoading = false
isFetching = false
```
The `data` property now contains the users.


</details>

---
</details>
<!--------------------------------->

<details>
  <summary> 14. <b> Quiz: Redux Toolkit: RTK Query, API Caching, Mutations, and Optimistic Updates. </b> </summary>

<br/>

Q1. **Which function creates an RTK Query API service?**
- [ ] A. `createSlice()`
- [x] B. **`createApi()`**
- [ ] C. `configureStore()`
- [ ] D. `createAsyncThunk()`

> ***`createApi()` defines the API service and its endpoints.***

Q2. **Which builder method is used to retrieve data?**
- [ ] A. builder.mutation()
- [ ] B. builder.reducer()
- [x] C. **`builder.query()`**
- [ ] D. builder.action()

> ***`builder.query()` defines data-fetching endpoints.***

Q3. **Which method is used to create or update server data?**
- [ ] A. `builder.query()`
- [x] B. **`builder.mutation()`**
- [ ] C. `useSelector()`
- [ ] D. `createSlice()`

> ***Mutations are designed for operations that change server data.***

Q4. **What does `providesTags` do?**
- [ ] A. Deletes the API
- [x] B. **Provides cache tags for a query**
- [ ] C. Creates Redux actions
- [ ] D. Stops API requests

> ***`providesTags` associates cached query data with tags.***

Q5. **What does `invalidatesTags` help with?**
- [x] A. **Automatic refetching of affected active queries**
- [ ] B. Deleting the Redux store
- [ ] C. Creating components
- [ ] D. Changing React props

> ***Invalidating tags marks related cached data as outdated and can trigger refetching.***

Q6. **Which hook is automatically generated for a getUsers query?**
- [ ] A. `useUsers()`
- [x] B. **`useGetUsersQuery()`**
- [ ] C. `useFetchUsers()`
- [ ] D. `useGetUsersMutation()`

> ***RTK Query generates `useGetUsersQuery()` for a getUsers query endpoint.***

Q7. **What is the purpose of `.unwrap()`?**
- [ ] A. Refresh the browser
- [x] B. Return a normal fulfilled result or throw on failure
- [ ] C. Clear the cache
- [ ] D. Stop middleware

> ***`unwrap()` lets you use normal `try/catch` handling around a mutation or query result.***

Q8. **What is an optimistic update?**
- [ ] A. Waiting for the server before changing UI
- [x] B. **Updating the UI before server confirmation**
- [ ] C. Disabling the API
- [ ] D. Deleting cached data

> ***The UI changes immediately, with rollback possible if the request fails.***

Q9. **What is the default `keepUnusedDataFor` value?**
- [ ] A. 10 seconds
- [ ] B. 30 seconds
- [x] C. **60 seconds**
- [ ] D. 5 minutes

> ***RTK Query keeps unused cached data for 60 seconds by default.***

Q10. **What must be added to the Redux store for RTK Query to work correctly?**
- [ ] A. Only the API middleware
- [ ] B. Only the API reducer
- [x] C. **Both API reducer and middleware**
- [ ] D. Neither

> ***Register both the generated reducer and middleware in `configureStore()`.***


**Quick Recap**:

| Concept	               | Description                           |
|------------------------|---------------------------------------|
| `createApi()`	         | Defines API service                   |
| `fetchBaseQuery()`	   | Makes API requests                    |
| `builder.query()`	     | Fetches data                          |
| `builder.mutation()`	 | Changes data                          |
| `useGetUsersQuery()`	 | Automatically generated query hook    |
| `useAddUserMutation()` | Automatically generated mutation hook |
| `providesTags`	       | Associates cache tags with query data |
| `invalidatesTags`	     | Marks related cache data outdated     |
| `unwrap()`	           | Enables try/catch handling            |
| `updateQueryData()`	   | Updates cached query data             |
| `undo()`	             | Rolls back an optimistic update       |

Imp: RTK Query is not just an API calling tool. Its biggest advantage is managing server-state caching, subscriptions, and automatic cache synchronization.


</details>
<!--------------------------------->


---

### 20. Authentication and Authorization in React

<details>
  <summary> Contents </summary>

**Login, Signup, JWT, Protected Routes, and Role-Based Access Control.**

This is one of the most important topics for Full Stack Developer because almost every real-world application needs authentication and access control.

We'll learn how to build a React authentication flow and understand how it connects to a Node.js backend.

</details>

<details>
  <summary> 1. <b> Authentication vs Authorization </b> </summary>

<br/>

**Authentication**: Verifies who the user is.

Example: A user enters an email and password to log in.

**Authorization**: Determines what an authenticated user is allowed to do.

Example:
- Admin can manage all users.
- Teacher can manage students.
- Student can view their own profile.

| Authentication	     | Authorization          |
|----------------------|------------------------|
| Who are you?	       | What can you access?   |
| Verifies identity	   | Checks permissions     |
| Login, password, OTP | Roles and permissions  |
| Happens first	       | Follows authentication |

> **Authentication verifies a user's identity**, whereas **authorization determines whether that user has permission to access a particular resource**.

---
</details>
<!--------------------------------->

<details>
  <summary> 2. <b> How authentication works in a Full Stack application </b> </summary>

<br/>

Imagine a user logging into a React application connected to Node.js and a database.

<img width="669" height="415" alt="image" src="https://github.com/user-attachments/assets/eb35c129-9daa-4a98-90df-421f98436cfa" />

Let's understand each step.
1. The user enters credentials into the React login form.
2. React sends a POST request to the backend.
3. Express validates the credentials against the database.
4. The server establishes a session or creates a JWT.
5. React uses the authentication result to update the UI.
6. Protected backend endpoints verify the session or token before returning sensitive data.

> Remember: Hiding a page in React is not enough to secure an application. The backend must enforce authorization too.


---
</details>
<!--------------------------------->

<details>
  <summary> 3. <b> What is JWT? </b> </summary>

<br/>

> JWT stands for **JSON Web Token**.

It is a compact, URL-safe token format commonly used to carry claims between systems.

A JWT has three parts: <br/>
**1. Header** <br/>
Contains token metadata, such as the signing algorithm and token type.

**2. Payload** <br/>
Contains claims such as user ID, role, and expiration time.

**3. Signature** <br/>
Used to verify that the token was signed with the expected secret or private key and has not been tampered with.

<img width="569" height="322" alt="image" src="https://github.com/user-attachments/assets/a77bb06a-9c26-4a75-ba29-b8821cc39975" />


Example of a decoded payload:
```json
{
  "userId": "101",
  "email": "rahul@example.com",
  "role": "admin",
  "exp": 1799999999
}
```

Imp: JWT payloads are generally encoded, not encrypted. Anyone who obtains the token can usually decode its payload. Never put passwords or other secrets inside it.

**How is a JWT generated?** <br/>
On the backend, a library such as jsonwebtoken can generate a token:

```js
const jwt = require("jsonwebtoken");

const token = jwt.sign(
  {
    userId: user._id,
    role: user.role,
  },
  process.env.JWT_SECRET,
  {
    expiresIn: "1h",
  }
);
```
Here:
- `userId` and `role` are payload claims.
- `JWT_SECRET` is the server-side signing secret.
- `expiresIn` controls token expiration.

The server must keep the signing secret private. Never place it in React code or a `VITE_` environment variable.

To verify a token on the backend:
```js
const decoded = jwt.verify(
  token,
  process.env.JWT_SECRET
);

console.log(decoded.userId);
```
If the token is invalid, tampered with, or expired, verification fails.


---
</details>
<!--------------------------------->

<details>
  <summary> 4. <b> What happens during Login and Signup? </b> </summary>

<br/>

**Signup flow**

When a new user registers:
1. React collects name, email, and password.
2. React sends the information to the backend.
3. Backend validates the input.
4. Backend checks whether the email already exists.
5. Backend hashes the password using a suitable password-hashing algorithm such as bcrypt or Argon2.
6. Backend stores the user and password hash in the database.
7. Backend responds with an appropriate success result.

Example password hashing with bcrypt:
```js
const bcrypt = require("bcrypt");

const hashedPassword = await bcrypt.hash(password, 12);
```
Note: **Never store plain-text passwords in the database.**


**Login flow**
1. User enters email and password.
2. Backend finds the user by email.
3. Backend compares the entered password with the stored hash.
4. If credentials are correct, backend establishes a session or issues an authentication token.
5. React updates the authentication UI.

Password verification:
```js
const isPasswordCorrect = await bcrypt.compare(
  password,
  user.password
);

if (!isPasswordCorrect) {
  return res.status(401).json({
    message: "Invalid email or password",
  });
}
```


---
</details>
<!--------------------------------->

<details>
  <summary> 5. <b> Where should JWT be stored? </b> </summary>

<br/>

| Storage	        | Characteristics                                                       |
|-----------------|-----------------------------------------------------------------------|
| Local Storage	  | Persistent, accessible to JavaScript                                  |
| Session Storage	| Usually cleared when the tab's session ends; accessible to JavaScript |
| HttpOnly Cookie	| JavaScript cannot directly read it                                    |
| In-memory state	| Not persistent across page reloads                                    |

**Recommended browser approach: For many traditional web applications, a Secure, HttpOnly, appropriately configured SameSite cookie is a good option for session or token credentials.

Why?
- `HttpOnly` prevents JavaScript from reading the cookie.
- `Secure` sends it only over HTTPS.
- `SameSite` helps control cross-site cookie sending.

Cookies still require appropriate CSRF protection depending on the application's architecture.

Local Storage is convenient, but malicious JavaScript running through an XSS vulnerability can read tokens stored there.

**Important security reminders**
- Never store passwords in browser storage.
- Never expose JWT signing secrets in frontend code.
- Use HTTPS in production.
- Validate and authorize requests on the backend.
- Use short-lived access credentials and a carefully designed refresh or session strategy.

---
</details>
<!--------------------------------->

<details>
  <summary> 6. <b> Implementing Authentication in React using Context API </b> </summary>

<br/>

Let's build a simple authentication system using React Context.

We'll use a demo login to understand the React side. T
his example simulates authentication; it does not securely authenticate real users.

**Step 1: Create AuthContext**

File: `src/context/AuthContext.jsx`
```jsx
import { createContext, useContext, useState } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = (userData) => {
    setUser(userData);
  };

  const logout = () => {
    setUser(null);
  };

  const isAuthenticated = Boolean(user);

  return (
    <AuthContext.Provider
      value={{
        user,
        login,
        logout,
        isAuthenticated,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```
Let's understand:
- `createContext()` creates a shared context.
- `AuthProvider` shares authentication state with child components.
- `login()` sets the user.
- `logout()` clears the user.
- `isAuthenticated` tells us whether a user is logged in.
- `useAuth()` makes the context easier to consume.

**Step 2: Wrap the application**

File: `src/main.jsx`
```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router";
import { AuthProvider } from "./context/AuthContext";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <AuthProvider>
      <App />
    </AuthProvider>
  </BrowserRouter>
);
```
If our project uses the older React Router DOM package, the router imports may instead come from `react-router-dom`.

**Step 3: Create Login component**

File: `src/components/Login.jsx`
```jsx
import { useState } from "react";
import { useAuth } from "../context/AuthContext";

function Login() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const { login } = useAuth();

  const handleSubmit = (e) => {
    e.preventDefault();

    // Demo only: replace with a real backend login request.
    if (
      email === "admin@example.com" &&
      password === "admin123"
    ) {
      login({
        name: "Rahul",
        email: email,
        role: "admin",
      });
    } else {
      alert("Invalid credentials");
    }
  };

  return (
    <div>
      <h2>Login</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="email"
          placeholder="Enter email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />

        <br /><br />

        <input
          type="password"
          placeholder="Enter password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />

        <br /><br />

        <button type="submit">Login</button>
      </form>
    </div>
  );
}

export default Login;
```
Demo credentials:
```text
Email: admin@example.com
Password: admin123
```

**Step 4: Create Dashboard component**

File: `src/components/Dashboard.jsx`
```jsx
import { useAuth } from "../context/AuthContext";

function Dashboard() {
  const { user, logout } = useAuth();

  return (
    <div>
      <h2>Welcome, {user.name}!</h2>

      <p>Email: {user.email}</p>
      <p>Role: {user.role}</p>

      <button onClick={logout}>
        Logout
      </button>
    </div>
  );
}

export default Dashboard;
```

**Step 5: Display Login or Dashboard**

File: `src/App.jsx`
```jsx
import Login from "./components/Login";
import Dashboard from "./components/Dashboard";
import { useAuth } from "./context/AuthContext";

function App() {
  const { isAuthenticated } = useAuth();

  return (
    <div>
      <h1>Authentication Demo</h1>

      {isAuthenticated ? <Dashboard /> : <Login />}
    </div>
  );
}

export default App;
```
Execution flow:
1. Initially, `user` is `null`, so the Login component appears.
2. Enter the demo credentials and click Login.
3. The `login()` function updates the user state.
4. React re-renders and displays Dashboard.
5. Click Logout to clear the user state and return to Login.

Remember: This demo loses authentication state on page refresh. In a real application, the backend must establish and validate a session or token.


---
</details>
<!--------------------------------->


<details>
  <summary> 7. <b> Protected Routes in React </b> </summary>

<br/>

A protected route is a route that only authenticated users can access.

For example:
- `/login` - accessible without login.
- `/dashboard` - requires authentication.
- `/profile` - requires authentication.
- `/admin` - requires an admin role.

Let's create a reusable ProtectedRoute component.

File: `src/components/ProtectedRoute.jsx`
```jsx
import { Navigate, Outlet } from "react-router";
import { useAuth } from "../context/AuthContext";

function ProtectedRoute() {
  const { isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

Configure routes

File: `src/App.jsx`
```jsx
import {
  Routes,
  Route,
  Navigate,
} from "react-router";

import Login from "./components/Login";
import Dashboard from "./components/Dashboard";
import ProtectedRoute from "./components/ProtectedRoute";

function App() {
  return (
    <Routes>
      <Route path="/login" element={<Login />} />

      <Route element={<ProtectedRoute />}>
        <Route path="/dashboard" element={<Dashboard />} />
      </Route>

      <Route path="/" element={<Navigate to="/dashboard" replace />} />
    </Routes>
  );
}

export default App;
```

How does `Outlet` work? <br/>
`Outlet` renders the matching child route inside the parent route.

Here, Dashboard is rendered only when `ProtectedRoute` allows access.

<img width="665" height="277" alt="image" src="https://github.com/user-attachments/assets/0a1f7d75-884d-4585-b670-47c443d51e19" />


---
</details>
<!--------------------------------->

<details>
  <summary> 8. <b> Role-Based Access Control (RBAC) </b> </summary>

<br/>

RBAC means **Role-Based Access Control**.

It gives users permissions according to their assigned roles.

Example:
| Role	  | Permissions                     |
|---------|---------------------------------|
| Admin	  | Manage users, view dashboard    |
| Teacher	| Manage students, view dashboard |
| Student	| View own profile                |

Let's implement a reusable role-based route.

**Step 1: Create RoleProtectedRoute**

File: `src/components/RoleProtectedRoute.jsx`
```jsx
import { Navigate, Outlet } from "react-router";
import { useAuth } from "../context/AuthContext";

function RoleProtectedRoute({ allowedRoles }) {
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
}

export default RoleProtectedRoute;
```

**Step 2: Create Admin page**

File: `src/components/Admin.jsx`
```jsx
function Admin() {
  return (
    <div>
      <h2>Admin Dashboard</h2>
      <p>Only administrators can access this page.</p>
    </div>
  );
}

export default Admin;
```

**Step 3: Add routes**

```js
import {
  Routes,
  Route,
  Navigate,
} from "react-router";

import Login from "./components/Login";
import Dashboard from "./components/Dashboard";
import Admin from "./components/Admin";
import ProtectedRoute from "./components/ProtectedRoute";
import RoleProtectedRoute from "./components/RoleProtectedRoute";

function App() {
  return (
    <Routes>
      <Route path="/login" element={<Login />} />

      <Route element={<ProtectedRoute />}>
        <Route path="/dashboard" element={<Dashboard />} />
      </Route>

      <Route element={<RoleProtectedRoute allowedRoles={["admin"]} />}>
        <Route path="/admin" element={<Admin />} />
      </Route>

      <Route path="/unauthorized" element={<h2>Access Denied</h2>} />

      <Route path="/" element={<Navigate to="/dashboard" replace />} />
    </Routes>
  );
}

export default App;
```
Now only `users` with the admin role can access /admin through this frontend route guard.

Imp: A frontend role check is only for user experience. A user can bypass frontend code or call an API directly. The backend must independently check roles and permissions.

---
</details>
<!--------------------------------->

<details>
  <summary> 9. <b> How authentication connects to Node.js and Express </b> </summary>

<br/>

This is where React and Node.js work together.

Let's understand the backend's responsibility.

**Login API example**

```js
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const router = express.Router();

// Assume User is your database model.

router.post("/login", async (req, res) => {
  try {
    const { email, password } = req.body;

    const user = await User.findOne({ email });

    if (!user) {
      return res.status(401).json({
        message: "Invalid credentials",
      });
    }

    const isValid = await bcrypt.compare(
      password,
      user.password
    );

    if (!isValid) {
      return res.status(401).json({
        message: "Invalid credentials",
      });
    }

    const token = jwt.sign(
      {
        userId: user._id,
        role: user.role,
      },
      process.env.JWT_SECRET,
      { expiresIn: "1h" }
    );

    res.json({
      message: "Login successful",
      token,
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role,
      },
    });
  } catch (error) {
    res.status(500).json({
      message: "Server error",
    });
  }
});

module.exports = router;
```
This example returns the JWT in JSON for learning purposes. In a browser application using cookies, the server would generally set an appropriately configured HttpOnly cookie instead.

**Authentication middleware**

Middleware checks whether a request is authenticated.
```js
const jwt = require("jsonwebtoken");

function authenticateToken(req, res, next) {
  const authHeader = req.headers.authorization;

  const token = authHeader?.startsWith("Bearer ")
    ? authHeader.slice(7)
    : null;

  if (!token) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  try {
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    req.user = decoded;

    next();
  } catch (error) {
    return res.status(401).json({
      message: "Invalid or expired token",
    });
  }
}

module.exports = authenticateToken;
```

**Authorization middleware**

Now check the user's role:
```js
function authorizeRoles(...allowedRoles) {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Access denied",
      });
    }

    next();
  };
}
```

Use the middleware:
```js
app.get(
  "/admin",
  authenticateToken,
  authorizeRoles("admin"),
  (req, res) => {
    res.json({
      message: "Welcome Admin!",
    });
  }
);
```

Remember the HTTP status codes:
| Status | Meaning                             |
|--------|-------------------------------------|
| 200	   | Successful request                  |
| 201	   | Resource created                    |
| 400	   | Bad request                         |
| 401	   | Unauthorized / not authenticated    |
| 403	   | Forbidden / insufficient permission |
| 404	   | Not found                           |
| 500	   | Internal server error               |

A common distinction:
- **401**: The request lacks valid authentication.
- **403**: The user is authenticated but does not have permission.

---
</details>
<!--------------------------------->

<details>
  <summary> 10. <b> How React sends authenticated API requests </b> </summary>

<br/>

For the learning example where the backend returns a bearer token, React can send it in an authorization header.

```js
const response = await fetch(
  "http://localhost:5000/admin",
  {
    headers: {
      Authorization: `Bearer ${token}`,
    },
  }
);
```

For a cookie-based authentication approach, the request might instead look like:
```js
const response = await fetch(
  "http://localhost:5000/admin",
  {
    credentials: "include",
  }
);
```
The backend must configure CORS credentials correctly and use suitable cookie settings.

> Authentication should be validated by the server on every protected request, not just when the user initially logs in.

---
</details>
<!--------------------------------->

<details>
  <summary> 11. <b> JWT vs Session-Based Authentication </b> </summary>

<br/>

| JWT authentication	                     | Session-based authentication                 |
|------------------------------------------|----------------------------------------------|
| Token contains claims	                   | Server stores session state                  |
| Often signed and verified by server	     | Server looks up session                      |
| Can be stateless for access verification | Usually requires session storage             |
| Token expiry must be handled	           | Session expiry must be handled               |
| Revocation requires a strategy	         | Session can often be invalidated server-side |

Neither approach is universally better. The correct choice depends on application architecture, security requirements, and operational needs.

---
</details>
<!--------------------------------->

<details>
  <summary> 12. <b> Common authentication mistakes </b> </summary>

<br/>

Avoid these mistakes in real projects:
1. Storing passwords as plain text.
2. Putting JWT secrets in frontend environment variables.
3. Trusting the role sent by the frontend.
4. Protecting React routes but forgetting backend authorization.
5. Storing sensitive tokens in Local Storage without considering XSS risks.
6. Forgetting token/session expiration and logout behavior.
7. Not validating user input on the backend.
8. Returning sensitive user information in API responses.

---
</details>
<!--------------------------------->

<details>
  <summary> 13. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is authentication?** <br/>
Ans: Authentication verifies the identity of a user using credentials such as email/password, OTP, or other authentication factors.

Q2. **What is authorization?** <br/>
Ans: Authorization determines what resources and operations an authenticated user is permitted to access.

Q3. **What is JWT?** <br/>
Ans: JWT stands for JSON Web Token. It is a compact token format containing claims that can be digitally signed and verified.

Q4. **What are the three parts of JWT?** <br/>
Ans: Header, Payload, and Signature.

Q5. **Is JWT encrypted?** <br/>
Ans: Not necessarily. <br/>
A typical signed JWT is encoded and signed, not encrypted. Its payload can be decoded, so sensitive information should not be stored in it.

Q6. **Why do we use bcrypt?** <br/>
Ans: Bcrypt is a password-hashing algorithm that helps store passwords securely rather than storing plain-text passwords.

Q7. **What is a protected route?** <br/>
Ans: A protected route restricts access to users who satisfy an authentication condition.

Q8. **What is RBAC?** <br/>
Ans: Role-Based Access Control assigns permissions based on roles such as Admin, Teacher, and Student.

Q9. **What is the difference between 401 and 403?** <br/>
Ans: 
- 401 means valid authentication is missing or has failed. 
- 403 means the request is understood, but the authenticated user lacks permission.

Q10. **Why is backend authorization necessary if React already protects routes?** <br/>
Ans: Frontend route protection can be bypassed. <br/>
Backend authorization ensures users cannot access protected resources simply by making direct API requests.

---
</details>
<!--------------------------------->

<details>
  <summary> 14. <b> Coding practice </b> </summary>

<br/>

#### Exercise 1 - Login Form

Create a React login form with:
- Email input.
- Password input.
- Submit button.
- Controlled components using `useState`.
- Basic validation.
- Error message for invalid credentials.

<details>
  <summary> Solution </summary>

File: `src/components/Login.jsx`
```jsx
import { useState } from "react";

function Login() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [success, setSuccess] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();

    setError("");
    setSuccess("");

    if (!email || !password) {
      setError("All fields are required");
      return;
    }

    if (!email.includes("@")) {
      setError("Please enter a valid email");
      return;
    }

    // Demo credentials only
    if (
      email === "admin@example.com" &&
      password === "admin123"
    ) {
      setSuccess("Login successful!");
    } else {
      setError("Invalid email or password");
    }
  };

  return (
    <div>
      <h2>Login Form</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="email"
          placeholder="Enter email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
        />

        <br /><br />

        <input
          type="password"
          placeholder="Enter password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />

        <br /><br />

        <button type="submit">Login</button>
      </form>

      {error && <p style={{ color: "red" }}>{error}</p>}

      {success && (
        <p style={{ color: "green" }}>{success}</p>
      )}
    </div>
  );
}

export default Login;
```
Test credentials:
```text
Email: admin@example.com
Password: admin123
```
Expected output:

<img width="667" height="100" alt="image" src="https://github.com/user-attachments/assets/cadf7e03-628f-4c86-bbf2-46cd14114032" />

Here:
1. `useState` stores the email and password.
2. `onChange` updates state whenever the user types.
3. `preventDefault()` prevents the browser's default form submission.
4. The validation checks the entered credentials.
5. React conditionally displays the error or success message.

Note: This is only a frontend demonstration. Real credentials must be verified by a backend.

</details>

---
####  Exercise 2 - Authentication Context

Create an `AuthContext` that:
- Stores the logged-in user.
- Provides `login()` and `logout()` functions.
- Exposes `isAuthenticated`.
- Makes authentication state available to multiple components.

<details>
  <summary> Solution </summary>

**Step 1: Create AuthContext**

File: `src/context/AuthContext.jsx`
```jsx
import {
  createContext,
  useContext,
  useState,
} from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = (userData) => {
    setUser(userData);
  };

  const logout = () => {
    setUser(null);
  };

  const isAuthenticated = Boolean(user);

  return (
    <AuthContext.Provider
      value={{
        user,
        login,
        logout,
        isAuthenticated,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```

**Step 2: Wrap the application**

File: `src/main.jsx`
```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { AuthProvider } from "./context/AuthContext";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <AuthProvider>
    <App />
  </AuthProvider>
);
```

**Step 3: Create a Login component**

File: `src/components/Login.jsx`
```jsx
import { useState } from "react";
import { useAuth } from "../context/AuthContext";

function Login() {
  const [email, setEmail] = useState("");
  const { login } = useAuth();

  const handleLogin = (e) => {
    e.preventDefault();

    login({
      name: "Rahul",
      email,
      role: "admin",
    });
  };

  return (
    <form onSubmit={handleLogin}>
      <h2>Login</h2>

      <input
        type="email"
        placeholder="Enter email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />

      <button type="submit">Login</button>
    </form>
  );
}

export default Login;
```

**Step 4: Create Dashboard**

File: `src/components/Dashboard.jsx`
```jsx
import { useAuth } from "../context/AuthContext";

function Dashboard() {
  const { user, logout } = useAuth();

  return (
    <div>
      <h2>Welcome, {user.name}!</h2>

      <p>Email: {user.email}</p>
      <p>Role: {user.role}</p>

      <button onClick={logout}>Logout</button>
    </div>
  );
}

export default Dashboard;
```

**Step 5: Display Login or Dashboard**

File: `src/App.jsx`
```jsx
import Login from "./components/Login";
import Dashboard from "./components/Dashboard";
import { useAuth } from "./context/AuthContext";

function App() {
  const { isAuthenticated } = useAuth();

  return (
    <div>
      <h1>Authentication System</h1>

      {isAuthenticated ? <Dashboard /> : <Login />}
    </div>
  );
}

export default App;
```

Expected behavior:

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/9937a6f0-b44e-4d7e-9cbd-4e8cb5f9de1e" />

Imp: Each component uses the same Context Provider, so they share the same user state. This example does not persist the session across refreshes.

</details>

---
####  Exercise 3 - Protected Routes

Create a `ProtectedRoute` component that:
- Checks whether the user is authenticated.
- Allows authenticated users to access `/dashboard`.
- Redirects unauthenticated users to `/login`.

<details>
  <summary> Solution </summary>

Requirement: Only authenticated users can access /dashboard.

We'll use React Router.

Install it if needed:
```bash
npm install react-router
```

**Step 1: Create ProtectedRoute**

File: `src/components/ProtectedRoute.jsx`
```jsx
import { Navigate, Outlet } from "react-router";
import { useAuth } from "../context/AuthContext";

function ProtectedRoute() {
  const { isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

**Step 2: Configure routes**

File: `src/App.jsx`
```jsx
import {
  Routes,
  Route,
  Navigate,
} from "react-router";

import Login from "./components/Login";
import Dashboard from "./components/Dashboard";
import ProtectedRoute from "./components/ProtectedRoute";

function App() {
  return (
    <Routes>
      <Route path="/login" element={<Login />} />

      <Route element={<ProtectedRoute />}>
        <Route
          path="/dashboard"
          element={<Dashboard />}
        />
      </Route>

      <Route
        path="/"
        element={<Navigate to="/dashboard" replace />}
      />
    </Routes>
  );
}

export default App;
```

**Step 3: Add BrowserRouter in `main.jsx`**

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router";
import { AuthProvider } from "./context/AuthContext";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <AuthProvider>
      <App />
    </AuthProvider>
  </BrowserRouter>
);
```

How it works:
- If the user is authenticated, `Outlet` renders Dashboard.
- If not authenticated, `Navigate` redirects to `/login`.
- `replace` prevents the protected location from remaining as the current browser history entry.

> `Outlet` renders nested routes, while `Navigate` performs a redirect.



</details>

---
####  Exercise 4 - Role-Based Access Control

Create a role-protected route:
- Admin can access `/admin`.
- Teacher can access `/teacher`.
- Student can access `/student`.
- Unauthenticated users go to `/login`.
- Authenticated users without the required role go to `/unauthorized`.

<details>
  <summary> Solution </summary>

**Step 1: Create RoleProtectedRoute**

File: `src/components/RoleProtectedRoute.jsx`
```jsx
import { Navigate, Outlet } from "react-router";
import { useAuth } from "../context/AuthContext";

function RoleProtectedRoute({ allowedRoles }) {
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
}

export default RoleProtectedRoute;
```

**Step 2: Create role-based pages**

`Admin.jsx`
```jsx
function Admin() {
  return <h2>Welcome to Admin Dashboard</h2>;
}

export default Admin;
```

`Teacher.jsx`
```jsx
function Teacher() {
  return <h2>Welcome to Teacher Dashboard</h2>;
}

export default Teacher;
```

`Student.jsx`
```jsx
function Student() {
  return <h2>Welcome to Student Dashboard</h2>;
}

export default Student;
```

**Step 3: Configure all routes**

File: `src/App.jsx`
```jsx
import {
  Routes,
  Route,
  Navigate,
} from "react-router";

import Login from "./components/Login";
import Admin from "./components/Admin";
import Teacher from "./components/Teacher";
import Student from "./components/Student";

import RoleProtectedRoute from "./components/RoleProtectedRoute";

function App() {
  return (
    <Routes>
      <Route path="/login" element={<Login />} />

      <Route
        element={<RoleProtectedRoute allowedRoles={["admin"]} />}
      >
        <Route path="/admin" element={<Admin />} />
      </Route>

      <Route
        element={<RoleProtectedRoute allowedRoles={["teacher"]} />}
      >
        <Route path="/teacher" element={<Teacher />} />
      </Route>

      <Route
        element={<RoleProtectedRoute allowedRoles={["student"]} />}
      >
        <Route path="/student" element={<Student />} />
      </Route>

      <Route
        path="/unauthorized"
        element={<h2>403 - Access Denied</h2>}
      />

      <Route
        path="/"
        element={<Navigate to="/login" replace />}
      />
    </Routes>
  );
}

export default App;
```

Expected behavior:
| Logged-in role | URL	      | Result            |
|----------------|------------|-------------------|
| Admin	         | `/admin`	  | Admin Dashboard   |
| Admin	         | `/teacher`	| Access Denied     |
| Teacher	       | `/teacher`	| Teacher Dashboard |
| Student	       | `/student`	| Student Dashboard |
| Student	       | `/admin`	  | Access Denied     |
| Not logged in	 | `/admin`	  | Redirect to Login |

> Remember: the backend must also verify these roles on every protected API request.

</details>

---
####  Exercise 5 - JWT Authentication Integration

Create a React login component that:
- Sends a POST request to `/api/auth/login`.
- Sends email and password.
- Handles loading, success, and error states.
- Handles the authentication response.
- Displays the logged-in user's name.

For the cookie-based approach, use `credentials: "include"` and a backend-managed HttpOnly cookie rather than exposing the credential to JavaScript.

<details>
  <summary> Solution </summary>

File: `src/components/Login.jsx`
```jsx
import { useState } from "react";

function Login() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const handleSubmit = async (e) => {
    e.preventDefault();

    setLoading(true);
    setError("");

    try {
      const response = await fetch(
        "http://localhost:5000/api/auth/login",
        {
          method: "POST",

          headers: {
            "Content-Type": "application/json",
          },

          credentials: "include",

          body: JSON.stringify({
            email,
            password,
          }),
        }
      );

      const data = await response.json();

      if (!response.ok) {
        throw new Error(
          data.message || "Login failed"
        );
      }

      setUser(data.user);
      setPassword("");
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  if (user) {
    return (
      <div>
        <h2>Welcome, {user.name}!</h2>
        <p>Email: {user.email}</p>
        <p>You are logged in.</p>
      </div>
    );
  }

  return (
    <div>
      <h2>Login</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="email"
          placeholder="Enter email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />

        <br /><br />

        <input
          type="password"
          placeholder="Enter password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />

        <br /><br />

        <button disabled={loading}>
          {loading ? "Logging in..." : "Login"}
        </button>
      </form>

      {error && (
        <p style={{ color: "red" }}>{error}</p>
      )}
    </div>
  );
}

export default Login;
```
How it works:
1. User enters email and password.
2. React sends a POST request.
3. The backend validates the credentials.
4. The backend sets an HttpOnly cookie.
5. React receives the user information.
6. React displays the user's name.

**Why `credentials: "include"`?** <br/>
It tells the browser to include eligible cookies in cross-origin requests and accept credentials from the response.

Our Express backend must configure CORS with the exact frontend origin and `credentials: true`, along with suitable cookie and CSRF protections.

Imp: This component demonstrates login only. A complete persistent authentication flow also needs a session-check or `/me` endpoint on page refresh, plus a logout endpoint that clears the cookie.




</details>

---
####  Exercise 6 - Backend Authentication

Using Node.js and Express, implement:
1. Signup API.
2. Password hashing using bcrypt.
3. Login API.
4. JWT generation.
5. Authentication middleware.
6. Protected /profile API.

<details>
  <summary> Solution </summary>

Now let's implement the backend authentication logic.

Install packages:
```bash
npm install express mongoose bcrypt jsonwebtoken dotenv cors cookie-parser
```

Suggested backend structure:
```text
backend/
├── models/
│   └── User.js
├── middleware/
│   └── authMiddleware.js
├── routes/
│   └── authRoutes.js
├── .env
└── server.js
```

**Step 1: Create User model**

File: `models/User.js`
```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
  },

  email: {
    type: String,
    required: true,
    unique: true,
  },

  password: {
    type: String,
    required: true,
    select: false,
  },

  role: {
    type: String,
    enum: ["admin", "teacher", "student"],
    default: "student",
  },
});

module.exports = mongoose.model("User", userSchema);
```
`select: false` helps prevent the password hash from being included in ordinary Mongoose queries.


**Step 2: Configure environment variables**

File: `.env`
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/auth_demo
JWT_SECRET=replace_with_a_long_random_secret
FRONTEND_URL=http://localhost:5173
NODE_ENV=development
```
Use a strong random secret and never commit `.env` to Git.


**Step 3: Create authentication routes**

File: `routes/authRoutes.js`
```js
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const User = require("../models/User");

const router = express.Router();

const cookieOptions = {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  path: "/",
  maxAge: 60 * 60 * 1000,
};

// SIGNUP
router.post("/signup", async (req, res) => {
  try {
    const { name, email, password } = req.body;

    if (!name || !email || !password) {
      return res.status(400).json({
        message: "All fields are required",
      });
    }

    if (password.length < 8) {
      return res.status(400).json({
        message: "Password must be at least 8 characters",
      });
    }

    const existingUser = await User.findOne({ email });

    if (existingUser) {
      return res.status(409).json({
        message: "Email already registered",
      });
    }

    const hashedPassword = await bcrypt.hash(password, 12);

    const user = await User.create({
      name,
      email,
      password: hashedPassword,
    });

    res.status(201).json({
      message: "Signup successful",
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role,
      },
    });
  } catch (error) {
    res.status(500).json({
      message: "Server error",
    });
  }
});

// LOGIN
router.post("/login", async (req, res) => {
  try {
    const { email, password } = req.body;

    const user = await User.findOne({ email }).select("+password");

    if (!user) {
      return res.status(401).json({
        message: "Invalid email or password",
      });
    }

    const isValid = await bcrypt.compare(
      password,
      user.password
    );

    if (!isValid) {
      return res.status(401).json({
        message: "Invalid email or password",
      });
    }

    const token = jwt.sign(
      {
        userId: user._id.toString(),
        role: user.role,
      },
      process.env.JWT_SECRET,
      {
        expiresIn: "1h",
      }
    );

    res.cookie("accessToken", token, cookieOptions);

    res.json({
      message: "Login successful",
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role,
      },
    });
  } catch (error) {
    res.status(500).json({
      message: "Server error",
    });
  }
});

// LOGOUT
router.post("/logout", (req, res) => {
  res.clearCookie("accessToken", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
  });

  res.json({
    message: "Logged out successfully",
  });
});

module.exports = router;
```

**Step 4: Create authentication middleware**

File: `middleware/authMiddleware.js`
```js
const jwt = require("jsonwebtoken");

function authenticateToken(req, res, next) {
  const token = req.cookies.accessToken;

  if (!token) {
    return res.status(401).json({
      message: "Please login first",
    });
  }

  try {
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    req.user = decoded;

    next();
  } catch (error) {
    return res.status(401).json({
      message: "Invalid or expired token",
    });
  }
}

function authorizeRoles(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Access denied",
      });
    }

    next();
  };
}

module.exports = {
  authenticateToken,
  authorizeRoles,
};
```

**Step 5: Create the Express server**

File: `server.js`
```js
require("dotenv").config();

const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");
const cookieParser = require("cookie-parser");

const authRoutes = require("./routes/authRoutes");

const {
  authenticateToken,
  authorizeRoles,
} = require("./middleware/authMiddleware");

const User = require("./models/User");

const app = express();

app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true,
}));

app.use(express.json());
app.use(cookieParser());

app.use("/api/auth", authRoutes);

// Get logged-in user
app.get(
  "/api/auth/me",
  authenticateToken,
  async (req, res) => {
    const user = await User.findById(req.user.userId);

    if (!user) {
      return res.status(401).json({
        message: "User no longer exists",
      });
    }

    res.json({
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role,
      },
    });
  }
);

// Protected profile
app.get(
  "/api/profile",
  authenticateToken,
  async (req, res) => {
    const user = await User.findById(req.user.userId);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.json({
      message: "Profile accessed successfully",
      user: {
        name: user.name,
        email: user.email,
        role: user.role,
      },
    });
  }
);

// Admin-only route
app.get(
  "/api/admin",
  authenticateToken,
  authorizeRoles("admin"),
  (req, res) => {
    res.json({
      message: "Welcome Admin!",
    });
  }
);

mongoose
  .connect(process.env.MONGO_URI)
  .then(() => {
    console.log("MongoDB connected");

    app.listen(process.env.PORT, () => {
      console.log(
        `Server running on port ${process.env.PORT}`
      );
    });
  })
  .catch((error) => {
    console.error("Database connection failed:", error);
    process.exit(1);
  });
```

Important production considerations:
- Add CSRF protection for cookie-based authentication, especially if you use cross-site cookies.
- Validate email format and request size on the backend.
- Handle duplicate email database errors safely.
- Add login rate limiting.
- Use HTTPS in production.
- Consider refresh sessions, token revocation, and password reset workflows.
- Validate authorization against current server-side user permissions when needed.


</details>

---
#### Exercise 7 - Predict the Output

What will this component display?
```js
function Dashboard() {
  const [user, setUser] = useState(null);

  return (
    <div>
      {user ? (
        <h2>Welcome {user.name}</h2>
      ) : (
        <h2>Please Login</h2>
      )}
    </div>
  );
}
```
Explain why?

<details>
  <summary> Solution </summary>

<img width="622" height="127" alt="image" src="https://github.com/user-attachments/assets/2938e720-65e6-4211-8679-54e0cb8c613f" />

Why? <br/>

**Step 1**:
```js
const [user, setUser] = useState(null);
```
Initially, `user` is null.

**Step 2**:
```js
user ? <h2>Welcome {user.name}</h2> : <h2>Please Login</h2>
```
JavaScript evaluates the ternary condition.

**Step 3**: <br/>
`null` is a falsy value, so React renders the second branch:
```js
<h2>Please Login</h2>
```

If we later execute:
```js
setUser({ name: "Rahul" });
```

The component re-renders and displays:
```text
Welcome Rahul
```
</details>

---
</details>
<!--------------------------------->

<details>
  <summary> 15. <b> Quiz: Authentication and Authorization </b> </summary>

<br/>

Q1. What does **authentication** verify?
- [ ] A. User permissions
- [x] B. **User identity**
- [ ] C. Database records
- [ ] D. API response

> ***Authentication verifies who the user is.***

Q2. What does **authorization** determine?
- [ ] A. User identity
- [ ] B. Password hash
- [x] C. **Access permissions**
- [ ] D. JWT encoding

> ***Authorization determines what an authenticated user can access.***

Q3. What are the **three parts of JWT**?
- [x] A. **Header, Payload, Signature**
- [ ] B. Username, Password, Token
- [ ] C. Request, Response, Middleware
- [ ] D. Access, Refresh, Session

> ***A JWT consists of Header, Payload, and Signature.***

Q4. Is a normal signed JWT payload encrypted?
- [ ] A. Always
- [x] B. **No, it is generally encoded and signed**
- [ ] C. Only in React
- [ ] D. Only in Node.js

> ***A signed JWT is not necessarily encrypted. Do not place secrets in its payload.***

Q5. **Why is bcrypt used?**
- [ ] A. API routing
- [x] B. **Password hashing**
- [ ] C. React navigation
- [ ] D. Database indexing

> ***Bcrypt hashes passwords so plain-text passwords do not need to be stored.***

Q6. **What does a ProtectedRoute do?**
- [ ] A. Creates a database
- [x] B. **Restricts route access**
- [ ] C. Hashes passwords
- [ ] D. Generates JWT

> ***It checks authentication before rendering protected route content.***

Q7. What does **HTTP 401** mean?
- [ ] A. Access denied despite authentication
- [x] B. **Authentication is missing or invalid**
- [ ] C. Resource created
- [ ] D. Server success

> ***401 indicates an authentication problem.***

Q8. What does **HTTP 403** mean?
- [ ] A. Invalid JSON
- [ ] B. Server error
- [x] C. **Authenticated user lacks permission**
- [ ] D. Successful login

> ***403 means the user is forbidden from accessing the resource.***

Q9. **Where should backend JWT signing secrets be stored**?
- [ ] A. React component
- [ ] B. Local Storage
- [x] C. **Server-side environment/configuration**
- [ ] D. HTML file

> ***Signing secrets must remain on the server.***

Q10. **Is React route protection enough to secure an API**?
- [ ] A. Yes
- [x] B. **No, backend authorization is also required**
- [ ] C. Only for Admin
- [ ] D. Only with Context

> ***Users can bypass frontend controls and call APIs directly. The backend must enforce security.***


**Quick Recap**

| Concept	        | Key point                           |
|-----------------|-------------------------------------|
| Authentication	| Verifies identity                   |
| Authorization	  | Checks permissions                  |
| JWT	            | Header + Payload + Signature        |
| bcrypt	        | Password hashing                    |
| AuthContext	    | Shares login state                  |
| ProtectedRoute	| Restricts route access              |
| RBAC	          | Role-based permissions              |
| 401	            | Authentication failure              |
| 403	            | Permission denied                   |
| HttpOnly cookie	| Not readable by frontend JavaScript |
| Middleware	    | Checks requests on the backend      |


</details>
<!------------------------>


---


