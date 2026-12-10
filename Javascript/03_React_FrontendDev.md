
## React - Frontend Development

<img width="250" height="80" alt="image" src="https://github.com/user-attachments/assets/aff8686e-5212-41c5-b2f8-8e74c4ceabe8" />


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

> ***React is a JavaScript library, not a programming language**.

---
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

#### Exercise 3 - Project structure

Answer these questions:
1. What is the purpose of `main.jsx`?  <br/>
Ans: 

2. What is the purpose of `App.jsx`?  <br/>
Ans: 

3. Where are installed packages stored?  <br/>
Ans: 

4. Which command starts the Vite development server?  <br/>
Ans: 

5. Which command creates a production build?  <br/>
Ans: 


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

---
</details>
<!------------------------------->


---

### 3. React Components in Depth - Functional Components, Props, Reusability, and Component Communication.



<details>
  <summary> 1. <b> </b> </summary>

<br/>

---
</details>
<!------------------------------->


<details>
  <summary> 1. <b> </b> </summary>

<br/>

---
</details>
<!------------------------------->


<details>
  <summary> 1. <b> </b> </summary>

<br/>

---
</details>
<!------------------------------->

