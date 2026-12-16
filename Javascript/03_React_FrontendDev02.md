### 21. Testing React Applications: Jest, React Testing Library, unit testing, component testing, mocking API calls, and debugging.

<details>
  <summary> Testing React Applications </summary>

Testing is an important Full Stack Developer topic. <br/>
It helps us verify that React components behave correctly, catch bugs early, and avoid breaking existing features when code changes.

Since our React projects use Vite, we'll focus on Vitest + React Testing Library.

</details>

<details>
  <summary> 1. <b> What is testing? </b> </summary>

<br/>

> Testing means **checking whether your code produces the expected result under specific conditions.**

Imagine we build a counter component:
- Initial count should be 0.
- Clicking Increase should change it to 1.
- Clicking Decrease should change it back to 0.

Instead of manually checking this every time, we can write automated tests.

**Types of software testing**
| Type	                  | What it tests	                  | Example             |
|-------------------------|---------------------------------|---------------------|
| **Unit testing**	      | A small unit of code	          | A utility function  |
| **Component testing**	  | A UI component	                | React Counter       |
| **Integration testing**	| Multiple parts working together | Form + validation   |
| **End-to-end (E2E)**	  | Complete user workflow	        | Login and dashboard |

Unit tests focus on individual pieces; <br/>
integration tests check how pieces work together; <br/>
E2E tests simulate real user workflows through the application.

---
</details>
<!----------------------------->

<details>
  <summary> 2. <b> Jest vs Vitest </b> </summary>

<br/>

Both are JavaScript testing frameworks.

<img width="147" height="147" alt="image" src="https://github.com/user-attachments/assets/604b0171-aa01-4156-8f28-0e8f7a1c104b" />

**Vitest** <br/>
Recommended for Vite projects <br/>
Fast testing framework designed to work closely with Vite.

---

<img width="147" height="147" alt="image" src="https://github.com/user-attachments/assets/6c46cae0-1d3d-402f-805c-85265ae66999" />

**Jest** <br/>
Popular JavaScript testing framework used across many projects.



For our Vite-based React application, we'll use Vitest.

---
</details>
<!----------------------------->

<details>
  <summary> 3. <b> Install testing libraries </b> </summary>

<br/>

Open React project in VS Code and run:
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**What does each package do?**
| Package	                      | Purpose                                      |
|-------------------------------|----------------------------------------------|
| `vitest`	                    | Runs tests                                   |
| `@testing-library/react`	    | Renders React components for testing         |
| `@testing-library/jest-dom`	  | Provides readable DOM assertions             |
| `@testing-library/user-event`	| Simulates user interactions                  |
| `jsdom`                       | Provides a simulated browser DOM environment |


---
</details>
<!----------------------------->

<details>
  <summary> 4. <b> Configure Vitest in Vite </b> </summary>

<br/>

Open `vite.config.js` and configure it:
```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  test: {
    environment: "jsdom",
    setupFiles: "./src/setupTests.js",
    globals: true,
  },
});
```

Create this file:

`src/setupTests.js`
```js
import "@testing-library/jest-dom/vitest";
```
This makes useful assertions available, such as:
```js
expect(element).toBeInTheDocument();
expect(button).toBeDisabled();
expect(input).toHaveValue("Rahul");
```


---
</details>
<!----------------------------->

<details>
  <summary> 5. <b> Writing our first test </b> </summary>

<br/>

Let's create a simple function.

`src/utils.js`
```js
export function add(a, b) {
  return a + b;
}
```
Now create:

`src/utils.test.js`
```js
import { describe, it, expect } from "vitest";
import { add } from "./utils";

describe("add function", () => {
  it("should add two numbers", () => {
    expect(add(10, 20)).toBe(30);
  });
});
```
Let's understand the testing syntax
- `describe()` groups related tests.
- `it()` defines one test case. `test()` is an alternative.
- `expect()` checks the result.
- `toBe()` compares the expected value.

The test checks whether adding 10 and 20 returns 30.



---
</details>
<!----------------------------->


<details>
  <summary> 6. <b> Test a React component </b> </summary>

<br/>

Let's create a Counter component.

`src/Counter.jsx`
```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrease
      </button>
    </div>
  );
}

export default Counter;
```

Now create `src/Counter.test.jsx`:
```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import Counter from "./Counter";

describe("Counter Component", () => {
  it("should display initial count", () => {
    render(<Counter />);

    expect(
      screen.getByText("Count: 0")
    ).toBeInTheDocument();
  });

  it("should increase count when clicked", async () => {
    const user = userEvent.setup();

    render(<Counter />);

    await user.click(
      screen.getByRole("button", { name: "Increase" })
    );

    expect(
      screen.getByText("Count: 1")
    ).toBeInTheDocument();
  });

  it("should decrease count when clicked", async () => {
    const user = userEvent.setup();

    render(<Counter />);

    await user.click(
      screen.getByRole("button", { name: "Decrease" })
    );

    expect(
      screen.getByText("Count: -1")
    ).toBeInTheDocument();
  });
});
```

How does this work?
1. `render()` renders the React component in the simulated DOM.
2. `screen` helps find elements on the screen.
3. `getByRole()` finds an element using its accessible role and name.
4. `userEvent.setup()` creates a simulated user.
5. `user.click()` performs a click.
6. `expect()` checks whether the expected UI appears.

Imp: We test what the user can see and do, rather than inspecting React's internal state.

---
</details>
<!----------------------------->

<details>
  <summary> 7. <b> Important React Testing Library queries </b> </summary>

<br/>

We need to know these methods because they are frequently used in interviews and practical tests.
| Query	                   | Purpose                                       |
|--------------------------|-----------------------------------------------|
| `getByRole()`            | Finds an element by accessible role           |
| `getByText()`            | Finds an element by visible text              |
| `getByLabelText()`	     | Finds an input through its label              |
| `getByPlaceholderText()` | Finds an input by placeholder                 |
| `queryByText()`	         | Returns null if the element doesn't exist     |
| `findByText()`	         | Waits for an element to appear asynchronously |

Example
```js
render(<button>Login</button>);

// Finds the button
screen.getByRole("button", { name: "Login" });

// Finds text
screen.getByText("Login");
```

**Difference between `getBy`, `queryBy` and `findBy`:**
- `getBy` throws an error if the element isn't found.
- `queryBy` returns null if it isn't found.
- `findBy` returns a Promise and waits for an element to appear.

Use `findBy` when testing asynchronous UI updates.


---
</details>
<!----------------------------->

<details>
  <summary> 8. <b> Testing a React form </b> </summary>

<br/>

Let's test a login form.

`src/Login.jsx`
```jsx
import { useState } from "react";

function Login() {
  const [email, setEmail] = useState("");
  const [message, setMessage] = useState("");

  function handleSubmit(e) {
    e.preventDefault();

    if (!email) {
      setMessage("Email is required");
    } else {
      setMessage("Login successful");
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <button type="submit">Login</button>

      {message && <p>{message}</p>}
    </form>
  );
}

export default Login;
```

`src/Login.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import Login from "./Login";

describe("Login Component", () => {
  it("should show validation error", async () => {
    const user = userEvent.setup();

    render(<Login />);

    await user.click(
      screen.getByRole("button", { name: "Login" })
    );

    expect(
      screen.getByText("Email is required")
    ).toBeInTheDocument();
  });

  it("should show success message", async () => {
    const user = userEvent.setup();

    render(<Login />);

    await user.type(
      screen.getByLabelText("Email"),
      "rahul@gmail.com"
    );

    await user.click(
      screen.getByRole("button", { name: "Login" })
    );

    expect(
      screen.getByText("Login successful")
    ).toBeInTheDocument();
  });
});
```
Here we test two different user scenarios:
1. User clicks Login without entering an email.
2. User enters an email and clicks Login.

This is a simple example of component testing and user interaction testing.

---
</details>
<!----------------------------->

<details>
  <summary> 9. <b> Mocking API calls </b> </summary>

<br/>

In real React applications, components often fetch data from APIs.

During testing, you might not want to call a real backend every time. Instead, you can mock the API response.

A mock replaces a real function with a controlled test version.

For example:
```js
import { vi, expect, it } from "vitest";

it("should mock an API function", async () => {
  const fetchUsers = vi.fn().mockResolvedValue([
    { id: 1, name: "Rahul" },
    { id: 2, name: "Amit" },
  ]);

  const users = await fetchUsers();

  expect(fetchUsers).toHaveBeenCalled();
  expect(users).toHaveLength(2);
  expect(users[0].name).toBe("Rahul");
});
```

**Mocking an API module in a React component**

Suppose we have: `src/userService.js`
```js
export async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}
```

`src/Users.jsx`
```jsx
import { useEffect, useState } from "react";
import { getUsers } from "./userService";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function loadUsers() {
      try {
        const data = await getUsers();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default Users;
```

Now test the success case:

`src/Users.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect, vi } from "vitest";
import { beforeEach } from "vitest";
import Users from "./Users";
import { getUsers } from "./userService";

vi.mock("./userService", () => ({
  getUsers: vi.fn(),
}));

describe("Users Component", () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it("should display users after loading", async () => {
    getUsers.mockResolvedValue([
      { id: 1, name: "Rahul" },
      { id: 2, name: "Amit" },
    ]);

    render(<Users />);

    expect(screen.getByText("Loading..."))
      .toBeInTheDocument();

    expect(await screen.findByText("Rahul"))
      .toBeInTheDocument();

    expect(screen.getByText("Amit"))
      .toBeInTheDocument();
  });

  it("should display an error when API fails", async () => {
    getUsers.mockRejectedValue(
      new Error("Network failed")
    );

    render(<Users />);

    expect(await screen.findByText("Network failed"))
      .toBeInTheDocument();
  });
});
```

Notice that we test both success and failure scenarios. This makes the test more useful than checking only whether the component renders.


---
</details>
<!----------------------------->

<details>
  <summary> 10. <b> Run our tests </b> </summary>

<br/>

Add a test script to the `scripts` section of our `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

Run these commands in the VS Code terminal:
```bash
npm run test
```

Runs Vitest in watch mode.
```bash
npm run test:run
```

Runs tests once and exits.

<img width="770" height="250" alt="image" src="https://github.com/user-attachments/assets/03668748-a611-40e6-a8ae-e65fa584b56a" />


---
</details>
<!----------------------------->

<details>
  <summary> 11. <b> Questions and Answers </b> </summary>

<br/>

Q1. **What is React Testing Library?** <br/>
Ans: It is a testing library that helps test React components from the user's perspective by interacting with the rendered UI.

Q2. **What is Vitest?** <br/>
Ans: Vitest is a JavaScript testing framework that integrates with Vite and provides features such as test runners, assertions, mocking and coverage.

Q3. **What is mocking?** <br/>
Mocking means replacing a real dependency or function with a controlled fake implementation during testing.

Q4. **What is the difference between unit testing and integration testing?** <br/>
Ans: Unit testing checks individual pieces of code, <br/>
while integration testing checks whether multiple pieces work together correctly.

Q5. **What is the difference between` getByText` and `findByText`?** <br/>
Ans: 
- `getByText` searches immediately and throws if no match exists. 
- `findByText` waits asynchronously for an element to appear.

Q6. **Why should we test user behavior instead of implementation details?** <br/>
Ans: Because users interact with visible behavior, not internal state variables or implementation choices. Behavior-focused tests are generally more resilient to refactoring.

Q7. **What is code coverage?** <br/>
Ans: Code coverage measures how much of the source code is executed by tests. High coverage alone does not guarantee good tests.

Q8. **What is the purpose of `beforeEach()`?** <br/>
Ans: It runs setup logic before each test in a test suite, such as resetting mocks or preparing test data.

---
</details>
<!----------------------------->

<details>
  <summary> 12. <b> Coding practice  </b> </summary>


#### Exercise 1 - Counter Testing

Create a Counter component with:
- Initial count = 0.
- Increase button.
- Decrease button.
- Reset button.

Write tests to verify all three buttons work correctly.

<details>
  <summary> Solution </summary>

1. Counter component

`src/Counter.jsx`
```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrease
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

2. Test the Counter
   
`src/Counter.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import Counter from "./Counter";

describe("Counter Component", () => {
  it("should display initial count as zero", () => {
    render(<Counter />);

    expect(screen.getByText("Count: 0"))
      .toBeInTheDocument();
  });

  it("should increase count", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(
      screen.getByRole("button", { name: "Increase" })
    );

    expect(screen.getByText("Count: 1"))
      .toBeInTheDocument();
  });

  it("should decrease count", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(
      screen.getByRole("button", { name: "Decrease" })
    );

    expect(screen.getByText("Count: -1"))
      .toBeInTheDocument();
  });

  it("should reset count to zero", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(
      screen.getByRole("button", { name: "Increase" })
    );

    await user.click(
      screen.getByRole("button", { name: "Reset" })
    );

    expect(screen.getByText("Count: 0"))
      .toBeInTheDocument();
  });
});
```

Expected result:
```
4 tests passed
```
Why?  <br/>
We verify the initial value and each of the three button actions.

</details>

---
#### Exercise 2 - Login Form Testing

Create a login form with:
- Email input.
- Password input.
- Login button.

Write tests to check:
1. Empty email displays an error.
2. Empty password displays an error.
3. Valid inputs display a success message.

<details>
  <summary> Solution </summary>

1. Login component

`src/Login.jsx`
```jsx
import { useState } from "react";

function Login() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [message, setMessage] = useState("");

  function handleSubmit(e) {
    e.preventDefault();

    if (!email) {
      setMessage("Email is required");
      return;
    }

    if (!password) {
      setMessage("Password is required");
      return;
    }

    setMessage("Login successful");
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />

      <button type="submit">Login</button>

      {message && <p>{message}</p>}
    </form>
  );
}

export default Login;
```

2. Login tests

`src/Login.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import Login from "./Login";

describe("Login Component", () => {
  it("should show email validation error", async () => {
    const user = userEvent.setup();

    render(<Login />);

    await user.click(
      screen.getByRole("button", { name: "Login" })
    );

    expect(screen.getByText("Email is required"))
      .toBeInTheDocument();
  });

  it("should show password validation error", async () => {
    const user = userEvent.setup();

    render(<Login />);

    await user.type(
      screen.getByLabelText("Email"),
      "rahul@gmail.com"
    );

    await user.click(
      screen.getByRole("button", { name: "Login" })
    );

    expect(screen.getByText("Password is required"))
      .toBeInTheDocument();
  });

  it("should show success message with valid inputs", async () => {
    const user = userEvent.setup();

    render(<Login />);

    await user.type(
      screen.getByLabelText("Email"),
      "rahul@gmail.com"
    );

    await user.type(
      screen.getByLabelText("Password"),
      "123456"
    );

    await user.click(
      screen.getByRole("button", { name: "Login" })
    );

    expect(screen.getByText("Login successful"))
      .toBeInTheDocument();
  });
});
```
**`3 tests passed`**

> We use `getByLabelText()` because it finds form inputs through their associated labels. This also encourages accessible form design.

</details>

---
#### Exercise 3 - Props Testing

Create a Student component that receives:
```js
{
  name: "Rahul",
  age: 22,
  course: "Computer Science"
}
```
Write a test to verify that all three values appear on the screen.

<details>
  <summary> Solution </summary>

1. Student component

`src/Student.jsx`
```jsx
function Student({ name, age, course }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Course: {course}</p>
    </div>
  );
}

export default Student;
```

2. Student test

`src/Student.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import Student from "./Student";

describe("Student Component", () => {
  it("should display student information", () => {
    render(
      <Student
        name="Rahul"
        age={22}
        course="Computer Science"
      />
    );

    expect(screen.getByText("Rahul"))
      .toBeInTheDocument();

    expect(screen.getByText("Age: 22"))
      .toBeInTheDocument();

    expect(screen.getByText("Course: Computer Science"))
      .toBeInTheDocument();
  });
});
```
`1 test passed`

> Props testing verifies that a component correctly displays the data passed by its parent.

</details>

---
#### Exercise 4 - Conditional Rendering

Create a component that displays:
- `"Please Login"` when the user is logged out.
- `"Welcome Rahul"` when the user is logged in.

Write tests for both conditions.

<details>
  <summary> Solution </summary>

1. Dashboard component

`src/Dashboard.jsx`
```jsx
function Dashboard({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? (
        <h2>Welcome Rahul</h2>
      ) : (
        <h2>Please Login</h2>
      )}
    </div>
  );
}

export default Dashboard;
```

2. Dashboard test

`src/Dashboard.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import Dashboard from "./Dashboard";

describe("Dashboard Component", () => {
  it("should show login message when user is logged out", () => {
    render(<Dashboard isLoggedIn={false} />);

    expect(screen.getByText("Please Login"))
      .toBeInTheDocument();
  });

  it("should show welcome message when user is logged in", () => {
    render(<Dashboard isLoggedIn={true} />);

    expect(screen.getByText("Welcome Rahul"))
      .toBeInTheDocument();
  });
});
```
`2 tests passed`

> We test both branches of the conditional rendering logic. This helps ensure both possible UI states work correctly.

</details>

---
#### Exercise 5 - API Testing

Create a Users component that fetches user information.

Write tests for:
1. Loading message.
2. Successful API response.
3. Failed API response.

Use mocked API calls rather than depending on a live backend.

<details>
  <summary> Solution </summary>

1. API service

`src/userService.js`
```js
export async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}
```

2. Users component

`src/Users.jsx`
```jsx
import { useEffect, useState } from "react";
import { getUsers } from "./userService";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function loadUsers() {
      try {
        const data = await getUsers();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>{error}</p>;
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

3. API tests

`src/Users.test.jsx`
```jsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect, vi, beforeEach } from "vitest";
import { getUsers } from "./userService";
import Users from "./Users";

vi.mock("./userService", () => ({
  getUsers: vi.fn(),
}));

describe("Users Component", () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it("should display loading message", async () => {
    let resolveRequest;

    getUsers.mockReturnValue(
      new Promise((resolve) => {
        resolveRequest = resolve;
      })
    );

    render(<Users />);

    expect(screen.getByText("Loading..."))
      .toBeInTheDocument();

    resolveRequest([
      { id: 1, name: "Rahul" },
    ]);

    expect(await screen.findByText("Rahul"))
      .toBeInTheDocument();
  });

  it("should display users after successful API response", async () => {
    getUsers.mockResolvedValue([
      { id: 1, name: "Rahul" },
      { id: 2, name: "Amit" },
    ]);

    render(<Users />);

    expect(await screen.findByText("Rahul"))
      .toBeInTheDocument();

    expect(screen.getByText("Amit"))
      .toBeInTheDocument();
  });

  it("should display error when API request fails", async () => {
    getUsers.mockRejectedValue(
      new Error("Network failed")
    );

    render(<Users />);

    expect(await screen.findByText("Network failed"))
      .toBeInTheDocument();
  });
});
```
`3 tests passed`

Let's understand the important mocking methods
| Method	              | Meaning                                |
|-----------------------|----------------------------------------|
| `vi.fn()`	            | Creates a mock function                |
| `vi.mock()`	          | Mocks a module                         |
| `mockResolvedValue()`	| Makes a mock return a resolved Promise |
| `mockRejectedValue()`	| Makes a mock return a rejected Promise |
| `vi.clearAllMocks()`	| Clears recorded mock calls             |

Why do we mock the API? <br/>
Because we want predictable tests without depending on a real backend, network connection, or external service.

</details>

---
</details>
<!----------------------------->


<details>
  <summary> 13. <b> Quiz: Testing </b> </summary>

<br/>

Q1. **Which testing framework is particularly suitable for Vite projects**?
- [ ] A. Mocha
- [x] B. **Vitest**
- [ ] C. Selenium
- [ ] D. Cypress

> ***Vitest integrates closely with Vite and provides a fast test runner.***

Q2. **Which method renders a React component in React Testing Library**?
- [ ] A. `mountDOM()`
- [ ] B. `createRoot()`
- [x] C. **`render()`**
- [ ] D. `useRender()`

> ***`render()` mounts the component into a test DOM.***

Q3. **Which query waits for an element to appear asynchronously**?
- [ ] A. `getByText`
- [ ] B. `queryByText`
- [x] C. **`findByText`**
- [ ] D. `getByRole`

> ***`findByText` returns a Promise and waits for the element to appear.***

Q4. **What is the purpose of `vi.fn()`**?
- [x] A. **Create a mock function**8
- [ ] B. Render a component
- [ ] C. Create React state
- [ ] D. Start a server

> ***`vi.fn()` creates a mock function that can track calls and return controlled values.***

Q5. **What does `jsdom` provide**?
- [ ] A. A database
- [x] B. **A simulated browser DOM**
- [ ] C. An API server
- [ ] D. A CSS compiler
      
> ***`jsdom` provides a simulated DOM environment for tests running outside a real browser.***

Q6. **Which approach is generally preferred when testing React components?**
- [ ] A. Inspect internal state directly
- [ ] B. Test implementation variables
- [x] C. **Test observable user behavior**
- [ ] D. Test CSS class names only

> ***Behavior-focused tests verify what users can actually see and do.***

Q7. **What does `beforeEach()` do**?
- [ ] A. Runs after all tests
- [x] B. **Runs before each test**
- [ ] C. Runs only failed tests
- [ ] D. Creates a React component

> ***`beforeEach()` runs setup code before every test in its scope.***

Q8. **What does `toBeInTheDocument()` check**?
- [x] A. **Whether an element exists in the document**
- [ ] B. Whether an API is online
- [ ] C. Whether a component is optimized
- [ ] D. Whether a test is asynchronous

> ***It is a `jest-dom` matcher that checks whether an element is present in the DOM.***

</details>
<!----------------------------->

---

### Final Recap

<details>
  <summary> <b>  Recap </b> </summary>

<br/>

Topic	What you must be able to explain
| Components and JSX	| Component structure and reusable UI      |
|---------------------|------------------------------------------|
| Props vs State	    | Data flow and component updates          |
| Hooks	              | `useState`, `useEffect`, `useRef`        |            
| Forms	              | Controlled inputs and validation         |
| API integration	    | Fetch, Axios, loading and error handling |
| Routing	            | React Router and protected routes        |
| Authentication	    | JWT, cookies, authorization              |
| Redux Toolkit	      | Store, slices, dispatch, selectors       |
| Performance	        | `React.memo`, `useMemo`, `useCallback`   |
| Testing	            | Vitest and React Testing Library         |


Q1. What is the main **difference between props and state**?
- [ ] A. Props are mutable; state is immutable
- [x] B. **Props are passed from parent; state is managed by component**
- [ ] C. Both are exactly the same
- [ ] D. State can only be used in class components

> ***Props are passed into a component, while state is managed by the component (or a shared state mechanism).***

Q2. **What happens when a `useState` setter is called**?
- [ ] A. The page always reloads
- [x] B. **A re-render is scheduled**
- [ ] C. The component is deleted
- [ ] D. The browser closes

> ***A state update schedules a render so React can update the UI.***

Q3. **When does `useEffect` with an empty dependency array run**?
- [ ] A. After every render
- [x] B. **After the initial mount (with development StrictMode checks possible)**
- [ ] C. Only when state changes
- [ ] D. Never

> ***An effect with `[]` runs after the component initially mounts; development StrictMode may perform an extra setup/cleanup cycle.***

Q4. **Which HTTP status generally means the user is unauthenticated**?
- [ ] A. 200
- [ ] B. 201
- [x] C. **401**
- [ ] D. 500

> ***401 means authentication is required or invalid. 403 means the user is authenticated but not permitted.***

Q5. **Which Redux Toolkit function creates a slice**?
- [ ] A. `createStore`
- [x] B. **`createSlice`**
- [ ] C. `useReducer`
- [ ] D. `createContext`

> ***`createSlice` creates reducer logic and corresponding action creators.***

Q6. **Why do we use `React.memo`**?
- [ ] A. To make API requests
- [x] B. **To avoid some unnecessary component renders when props are unchanged**
- [ ] C. To replace useState
- [ ] D. To navigate between pages

> ***`React.memo` can skip rendering when a component receives unchanged props, subject to its comparison.***

Q7. Which method is **useful for finding an element that appears asynchronously in a test**?
- [ ] A. `getByText`
- [x] B. **`findByText`**
- [ ] C. `queryByText`
- [ ] D. `getByRole only`

> ***`findByText` waits for the matching element to appear and returns a Promise.***

Q8. **Where should JWT signing secrets be stored**?
- [ ] A. React source code
- [ ] B. Public `VITE_` environment variable
- [x] C. **Secure backend environment/configuration**
- [ ] D. HTML page

> ***Signing secrets must remain on the backend and never be exposed to browser code.***

---
</details>
<!----------------------------->
