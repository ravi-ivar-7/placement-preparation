# React Hooks & Context API - Actually Simple

## What Hooks Really Are

React components are just functions. Every time something changes, the function runs again from top to bottom.

**The problem:** Functions don't remember anything. Every variable gets created fresh each time.

**The solution:** Hooks are React's way of letting functions remember values between runs.

When we call `useState` or `useEffect`, React stores that data somewhere outside our function. Next time our function runs, React gives us back the same data.

---

## The 4 Essential Hooks

### useState - Remember a value

When our component needs to remember something that can change.

```javascript
const [count, setCount] = useState(0);
```

**What actually happens:**
- First render: React creates a storage slot, puts `0` in it, gives us back `[0, function]`
- We click a button, call `setCount(1)`
- React updates the slot to `1`, then reruns our component
- Second render: React checks the slot, gives us back `[1, function]`

**Important:** Calling `setCount` doesn't change `count` immediately. It schedules a re-render. During that re-render, `count` will have the new value.

---

### useEffect - Do something after React updates the screen

Our component function should only calculate what to show. It shouldn't fetch data, start timers, or change the DOM.

`useEffect` lets us say "after React is done updating the screen, run this code."

```javascript
useEffect(() => {
  // This runs AFTER the component appears on screen
  document.title = `Clicked ${count} times`;
});
```

**With dependencies:**
```javascript
useEffect(() => {
  fetchUserData(userId);
}, [userId]);  // Only run again if userId changes
```

The dependency array tells React: "Only run this effect again if these values changed since last render."

**Cleanup:**
```javascript
useEffect(() => {
  const timer = setInterval(() => console.log('tick'), 1000);

  // This cleanup runs before the effect runs again, or when component unmounts
  return () => clearInterval(timer);
}, []);
```

---

### useRef - Remember something WITHOUT causing re-renders

Sometimes we need to store a value, but changing it shouldn't re-render our component.

```javascript
const inputRef = useRef(null);

// Later:
inputRef.current.focus();  // Access the actual DOM element
```

**Two main uses:**

1. **Access DOM elements directly**
```javascript
<input ref={inputRef} />
```

2. **Store mutable values that don't affect rendering**
```javascript
const timerIdRef = useRef(null);

timerIdRef.current = setTimeout(...);  // No re-render happens
```

**Key difference from useState:**
- `useState`: Changing the value triggers re-render
- `useRef`: Changing `.current` does nothing, component keeps running

---

### useMemo & useCallback - Skip expensive work

Sometimes our component does heavy calculations or creates functions. If the inputs haven't changed, why recalculate?

**useMemo - Cache a calculated value:**
```javascript
const sortedList = useMemo(() => {
  return items.sort((a, b) => a.price - b.price);
}, [items]);
```

Only re-sorts when `items` changes. Otherwise, returns the cached result.

**useCallback - Cache a function:**
```javascript
const handleClick = useCallback(() => {
  console.log(userId);
}, [userId]);
```

Same function reference every render (unless `userId` changes). Useful when passing callbacks to optimized child components.

**When to use:** Only when we have an actual performance problem. Don't use these everywhere.

---

## Why Hooks Must Be at the Top Level

React doesn't track hooks by name. It tracks them by **the order we call them**.

```javascript
function Component() {
  const [name, setName] = useState('');      // Hook #1
  const [age, setAge] = useState(0);         // Hook #2

  // React's internal array: [nameState, ageState]
}
```

If we put hooks inside conditions, the order changes between renders. React gets confused:

```javascript
// BAD - DON'T DO THIS
function Component() {
  if (someCondition) {
    const [name, setName] = useState('');  // Sometimes Hook #1, sometimes not!
  }
  const [age, setAge] = useState(0);       // Sometimes Hook #1, sometimes Hook #2
}
```

React expects the same hooks in the same order every single render.

---

## useReducer - useState's Big Brother

When we have complex state with multiple related values, `useReducer` organizes it better than multiple `useState` calls.

```javascript
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });

// To update:
dispatch({ type: 'increment' });
```

**When to use:**
- Multiple state values that change together
- Complex update logic
- When next state depends on previous state in complicated ways

**Think of it as:** Instead of saying "set count to X", we say "here's what happened, figure out the new state."

---

## Context API - Pass Data Deep Without Props

### The Problem

We have data at the top of our app, but need it deep in the tree:

```
App (has user data)
  └─ Layout (doesn't need user, just passes it down)
      └─ Sidebar (doesn't need user, just passes it down)
          └─ UserMenu (FINALLY uses user)
```

This is called "prop drilling" - passing props through components that don't need them.

### The Solution - Context

Context creates a "wormhole" for data. Put it at the top, grab it anywhere below.

**Step 1: Create context**
```javascript
const UserContext = createContext();
```

**Step 2: Provide the data**
```javascript
function App() {
  const [user, setUser] = useState(null);

  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}
```

**Step 3: Use it anywhere below**
```javascript
function UserMenu() {
  const user = useContext(UserContext);
  return <div>{user?.name}</div>;
}
```

Layout and Sidebar don't need to know about `user` at all.

---

## Better Pattern - Custom Provider + Hook

Instead of exposing the raw context, create a provider component and custom hook:

```javascript
// UserContext.js
const UserContext = createContext();

export function UserProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = (userData) => setUser(userData);
  const logout = () => setUser(null);

  return (
    <UserContext.Provider value={{ user, login, logout }}>
      {children}
    </UserContext.Provider>
  );
}

export function useUser() {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used inside UserProvider');
  }
  return context;
}
```

**Why this is better:**
- Logic is encapsulated (login/logout functions live with the state)
- Error handling (throws error if used outside provider)
- Cleaner API for consumers

**Usage:**
```javascript
// Wrap the app
<UserProvider>
  <App />
</UserProvider>

// Use anywhere
function AnyComponent() {
  const { user, login, logout } = useUser();
  // ...
}
```

---

## Context + Reducer = Powerful State Management

For complex global state, we combine context with reducer:

```javascript
const CartContext = createContext();

function cartReducer(state, action) {
  switch (action.type) {
    case 'add':
      return [...state, action.item];
    case 'remove':
      return state.filter(item => item.id !== action.id);
    case 'clear':
      return [];
    default:
      return state;
  }
}

export function CartProvider({ children }) {
  const [cart, dispatch] = useReducer(cartReducer, []);

  const addToCart = (item) => dispatch({ type: 'add', item });
  const removeFromCart = (id) => dispatch({ type: 'remove', id });
  const clearCart = () => dispatch({ type: 'clear' });

  return (
    <CartContext.Provider value={{ cart, addToCart, removeFromCart, clearCart }}>
      {children}
    </CartContext.Provider>
  );
}

export function useCart() {
  return useContext(CartContext);
}
```

Now we have a mini-Redux without any extra libraries.

---

## Key Rules

1. **Hooks always at the top level** - Never in loops, conditions, or after returns
2. **Don't put everything in context** - Only truly global stuff (theme, user, language)
3. **List all dependencies** - If `useEffect` uses a variable, put it in the dependency array
4. **Don't optimize early** - Start with `useState`, only add `useMemo`/`useCallback` if we measure performance issues

---

## One-Line Summary

**Hooks = React's memory system for function components**

Before hooks, React had no way to remember things in function components. Now it does.
