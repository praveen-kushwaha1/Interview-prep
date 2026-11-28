### React.js Interview Questions and Answers with Examples

This is a comprehensive React.js interview preparation guide, covering beginner, intermediate, and advanced-level questions, with practical code examples and interview explanations.

Since you're preparing for Senior Java Backend Developer roles and learning React alongside Spring Boot, I'll focus on the React concepts commonly needed in Java Full Stack Developer interviews.

We'll use React 19, JavaScript ES6+, and practical examples.

React.js interview preparation roadmap

BEGINNER

Foundation

Components, JSX, Props, State, Events, Conditional Rendering, Lists.

INTERMEDIATE

Practical

Hooks, useEffect, useRef, Forms, API Integration, Routing, Context API.

ADVANCED

Senior level

Redux, Performance, Custom Hooks, React.memo, useMemo, useCallback, Security, Testing, Architecture.

### Part 1: React.js Fundamentals

### 1\. What is React.js?

Answer: React.js is an open-source JavaScript library used to build interactive user interfaces, especially single-page applications (SPAs).

React was developed by Meta (Facebook).

Important features:

* Component-based architecture.

* Virtual DOM.

* Declarative UI.

* Reusable components.

* One-way data flow.

* Hooks for state and lifecycle-related functionality.

Example:

```jsx
function App() {
  return (
    <div>
      <h1>Hello React!</h1>
      <p>Welcome to React learning.</p>
    </div>
  );
}

export default App;
```

Interview follow-up: Is React a framework or a library?

React is a UI library. It focuses primarily on building user interfaces. Additional functionality such as routing and data management can be added using other libraries.

### 2\. What are the advantages of React?

* Reusable components.

* Faster UI updates through efficient reconciliation.

* Easy state management with Hooks and external libraries.

* Large ecosystem.

* Component-based development.

* Supports server-side rendering through frameworks such as Next.js.

* Easy integration with Spring Boot REST APIs.

### 3\. What is JSX?

Answer: JSX stands for JavaScript XML. It allows us to write HTML-like syntax inside JavaScript.

Example:

```jsx
function App() {
  const name = "Praveen";

  return (
    <div>
      <h1>Hello {name}</h1>
    </div>
  );
}
```

Without JSX:

```jsx
import React from "react";

function App() {
  return React.createElement(
    "h1",
    null,
    "Hello React"
  );
}
```

Important interview points:

* JSX is not HTML.

* JSX gets transformed into JavaScript.

* Use `className` instead of `class`.

* Use `{}` to write JavaScript expressions.

* JSX must return one parent element or a Fragment.

### 4\. What is a React component?

A component is a reusable and independent piece of UI.

There are two commonly discussed component styles:

Functional component:

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}

export default Welcome;
```

Class component:

```jsx
import React from "react";

class Welcome extends React.Component {
  render() {
    return <h1>Welcome to React</h1>;
  }
}

export default Welcome;
```

Modern React development primarily uses functional components and Hooks.

### 5\. What is the difference between functional and class components?

| Functional component            | Class component        |
| ------------------------------- | ---------------------- |
| JavaScript function             | ES6 class              |
| Uses Hooks                      | Uses lifecycle methods |
| No this keyword for props/state | Uses this              |
| Less boilerplate                | More boilerplate       |
| Preferred in modern React       | Supported in React     |

### 6\. What are Props in React?

Answer: Props (properties) are used to pass data from a parent component to a child component.

Props are read-only from the receiving component's perspective.

Example:

Parent component:

```jsx
function App() {
  return (
    <div>
      <User name="Praveen" age={26} />
    </div>
  );
}
```

Child component:

```jsx
function User(props) {
  return (
    <h1>
      Name: {props.name},
      Age: {props.age}
    </h1>
  );
}

export default User;
```

Using destructuring:

```jsx
function User({ name, age }) {
  return (
    <h1>
      {name} - {age}
    </h1>
  );
}
```

Interview question: Can we modify props?

No. Props should be treated as read-only. If a child needs to communicate a change, it can call a callback function provided by its parent.

### 7\. What is State in React?

Answer: State is an object or value that stores data managed by a component. When state changes, React can render the component again.

Example:

```jsx
import React, { useState } from "react";

function Counter() {

  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default Counter;
```

Here:

* `count` is the state variable.

* `setCount` updates the state.

* `useState(0)` sets the initial value to zero.

### 8\. Difference between Props and State?

| Props                       | State                                                   |
| --------------------------- | ------------------------------------------------------- |
| Passed by parent            | Managed by component                                    |
| Read-only                   | Updated using setter                                    |
| Used for communication      | Used for changing data                                  |
| Cannot be directly modified | Updated through state setter                            |
| Can be received by child    | Can be local or shared through context/state management |

Example:

```jsx
function Student({ name }) {
  const [marks, setMarks] = useState(80);

  return (
    <>
      <h2>{name}</h2>
      <h2>{marks}</h2>

      <button onClick={() => setMarks(marks + 5)}>
        Increase Marks
      </button>
    </>
  );
}
```

### 9\. What is Virtual DOM?

Answer: Virtual DOM is a lightweight JavaScript representation of the real DOM.

When React state or props change:

* React renders the component.

* React creates a new virtual representation.

* React compares it with the previous representation.

* React calculates the necessary changes.

* React updates the relevant parts of the real DOM.

This comparison process is called reconciliation.

Interview follow-up: Is Virtual DOM always faster than direct DOM manipulation?

Not necessarily. Its benefit comes from React's declarative programming model and efficient update strategy, not from a guarantee that every DOM operation is faster.

### 10\. What is the difference between Real DOM and Virtual DOM?

| Real DOM                             | Virtual DOM                        |
| ------------------------------------ | ---------------------------------- |
| Browser DOM structure                | JavaScript representation          |
| Actual UI elements                   | In-memory representation           |
| Direct DOM updates affect browser UI | Used by React to calculate updates |
| Browser-managed                      | React-managed                      |

### 11\. What is One-Way Data Binding?

React follows one-way data flow.

Data normally flows from parent components to child components through props.

```jsx
function Parent() {
  const username = "Praveen";

  return <Child name={username} />;
}

function Child({ name }) {
  return <h1>{name}</h1>;
}
```

For child-to-parent communication, the parent passes a callback function.

### 12\. What are React Fragments?

Fragments allow us to group multiple elements without adding an unnecessary DOM element.

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome</p>
    </>
  );
}
```

Equivalent explicit syntax:

```jsx
import React from "react";

function App() {
  return (
    <React.Fragment>
      <h1>Hello</h1>
      <p>Welcome</p>
    </React.Fragment>
  );
}
```

### 13\. What is Conditional Rendering?

Conditional rendering means displaying UI based on a condition.

Using ternary operator:

```jsx
function App() {
  const age = 20;

  return (
    <div>
      {age >= 18
        ? <h1>Eligible to vote</h1>
        : <h1>Not eligible</h1>
      }
    </div>
  );
}
```

Using logical AND:

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn && <h1>Welcome User</h1>}
    </div>
  );
}
```

### 14\. How do you render lists in React?

React uses JavaScript's `map()` method to render lists.

```jsx
function Products() {

  const products = [
    { id: 1, name: "Laptop" },
    { id: 2, name: "Mobile" },
    { id: 3, name: "Keyboard" }
  ];

  return (
    <div>
      {products.map(product => (
        <h3 key={product.id}>
          {product.name}
        </h3>
      ))}
    </div>
  );
}
```

Interview question: Why do we use keys?

Keys help React identify which list items have been added, removed, or changed.

Prefer stable unique IDs instead of array indexes, especially when lists can be reordered or modified.

### 15\. What is the difference between map(), filter(), and reduce()?

| Method   | Purpose                     | Return                    |
| -------- | --------------------------- | ------------------------- |
| map()    | Transform elements          | New array                 |
| filter() | Select matching elements    | New array                 |
| reduce() | Calculate accumulated value | Single accumulated result |

Example:

```jsx
const numbers = [10, 20, 30, 40];

// map
const doubled = numbers.map(n => n * 2);

// filter
const filtered = numbers.filter(n => n > 20);

// reduce
const total = numbers.reduce(
  (sum, n) => sum + n,
  0
);

console.log(doubled);
console.log(filtered);
console.log(total);
```

Expected output:

```text
[20, 40, 60, 80]
[30, 40]
100
```

### Part 2: React Events and Hooks

### 16\. What are Events in React?

Events allow users to interact with the application.

Examples:

* Button click.

* Form submission.

* Input changes.

* Mouse hover.

* Keyboard events.

Example:

```jsx
function Events() {

  const showMessage = () => {
    alert("Button clicked!");
  };

  return (
    <button onClick={showMessage}>
      Click Me
    </button>
  );
}
```

Important: React uses camelCase event names, such as `onClick`, `onChange`, and `onSubmit`.

### 17\. What are React Hooks?

Hooks are special functions that allow functional components to use React features such as state, context, refs, and effects.

Important React Hooks:

| Hook                | Purpose                            |
| ------------------- | ---------------------------------- |
| useState            | Manage state                       |
| useEffect           | Synchronize with external systems  |
| useContext          | Access context                     |
| useRef              | Store mutable references           |
| useMemo             | Cache calculated values            |
| useCallback         | Cache function definitions         |
| useReducer          | Manage complex state               |
| useLayoutEffect     | Run effects before browser repaint |
| useId               | Generate unique IDs                |
| useTransition       | Mark updates as non-urgent         |
| useDeferredValue    | Defer updating a value             |
| useImperativeHandle | Customize exposed ref handles      |

### 18\. What is useState Hook?

`useState` is used to create and update state in functional components.

Syntax:

```jsx
const [state, setState] = useState(initialValue);
```

Example:

```jsx
import { useState } from "react";

function Counter() {

  const [count, setCount] = useState(0);

  return (
    <>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrement
      </button>
    </>
  );
}
```

Interview question: Why should we not directly modify state?

Incorrect:

```jsx
count = count + 1;
```

Correct:

```jsx
setCount(count + 1);
```

React needs the state setter to schedule an update and render the component with the new state.

### 19\. What is Functional State Updating?

When the next state depends on the previous state, use a functional updater.

Example:

```jsx
const [count, setCount] = useState(0);

const increment = () => {
  setCount(previous => previous + 1);
};
```

Multiple updates:

```jsx
const incrementThreeTimes = () => {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
};
```

Result: Count increases by 3.

Interview point: Functional updates help avoid stale state when multiple updates depend on the previous value.

### 20\. What is useEffect Hook?

`useEffect` is used to synchronize a component with external systems, such as:

* API calls.

* Event listeners.

* Timers.

* WebSocket connections.

* Third-party libraries.

Syntax:

```jsx
useEffect(() => {
  // Effect logic

  return () => {
    // Cleanup logic
  };
}, [dependencies]);
```

Three common patterns:

1\. Run after every committed render:

```jsx
useEffect(() => {
  console.log("Component rendered");
});
```

2\. Run on initial mount:

```jsx
useEffect(() => {
  console.log("Component mounted");
}, []);
```

3\. Run when a dependency changes:

```jsx
useEffect(() => {
  console.log("Count changed");
}, [count]);
```

Remember: In development, React Strict Mode may run an extra setup and cleanup cycle to help detect bugs.

### 21\. What is the Cleanup Function in useEffect?

Cleanup is used to remove resources created by an effect.

Example:

```jsx
import { useEffect } from "react";

function Timer() {

  useEffect(() => {

    const timer = setInterval(() => {
      console.log("Timer running");
    }, 1000);

    return () => {
      clearInterval(timer);
      console.log("Timer stopped");
    };

  }, []);

  return <h2>Timer Component</h2>;
}
```

Common cleanup scenarios:

* Clearing timers.

* Removing event listeners.

* Disconnecting WebSockets.

* Aborting API requests.

### 22\. What is the difference between useEffect and useLayoutEffect?

| useEffect                                | useLayoutEffect                                        |
| ---------------------------------------- | ------------------------------------------------------ |
| Runs after commit, generally after paint | Runs after DOM commit, before paint                    |
| Does not block paint in normal cases     | Blocks browser repaint while running                   |
| Used for API calls and subscriptions     | Used for DOM measurement                               |
| Preferred for most effects               | Used when visual layout must be measured synchronously |

Example:

```jsx
useLayoutEffect(() => {
  const height =
    document.getElementById("box").offsetHeight;

  console.log(height);
}, []);
```

### 23\. What is useRef Hook?

`useRef` stores a mutable value that persists between renders without triggering a re-render when changed.

Two common uses:

1\. Access DOM elements:

```jsx
import { useRef } from "react";

function App() {

  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} />

      <button onClick={focusInput}>
        Focus Input
      </button>
    </>
  );
}
```

2\. Store mutable values:

```jsx
const countRef = useRef(0);

const increment = () => {
  countRef.current++;
  console.log(countRef.current);
};
```

### 24\. Difference between useState and useRef?

| useState                  | useRef                                       |
| ------------------------- | -------------------------------------------- |
| Stores component state    | Stores mutable reference                     |
| Update triggers re-render | Changing .current does not trigger re-render |
| Used for UI data          | Used for DOM access and mutable values       |
| Updated using setter      | Updated using .current                       |

### 25\. What is useMemo?

`useMemo` caches the result of a calculation between renders until its dependencies change.

Example:

```jsx
import { useMemo, useState } from "react";

function App() {

  const [number, setNumber] = useState(10);
  const [count, setCount] = useState(0);

  const square = useMemo(() => {
    console.log("Calculating square");

    return number * number;

  }, [number]);

  return (
    <>
      <h2>Square: {square}</h2>

      <button onClick={() => setNumber(number + 1)}>
        Change Number
      </button>

      <button onClick={() => setCount(count + 1)}>
        Change Count
      </button>
    </>
  );
}
```

Changing `count` does not require recalculating the square.

Interview point: Do not use `useMemo` everywhere. Use it when a calculation is expensive or when stable references are useful for optimization.

### 26\. What is useCallback?

`useCallback` caches a function definition between renders until its dependencies change.

Example:

```jsx
import { useCallback, useState } from "react";

function App() {

  const [count, setCount] = useState(0);

  const showMessage = useCallback(() => {
    console.log("Hello React");
  }, []);

  return (
    <>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <button onClick={showMessage}>
        Show Message
      </button>
    </>
  );
}
```

### 27\. Difference between useMemo and useCallback?

| useMemo                         | useCallback                           |
| ------------------------------- | ------------------------------------- |
| Caches calculation result       | Caches function definition            |
| Returns calculated value        | Returns function                      |
| Used for expensive calculations | Useful for stable callback references |

Example:

```jsx
const result = useMemo(
  () => a + b,
  [a, b]
);

const handleClick = useCallback(
  () => console.log("Clicked"),
  []
);
```

Easy interview answer:

* `useMemo` memorizes a value.

* `useCallback` memorizes a function.

### 28\. What is useContext?

`useContext` allows components to access values shared through React Context without passing props through every intermediate component.

This helps solve prop drilling.

Example:

```jsx
import {
  createContext,
  useContext
} from "react";

const UserContext = createContext();

function App() {

  return (
    <UserContext.Provider value="Praveen">
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {

  const username = useContext(UserContext);

  return <h1>Hello {username}</h1>;
}
```

### 29\. What is Prop Drilling?

Prop drilling occurs when data is passed through multiple intermediate components just to reach a deeply nested child.

Example:

```jsx
function App() {
  const username = "Praveen";

  return <Parent username={username} />;
}

function Parent({ username }) {
  return <Child username={username} />;
}

function Child({ username }) {
  return <h1>{username}</h1>;
}
```

Solutions:

* Context API.

* Redux.

* Zustand.

* Component composition.

### 30\. What is useReducer?

`useReducer` is a Hook used to manage state using a reducer function.

It is useful when state logic is complex or multiple actions update the same state.

Example:

```jsx
import { useReducer } from "react";

function reducer(state, action) {

  switch (action.type) {

    case "INCREMENT":
      return { count: state.count + 1 };

    case "DECREMENT":
      return { count: state.count - 1 };

    case "RESET":
      return { count: 0 };

    default:
      return state;
  }
}

function Counter() {

  const [state, dispatch] = useReducer(
    reducer,
    { count: 0 }
  );

  return (
    <>
      <h2>{state.count}</h2>

      <button onClick={() =>
        dispatch({ type: "INCREMENT" })
      }>
        Increment
      </button>

      <button onClick={() =>
        dispatch({ type: "DECREMENT" })
      }>
        Decrement
      </button>
    </>
  );
}
```

### 31\. Difference between useState and useReducer?

| useState                       | useReducer                  |
| ------------------------------ | --------------------------- |
| Simple state management        | Complex state management    |
| Direct setter function         | Dispatches actions          |
| Less boilerplate               | Reducer logic               |
| Good for simple forms/counters | Good for multi-action state |

### 32\. What are Custom Hooks?

Custom Hooks are reusable JavaScript functions whose names start with `use` and which can call other Hooks.

Example: Custom counter Hook.

```jsx
import { useState } from "react";

function useCounter() {

  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  const decrement = () => {
    setCount(prev => prev - 1);
  };

  return {
    count,
    increment,
    decrement
  };
}

export default useCounter;
```

Using the custom Hook:

```jsx
function App() {

  const {
    count,
    increment,
    decrement
  } = useCounter();

  return (
    <>
      <h2>{count}</h2>

      <button onClick={increment}>
        +
      </button>

      <button onClick={decrement}>
        -
      </button>
    </>
  );
}
```

Interview point: Custom Hooks reuse stateful logic, not the same state instance. Each component calling a custom Hook gets its own Hook state unless state is shared through another mechanism.

### Part 3: Forms and API Integration

### 33\. What are Controlled Components?

A controlled component is an input element whose value is controlled by React state.

Example:

```jsx
import { useState } from "react";

function Login() {

  const [email, setEmail] = useState("");

  return (
    <>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <h3>{email}</h3>
    </>
  );
}
```

### 34\. What are Uncontrolled Components?

Uncontrolled components store their values in the DOM rather than React state.

We can access their values using refs.

Example:

```jsx
import { useRef } from "react";

function Login() {

  const emailRef = useRef(null);

  const handleSubmit = () => {
    alert(emailRef.current.value);
  };

  return (
    <>
      <input ref={emailRef} />

      <button onClick={handleSubmit}>
        Submit
      </button>
    </>
  );
}
```

### 35\. Difference between Controlled and Uncontrolled Components?

| Controlled               | Uncontrolled            |
| ------------------------ | ----------------------- |
| Value managed by React   | Value managed by DOM    |
| Uses state               | Usually uses refs       |
| Updates through onChange | Read value when needed  |
| Easier validation        | Useful for simple forms |

### 36\. How do you handle forms in React?

Example:

```jsx
import { useState } from "react";

function Register() {

  const [form, setForm] = useState({
    name: "",
    email: "",
    password: ""
  });

  const handleChange = (e) => {

    const { name, value } = e.target;

    setForm(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    console.log(form);
  };

  return (
    <form onSubmit={handleSubmit}>

      <input
        name="name"
        value={form.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        value={form.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <input
        name="password"
        type="password"
        value={form.password}
        onChange={handleChange}
        placeholder="Password"
      />

      <button type="submit">
        Register
      </button>

    </form>
  );
}
```

### 37\. How do you call REST APIs in React?

React applications commonly use `fetch()` or Axios to communicate with backend REST APIs.

Example using Fetch and useEffect:

```jsx
import { useEffect, useState } from "react";

function Users() {

  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {

    const controller = new AbortController();

    const fetchUsers = async () => {

      try {

        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);

      } catch (err) {

        if (err.name !== "AbortError") {
          setError(err.message);
        }

      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    };

    fetchUsers();

    return () => controller.abort();

  }, []);

  if (loading) return <h2>Loading...</h2>;

  if (error) return <h2>{error}</h2>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

Interview explanation:

* `useEffect` starts the API request.

* `fetch()` sends the HTTP request.

* `response.json()` converts the response into JavaScript data.

* `setUsers()` updates the state.

* React re-renders the UI.

* Loading and error states handle different request outcomes.

### 38\. What is Axios?

Axios is a JavaScript HTTP client used to communicate with REST APIs.

Example:

```jsx
import axios from "axios";
import { useEffect, useState } from "react";

function Users() {

  const [users, setUsers] = useState([]);

  useEffect(() => {

    axios.get(
      "https://jsonplaceholder.typicode.com/users"
    )
    .then(response => {
      setUsers(response.data);
    })
    .catch(error => {
      console.error(error);
    });

  }, []);

  return (
    <>
      {users.map(user => (
        <h3 key={user.id}>{user.name}</h3>
      ))}
    </>
  );
}
```

### 39\. Difference between Fetch and Axios?

| Fetch                                   | Axios                                |
| --------------------------------------- | ------------------------------------ |
| Built-in browser API                    | External library                     |
| JSON parsing using response.json()      | Automatically parses JSON responses  |
| HTTP errors need manual status checking | Rejects non-2xx responses by default |
| Supports AbortController                | Supports AbortController             |
| Lightweight without dependency          | Provides additional HTTP features    |

### 40\. How do you integrate React with Spring Boot?

This is especially important for Java Full Stack interviews.

Architecture:

### React.js Frontend

Components · Forms · Hooks

localhost:5173

HTTP / JSON / REST API

### Spring Boot Backend

Controller → Service → Repository

localhost:8080

JPA / Hibernate

### MySQL Database

Stores application data

Example:

React frontend:

```jsx
const saveEmployee = async () => {

  const employee = {
    name: "Praveen",
    email: "praveen@gmail.com"
  };

  const response = await fetch(
    "http://localhost:8080/api/employees",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(employee)
    }
  );

  const data = await response.json();

  console.log(data);
};
```

Spring Boot backend:

```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    @PostMapping
    public Employee saveEmployee(
            @RequestBody Employee employee) {

        return employeeService.save(employee);
    }
}
```

Important integration topics:

* REST API.

* HTTP methods GET, POST, PUT, DELETE.

* JSON serialization.

* CORS.

* JWT authentication.

* Authorization.

* API error handling.

* Loading states.

* Pagination and sorting.

### 41\. What is CORS?

CORS stands for Cross-Origin Resource Sharing.

It is a browser security mechanism that controls whether a frontend running on one origin can access resources from another origin.

For example:

* React: `http://localhost:5173`

* Spring Boot: `http://localhost:8080`

Spring Boot example:

```java
@CrossOrigin(origins = "http://localhost:5173")
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

}
```

For production applications, configure allowed origins, methods, and headers carefully, especially when using credentials.

### 42\. How do you handle API errors in React?

Use `try-catch` and check HTTP response status.

```jsx
try {

  const response = await fetch("/api/employees");

  if (!response.ok) {
    throw new Error("API request failed");
  }

  const data = await response.json();

  setEmployees(data);

} catch (error) {

  setError(error.message);

}
```

For production, also handle:

* Network errors.

* Unauthorized responses (401).

* Forbidden responses (403).

* Validation errors (400).

* Server errors (500).

* Token expiration.

### Part 4: Routing and State Management

### 43\. What is React Router?

React Router is a library used to navigate between pages or views in a React application without requiring a full page reload for normal client-side navigation.

Installation:

```bash
npm install react-router-dom
```

Example:

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router-dom";

function Home() {
  return <h1>Home Page</h1>;
}

function About() {
  return <h1>About Page</h1>;
}

function App() {

  return (
    <BrowserRouter>

      <Routes>

        <Route path="/" element={<Home />} />

        <Route path="/about" element={<About />} />

      </Routes>

    </BrowserRouter>
  );
}

export default App;
```

### 44\. What is the difference between Link and useNavigate?

Link: Used for navigation through a link.

```jsx
import { Link } from "react-router-dom";

<Link to="/about">About</Link>
```

useNavigate: Used for programmatic navigation.

```jsx
import { useNavigate } from "react-router-dom";

function Login() {

  const navigate = useNavigate();

  const login = () => {
    navigate("/dashboard");
  };

  return (
    <button onClick={login}>
      Login
    </button>
  );
}
```

### 45\. What is Redux?

Redux is a predictable state management library used to manage shared application state.

It is useful when multiple components need access to the same data.

Important concepts:

* Store.

* Actions.

* Reducers.

* Dispatch.

* Selectors.

Architecture:

React Component

Dispatch Action

Reducer

Redux Store

Component reads updated state

### 46\. What is Redux Toolkit?

Redux Toolkit (RTK) is the recommended approach for writing Redux logic. It reduces boilerplate and provides utilities for managing state.

Installation:

```bash
npm install @reduxjs/toolkit react-redux
```

Example:

```jsx
import {
  configureStore,
  createSlice
} from "@reduxjs/toolkit";

const counterSlice = createSlice({

  name: "counter",

  initialState: {
    count: 0
  },

  reducers: {

    increment: (state) => {
      state.count++;
    },

    decrement: (state) => {
      state.count--;
    }

  }

});

export const {
  increment,
  decrement
} = counterSlice.actions;

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer
  }
});

export default store;
```

The apparent direct mutation works because Redux Toolkit uses Immer to produce immutable state updates.

### 47\. Difference between Context API and Redux?

| Context API                       | Redux Toolkit                          |
| --------------------------------- | -------------------------------------- |
| Built into React                  | Separate library                       |
| Shares values through a provider  | Centralized state management           |
| Suitable for simpler shared state | Suitable for complex shared state      |
| No built-in reducer requirement   | Uses reducers and actions              |
| No built-in middleware ecosystem  | Supports middleware and Redux DevTools |

### 48\. What is Zustand?

Zustand is a lightweight state management library for React.

It provides a simple store-based API without requiring a large amount of boilerplate.

Example:

```jsx
import { create } from "zustand";

const useCounterStore = create((set) => ({

  count: 0,

  increment: () =>
    set(state => ({
      count: state.count + 1
    }))

}));
```

Using it:

```jsx
function Counter() {

  const count = useCounterStore(
    state => state.count
  );

  const increment = useCounterStore(
    state => state.increment
  );

  return (
    <>
      <h2>{count}</h2>

      <button onClick={increment}>
        Increment
      </button>
    </>
  );
}
```

### 49\. What is the difference between Redux, Context API, and Zustand?

| Feature              | Context        | Redux Toolkit             | Zustand                  |
| -------------------- | -------------- | ------------------------- | ------------------------ |
| Complexity           | Low            | Medium                    | Low                      |
| Setup                | Built-in       | Library                   | Library                  |
| Global state         | Yes            | Yes                       | Yes                      |
| Middleware ecosystem | No built-in    | Yes                       | Available                |
| Best use             | Shared context | Complex application state | Lightweight shared state |

### 50\. What is Lazy Loading in React?

Lazy loading allows components to be loaded only when required instead of loading all components upfront.

Example:

```jsx
import {
  lazy,
  Suspense
} from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);

function App() {

  return (
    <Suspense fallback={<h2>Loading...</h2>}>
      <Dashboard />
    </Suspense>
  );
}
```

Benefits:

* Reduces initial JavaScript loading.

* Improves initial application loading for larger apps.

* Supports code splitting.

### 51\. What is Suspense?

Suspense displays fallback UI while a supported child is waiting for something, such as a lazy-loaded component.

```jsx
<Suspense fallback={<p>Loading...</p>}>
  <Dashboard />
</Suspense>
```

### Part 5: Advanced React Interview Questions

### 52\. What is React.memo?

`React.memo` is a higher-order component that can skip re-rendering a component when its props are unchanged according to its comparison.

Example:

```jsx
import React from "react";

const Child = React.memo(({ name }) => {

  console.log("Child rendered");

  return <h2>{name}</h2>;

});

export default Child;
```

Use cases:

* Expensive components.

* Components that receive unchanged props frequently.

* Performance optimization.

It is not a guarantee against every re-render. A component can still render when its own state or consumed context changes.

### 53\. What is Reconciliation in React?

Reconciliation is the process React uses to compare the previous rendered tree with the new one and determine what changes are required.

Important points:

* React compares element types.

* Keys help identify list elements.

* Component identity affects whether state is preserved.

* React updates the necessary UI.

### 54\. What is the difference between Rendering and Re-rendering?

Rendering: React calls a component to calculate its output.

Re-rendering: React calls a component again when relevant state, props, context, or parent rendering requires it.

A render does not necessarily mean the entire DOM is updated.

### 55\. What is a Higher-Order Component (HOC)?

A Higher-Order Component is a function that takes a component and returns an enhanced component.

Example:

```jsx
function withLogger(Component) {

  return function EnhancedComponent(props) {

    console.log("Component rendered");

    return <Component {...props} />;

  };
}

function User() {
  return <h1>User Component</h1>;
}

const EnhancedUser = withLogger(User);
```

HOCs are a pattern for reusing component logic. Custom Hooks are often simpler for sharing stateful logic in modern React.

### 56\. What are Error Boundaries?

Error Boundaries are React components that catch errors during rendering and lifecycle processing in their child component tree and display fallback UI.

They are traditionally implemented using class components.

Example:

```jsx
import React from "react";

class ErrorBoundary extends React.Component {

  constructor(props) {
    super(props);

    this.state = {
      hasError: false
    };
  }

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    console.error(error, info);
  }

  render() {

    if (this.state.hasError) {
      return <h2>Something went wrong!</h2>;
    }

    return this.props.children;
  }
}
```

Usage:

```jsx
<ErrorBoundary>
  <Dashboard />
</ErrorBoundary>
```

Important: Error Boundaries do not catch ordinary event-handler errors or errors in asynchronous callbacks such as `setTimeout`.

### 57\. What is Code Splitting?

Code splitting means dividing application JavaScript into smaller bundles that can be loaded when needed.

React example:

```jsx
const Profile = React.lazy(
  () => import("./Profile")
);
```

It is commonly used with:

* React.lazy.

* Suspense.

* Dynamic imports.

* Route-based splitting.

### 58\. What is Debouncing?

Debouncing delays function execution until a specified time has passed without another call.

Example: Search box.

```jsx
import { useEffect, useState } from "react";

function Search() {

  const [search, setSearch] = useState("");
  const [debouncedSearch, setDebouncedSearch] =
    useState("");

  useEffect(() => {

    const timer = setTimeout(() => {
      setDebouncedSearch(search);
    }, 500);

    return () => clearTimeout(timer);

  }, [search]);

  useEffect(() => {

    if (debouncedSearch) {
      console.log("API call:", debouncedSearch);
    }

  }, [debouncedSearch]);

  return (
    <input
      value={search}
      onChange={e => setSearch(e.target.value)}
      placeholder="Search products"
    />
  );
}
```

Use cases:

* Search suggestions.

* Input validation.

* API search requests.

### 59\. What is Throttling?

Throttling ensures that a function executes at most once during a specified time interval.

Example use cases:

* Scroll events.

* Resize events.

* Mouse movement.

* Frequent user interactions.

Difference:

| Debouncing                | Throttling                       |
| ------------------------- | -------------------------------- |
| Executes after calls stop | Executes at controlled intervals |
| Useful for search         | Useful for scroll                |
| Delays until inactivity   | Limits execution frequency       |

### 60\. What is the difference between CSR and SSR?

| CSR                                                     | SSR                                                 |
| ------------------------------------------------------- | --------------------------------------------------- |
| Client-Side Rendering                                   | Server-Side Rendering                               |
| Browser renders application UI                          | Server generates initial HTML                       |
| JavaScript is needed to render most application content | Initial HTML can contain rendered content           |
| Common in traditional React SPAs                        | Common in Next.js and other server-rendering setups |

### 61\. What is Hydration?

Hydration is the process where React attaches client-side behavior and event handling to HTML that was already rendered on the server.

This is important for server-rendered React applications.

### 62\. What is React StrictMode?

StrictMode is a development-only tool that helps identify potential problems in React applications.

Example:

```jsx
import React from "react";

root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

It helps detect issues such as:

* Impure rendering.

* Missing effect cleanup.

* Deprecated APIs.

* Other development-time problems.

It does not add visible UI or provide production performance improvements.

### 63\. What is Batching in React?

Batching means grouping multiple state updates so React can process them together and avoid unnecessary rendering.

Example:

```jsx
function App() {

  const [name, setName] = useState("");
  const [age, setAge] = useState(0);

  const updateUser = () => {

    setName("Praveen");
    setAge(26);

  };

  return (
    <button onClick={updateUser}>
      Update User
    </button>
  );
}
```

Modern React automatically batches many state updates, including updates from promises and timers when using React 18+ with the modern root API.

### 64\. What is the useTransition Hook?

`useTransition` allows some state updates to be marked as non-urgent.

Example:

```jsx
import {
  useState,
  useTransition
} from "react";

function App() {

  const [text, setText] = useState("");
  const [isPending, startTransition] =
    useTransition();

  const handleChange = (e) => {

    const value = e.target.value;

    startTransition(() => {
      setText(value);
    });

  };

  return (
    <>
      <input onChange={handleChange} />

      {isPending && <p>Updating...</p>}

      <h2>{text}</h2>
    </>
  );
}
```

In real applications, transitions are particularly useful for non-urgent UI updates, such as rendering large filtered lists.

### 65\. What is useDeferredValue?

`useDeferredValue` allows a part of the UI to lag behind a rapidly changing value.

Example:

```jsx
import {
  useState,
  useDeferredValue
} from "react";

function Search() {

  const [search, setSearch] = useState("");

  const deferredSearch =
    useDeferredValue(search);

  return (
    <>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
      />

      <h2>Searching: {deferredSearch}</h2>
    </>
  );
}
```

It is useful for keeping input interactions responsive when expensive UI rendering depends on the input.

### 66\. What is useId?

`useId` generates IDs suitable for associating related accessibility elements.

```jsx
import { useId } from "react";

function Login() {

  const id = useId();

  return (
    <>
      <label htmlFor={id}>
        Email
      </label>

      <input id={id} type="email" />
    </>
  );
}
```

Do not use `useId` for list keys.

### 67\. What is the difference between useTransition and useDeferredValue?

| useTransition                        | useDeferredValue                               |
| ------------------------------------ | ---------------------------------------------- |
| Marks a state update as non-urgent   | Defers the value used by a component           |
| Uses startTransition                 | Uses deferred value                            |
| Returns isPending                    | Does not return pending status                 |
| Useful when controlling state update | Useful when receiving a rapidly changing value |

### 68\. How do you optimize React application performance?

Important interview question for senior-level candidates.

* Use React.memo where useful.

* Use useMemo for expensive calculations.

* Use useCallback for stable callback references when beneficial.

* Implement code splitting.

* Use lazy loading.

* Avoid unnecessary state updates.

* Use stable keys.

* Optimize large lists using virtualization.

* Avoid unnecessary effects.

* Profile using React Developer Tools.

### 69\. What is Virtualization in React?

Virtualization means rendering only the visible portion of a large list instead of rendering every item.

For example, instead of rendering 10,000 employee records simultaneously, render only the visible records and a small buffer.

Libraries include:

* `react-window`

* `@tanstack/react-virtual`

### 70\. What is the difference between Client State and Server State?

| Client State                        | Server State                                            |
| ----------------------------------- | ------------------------------------------------------- |
| Data managed by frontend            | Data owned by backend                                   |
| Modal visibility                    | Employee records                                        |
| Selected tab                        | Customer details                                        |
| Form input                          | Transaction history                                     |
| Can be managed using useState/Redux | Often managed using TanStack Query or similar libraries |

Interview point: Redux is not automatically the best choice for every API response. Server-state libraries such as TanStack Query provide caching, refetching, and synchronization features.

### Part 6: React Security, Testing and Best Practices

### 71\. How do you secure a React application?

Important security practices:

* Never store passwords in frontend code.

* Never hardcode API secrets.

* Validate user input.

* Use HTTPS.

* Implement authentication using backend-issued tokens or secure sessions.

* Protect backend APIs with Spring Security.

* Avoid rendering untrusted HTML using `dangerouslySetInnerHTML`.

* Implement authorization on the backend, not only by hiding frontend buttons.

* Handle token expiration securely.

* Protect against XSS attacks.

Interview question: Is React secure by default?

React escapes text inserted through JSX, which helps prevent many XSS attacks. However, developers must still handle untrusted HTML, URLs, authentication, and other security risks correctly.

### 72\. How does JWT authentication work with React and Spring Boot?

Typical authentication flow:

* User Login

    User enters username and password in React.

* Backend Authentication

    React sends credentials to Spring Boot.

* JWT Generation

    Spring Security validates credentials and issues a token.

* Token Handling

    React handles the authentication response using an appropriate secure session/token strategy.

* API Request

    React sends the access token in the Authorization header when using bearer-token authentication.

* Backend Validation

    Spring Security validates the token and checks authorization.

Example:

```jsx
const response = await fetch(
  "http://localhost:8080/api/employees",
  {
    headers: {
      Authorization: `Bearer ${accessToken}`
    }
  }
);
```

For browser applications, consider secure, HttpOnly cookies for session or token handling where appropriate. Do not blindly store sensitive tokens in localStorage because JavaScript can access them.

### 73\. What is XSS?

XSS stands for Cross-Site Scripting.

It occurs when attackers inject malicious scripts into web pages viewed by other users.

Example of risky code:

```jsx
function App({ html }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: html
      }}
    />
  );
}
```

Only use this with properly sanitized, trusted HTML.

### 74\. What is Jest?

Jest is a JavaScript testing framework used to test application logic and components.

Example:

```javascript
function add(a, b) {
  return a + b;
}

test("should add two numbers", () => {
  expect(add(10, 20)).toBe(30);
});
```

### 75\. What is React Testing Library?

React Testing Library helps test React components from the user's perspective.

Example:

```jsx
import {
  render,
  screen
} from "@testing-library/react";

import App from "./App";

test("renders welcome message", () => {

  render(<App />);

  expect(
    screen.getByText("Welcome")
  ).toBeInTheDocument();

});
```

Important testing topics:

* Unit testing.

* Component testing.

* Integration testing.

* User interaction testing.

* API mocking.

* End-to-end testing using Playwright or Cypress.

### 76\. What is the difference between Jest and React Testing Library?

| Jest                            | React Testing Library                           |
| ------------------------------- | ----------------------------------------------- |
| Testing framework               | React component testing utilities               |
| Runs tests                      | Renders and interacts with components           |
| Provides assertions and mocking | Provides queries and user interaction utilities |
| Tests JavaScript logic          | Tests component behavior                        |

### 77\. What are React Portals?

Portals allow rendering a component into a DOM node outside its parent component's DOM hierarchy.

Useful for:

* Modals.

* Dialogs.

* Tooltips.

* Notifications.

Example:

```jsx
import { createPortal } from "react-dom";

function Modal() {

  return createPortal(
    <div className="modal">
      <h2>Hello Modal</h2>
    </div>,
    document.getElementById("modal-root")
  );
}
```

### 78\. What is the difference between createElement and cloneElement?

createElement: Creates a React element.

```jsx
const element = React.createElement(
  "h1",
  null,
  "Hello"
);
```

cloneElement: Creates a new React element based on an existing element, potentially with modified props.

```jsx
const element = React.cloneElement(
  <button>Click</button>,
  { disabled: true }
);
```

### 79\. What are Synthetic Events?

React uses a consistent event interface called SyntheticEvent for its event handling system.

Example:

```jsx
function App() {

  const handleClick = (event) => {
    console.log(event.type);
    console.log(event.target);
  };

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

Modern React no longer pools SyntheticEvent objects, so the old advice to call `event.persist()` is generally unnecessary.

### 80\. What is the difference between == and === in JavaScript?

This is frequently asked in React interviews because React development relies heavily on JavaScript.

```javascript
console.log(10 == "10");  // true

console.log(10 === "10"); // false
```

* `==` compares after type coercion.

* `===` compares without type coercion.

Prefer `===` in most application code.

### Part 7: Practical React Coding Interview Questions

These questions are particularly important because interviewers often ask you to write code instead of simply explaining concepts.

| No. | Coding question                | Main concept          |
| --- | ------------------------------ | --------------------- |
| 1   | Create a counter application   | useState              |
| 2   | Create a show/hide password    | State and events      |
| 3   | Display products from an array | map                   |
| 4   | Filter products by price       | filter                |
| 5   | Calculate total cart price     | reduce                |
| 6   | Create a search functionality  | filter, state         |
| 7   | Create a login form            | Controlled components |
| 8   | Create a registration form     | Forms and validation  |
| 9   | Fetch employees from REST API  | useEffect, Fetch      |
| 10  | Implement CRUD operations      | REST API              |
| 11  | Create pagination              | State, array methods  |
| 12  | Implement debounce search      | useEffect             |
| 13  | Implement routing              | React Router          |
| 14  | Implement protected routes     | Authentication        |
| 15  | Create a custom Hook           | Custom Hooks          |
| 16  | Share state between components | Context API           |
| 17  | Create Redux counter           | Redux Toolkit         |
| 18  | Optimize a component           | memo, useMemo         |
| 19  | Create a reusable modal        | Portals               |
| 20  | Implement error handling       | Error Boundaries      |

### Practical coding example: Product search and filter

This combines multiple concepts from your React learning.

```jsx
import React, { useState } from "react";

function Products() {

  const [search, setSearch] = useState("");

  const products = [
    { id: 1, name: "Laptop", price: 50000 },
    { id: 2, name: "Mobile", price: 20000 },
    { id: 3, name: "Keyboard", price: 1500 },
    { id: 4, name: "Mouse", price: 800 }
  ];

  const filteredProducts = products.filter(
    product =>
      product.name
        .toLowerCase()
        .includes(search.toLowerCase())
  );

  return (
    <div>

      <h2>Product List</h2>

      <input
        type="text"
        placeholder="Search products"
        value={search}
        onChange={e => setSearch(e.target.value)}
      />

      {filteredProducts.map(product => (

        <div key={product.id}>
          <h3>{product.name}</h3>
          <p>Price: ₹{product.price}</p>
        </div>

      ))}

      {filteredProducts.length === 0 && (
        <p>No products found</p>
      )}

    </div>
  );
}

export default Products;
```

Concepts covered:

* Functional components.

* useState.

* Events.

* Controlled inputs.

* Array filter.

* Array map.

* Conditional rendering.

* Keys.

### Part 8: Senior React Interview Questions

These are questions you should prepare for when interviewing for Java Full Stack or Senior Backend Developer roles.

| Question                                        | What the interviewer expects            |
| ----------------------------------------------- | --------------------------------------- |
| How does React rendering work internally?       | Render, reconciliation, commit          |
| How do you prevent unnecessary re-renders?      | Memoization, state placement            |
| How do you design reusable components?          | Composition, props, custom Hooks        |
| How do you manage global state?                 | Context, Redux Toolkit, Zustand         |
| How do you handle API failures?                 | Error handling, retries, fallbacks      |
| How do you implement JWT authentication?        | React and Spring Security integration   |
| How do you implement role-based authorization?  | RBAC and protected backend APIs         |
| How do you optimize large lists?                | Virtualization                          |
| How do you implement pagination?                | Backend pagination and UI state         |
| How do you handle concurrent API requests?      | AbortController, request management     |
| How do you structure a large React application? | Feature-based architecture              |
| How do you manage environment variables?        | Environment-specific configuration      |
| How do you handle application-wide errors?      | Error boundaries and API error handling |
| How do you test React components?               | Jest/Vitest and React Testing Library   |
| How do you improve frontend performance?        | Profiling, code splitting, caching      |

### Recommended React project structure

For a React + Spring Boot employee management application:

```text
react-frontend/
│
├── public/
│
├── src/
│   │
│   ├── assets/
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   └── Loader.jsx
│   │
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Dashboard.jsx
│   │   ├── EmployeeList.jsx
│   │   └── EmployeeForm.jsx
│   │
│   ├── services/
│   │   └── employeeService.js
│   │
│   ├── hooks/
│   │   └── useEmployees.js
│   │
│   ├── context/
│   │   └── AuthContext.jsx
│   │
│   ├── routes/
│   │   └── AppRoutes.jsx
│   │
│   ├── utils/
│   │   └── validation.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
└── package.json
```

Backend:

```text
springboot-backend/
│
└── src/main/java/com/example/employee/
    │
    ├── controller/
    │   └── EmployeeController.java
    │
    ├── service/
    │   └── EmployeeService.java
    │
    ├── repository/
    │   └── EmployeeRepository.java
    │
    ├── entity/
    │   └── Employee.java
    │
    ├── dto/
    │
    ├── exception/
    │
    └── config/
```

### Part 9: Your React Interview Preparation Plan

I recommend completing the following in sequence rather than memorizing all 80 answers at once.

### 21-day React interview roadmap

Daily target: 2–3 hours

Your progress

### 0/21

Week 1 – Fundamentals

Days 1–7

JSX, components, props and state

Events and conditional rendering

map, filter and reduce

useState and useEffect

useRef and useContext

Forms and validation

Revise fundamentals and solve 10 coding questions

Week 2 – Intermediate React

Days 8–14

Custom Hooks and useReducer

useMemo and useCallback

React Router

Fetch and Axios

REST API CRUD integration

Context API and Redux Toolkit

Build an employee management application

Week 3 – Advanced React

Days 15–21

React rendering and reconciliation

React.memo and performance

Lazy loading and Suspense

Debouncing and throttling

JWT and Spring Security integration

Testing and error handling

Mock interviews and project explanation

Reset progress

### Part 10: Most Important Questions to Revise Before an Interview

If you have limited preparation time, prioritize these 15:

* What is React and why do we use it?

* What is JSX?

* Difference between props and state?

* What is Virtual DOM?

* What are React Hooks?

* Explain useState with an example.

* Explain useEffect and its dependency array.

* Difference between useMemo and useCallback?

* Difference between useRef and useState?

* What is Context API and prop drilling?

* What is Redux Toolkit?

* What are controlled and uncontrolled components?

* How do you integrate React with Spring Boot?

* How do you implement JWT authentication?

* How do you optimize React application performance?

### Let's test your interview knowledge

React.js mini mock interview

5 questions

1. What happens when you update state using setCount()?

Only the variable changes

React schedules an update and may re-render the component

The browser reloads the page

The component is destroyed

2. Which Hook is used to synchronize with an external API?

useRef

useMemo

useEffect

useId

3. What is the main purpose of useMemo?

Cache a calculation result

Create a DOM element

Navigate between pages

Manage global state

4. Why do we use keys when rendering lists?

For CSS styling

To identify list items across renders

To create state

To call REST APIs

5. Which approach is recommended for complex shared state management?

Direct DOM manipulation

Redux Toolkit

Changing props directly

Using alert()

Submit answers

My recommendation: Don't just memorize these answers. Build one complete React + Spring Boot CRUD project with authentication, pagination, search, validation, and exception handling. Be ready to explain every component, Hook, API call, and architectural decision. That will prepare you much better for full-stack interviews.
