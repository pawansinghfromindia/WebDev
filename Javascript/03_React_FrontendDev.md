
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

#### Exercise 1 - Basic Routing

Create Home, About and Contact components. <br/>
Configure routes for `/`, `/about` and `/contact`.


#### Exercise 2 - Navigation Menu

Create a Navbar using Link or NavLink. Add Home, Students and About links. <br/>
Highlight the active route.


#### Exercise 3 - Dynamic Routing

Create `/students/:id`. Use useParams to display the student ID from the URL.


#### Exercise 4 - Programmatic Navigation

Create a Login component. <br/>
When the user clicks Login, navigate to `/dashboard` using useNavigate.


#### Exercise 5 - Nested Routing

Create a Dashboard layout with Profile and Settings child routes. <br/>
Display the child page using Outlet.


#### Exercise 6 - Protected Route

Create a ProtectedRoute component. Redirect unauthenticated users to `/login` and allow authenticated users to see Dashboard.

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


</details>
<!-------------------------------->

---

### 15. API Integration in React using Fetch and Axios.

<details>
  <summary> 1. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 2. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 3. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 4. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 5. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 6. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 7. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 8. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 9. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 10. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->

<details>
  <summary> 11. <b>  </b> </summary>

<br/>



---
</details>
<!-------------------------------->
