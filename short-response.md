# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A react component is a piece of the UI that has its own logic and appearance, it is a function that returns JSX. JSX is an extension of JavaScript that lets you write HTML-like syntax in react components. Though JSX looks similar to HTML and both are used to describe what the UI should look like, it is different because JSX is a syntax extension for JavaScript that lets you build reusable and composable components written directly in JS files whereas HTML can only make elements for markup only. Also JSX must be complied into readable code for the browser to read while HTML can be read by the browser. For example, the JSX code below is more dynamic in that instead of hard coding a value into the p element like we would in HTML, we make a function that returns JSX with props as an input.

```jsx
const Text = ({ message }) => {
  return <p className="header">{message}</p>;
};

const helloWorld = <Text message="hello world" />;
```

```html
<p class="title">hello world</p>
```

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

A browser cannot run `.jsx` file directly because browsers can only read plain JavaScript and the browser will throw a syntax error. To fix this, you need to transform the JSX files using a process called compilation. Compilation is the process of translating code to another format that the computer can execute. When you run `npm run build` with Vite, it compiles all the JSX code and translates it into JS.

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

`useState` returns an array with two values that you get by destructuring. This first is the current state value attached to the component that is used to render data. The second is the setter function that re-renders the component with a new state value. When you want to change the state of the component, you use the setter function to either pass a new value for the current state value or a callback function that uses the current value and returns a new value.

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

To "lift state up", it means moving state from a child component to a shared parent component so that multiple children components can access or update the state. It is necessary when multiple children components need to share or use the same state. For example, if we have a state that needs to be used in two or more components, it's better to define it in their parent component instead of in one component.

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    items.push("cherries");
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    setItems((newItem) => [...items, "cherries"]);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

The original code fails in React because React only checks if the reference of the state has changed not the content inside it. This means that React would never re-render because the reference stays the same since you're pushing cherries into the array which would not change the reference of that array.
