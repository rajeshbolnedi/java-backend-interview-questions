# React / Frontend

71 questions. Each answer is one or two technical points.

- **Walk through the end-to-end authentication flow using Spring Security with JWT, starting from the React frontend.**

  - The React app posts credentials to the login API, keeps the short-lived access token in memory, and keeps the refresh token in an HttpOnly cookie.
  - Later calls send `Authorization: Bearer`. A 401 triggers one refresh and a retry. Logout clears both tokens.

- **How would you secure a single-page application (SPA) — which protocols would you use?**

  - OAuth2 with authorization-code and PKCE against the company identity provider. The SPA never sees the client secret.
  - APIs are resource servers and accept only the issued JWT.

- **Why do we use a wrapper in JavaScript when working with numbers?**

  - `Number` is a 64-bit float, so big integers and money lose precision.
  - I wrap those in a decimal library, or I keep money as integer cents, and I avoid `==` on floats.

- **How did you handle state management in your frontend (Angular/React)?**

  - Server data stays in a query cache. UI-only state, such as which panel is open, stays in component state or a small store.
  - I do not copy API responses into a second global store.

- **Did you use a state library (NgRx / Redux — store, actions, reducers, effects) or a custom approach?**

  - For a large Angular app I used NgRx: a component dispatches an action, an effect calls the API, and a reducer writes the result.
  - For a smaller React app, React Query plus local `useState` was enough. Redux is worth it when many screens share the same client workflow.

- **How did you implement shared state storage (services, `BehaviorSubject`, context)?**

  - In Angular, a service holds a `BehaviorSubject` and components subscribe. In React, context is only for data that is truly global, such as the current user and the theme.
  - Lists and forms do not go in context, because every consumer re-renders.

- **How would you manage state for a list of customers?**

  - The list, page, and filter live in the server-state cache, keyed by those parameters. Selecting a row is local state.
  - A successful edit invalidates that query so the list refetches.

- **How would you design state management using computed functions/signals instead of Observables?**

  - A signal holds the source value, and a `computed` derives the view, so the template reads it without a manual subscribe.
  - I use signals for synchronous UI state and keep Observables or async/await for HTTP.

### Components, rendering, and hooks

- **Why do you write functional components instead of class components?**

  - Hooks cover state and side effects, so a component is a function that returns JSX.
  - I open a class component only when the file is already legacy.

- **What causes a React component to re-render, and how do you stop a child from re-rendering when nothing it uses changed?**

  - New state, a new prop, or a new context value re-renders that component and its children.
  - I wrap the child in `React.memo`, and I stabilize the props that were breaking the memo with `useCallback` and `useMemo`.

- **What is the virtual DOM, and what does React actually change on the page?**

  - React diffs the new in-memory tree against the previous one and patches only the DOM nodes that changed.
  - The browser does not rebuild the page on every state update.

- **Why does each row in a list need a key, and why is the array index a bad key?**

  - The key is how React matches a row to its existing DOM node.
  - An index stops matching as soon as the list is sorted, filtered, or inserted into, so I use a stable id from the data.

- **What is a custom hook, and what rules do you follow when you write one?**

  - It is a function named with `use` that shares stateful logic, such as a fetch.
  - I call hooks at the top level only, never inside a condition, a loop, or a nested function.

- **How do you use `useEffect`, and what is the dependency array for?**

  - It runs after the browser paints, which is where fetch, subscriptions, and timers belong.
  - An empty array runs on mount, listed values re-run the effect when they change, and the function I return cancels the subscription or the request.

- **When would you use `useLayoutEffect` instead of `useEffect`?**

  - Almost never. I use it only when I must read the DOM and adjust layout before paint, such as positioning a tooltip.
  - It blocks the paint, and `useEffect` does not.

- **How do you keep a route out of the first JavaScript download?**

  - The route component is loaded with `React.lazy`, and `Suspense` shows a fallback until that chunk arrives.
  - The user downloads the page when they open it, not on first load.

### Data, forms, and shared state

- **Walk through what happens when a screen dispatches a Redux action.**

  - The component dispatches a plain action, a pure reducer returns the next state, and components whose selectors read that slice re-render.
  - Async calls live in middleware such as Thunk, not in the reducer.

- **When is the Context API enough, and when do you add Redux?**

  - Context is enough for the current user, the theme, or the locale, because those change rarely.
  - I add Redux when many screens share a workflow that updates often and I want the action history while debugging.

- **What is prop drilling, and how do you remove it?**

  - Prop drilling is passing a value through components that never use it.
  - I put it in context when it is truly global, or I render the child next to the data so the middle layers disappear.

- **What is the difference between a controlled and an uncontrolled input, and when do you use React Hook Form?**

  - A controlled input keeps its value in React state, so I can validate on each change. An uncontrolled input leaves the value in the DOM.
  - I use React Hook Form for large forms because it stays uncontrolled and does not re-render the form on every keystroke.

- **How do you load and cache data from a Spring API in React?**

  - A one-off screen can call `fetch` or Axios inside `useEffect` and ignore the result after unmount.
  - In the app I use React Query, which owns loading, error, cache, and refetch, so each screen does not rebuild that with `useState`.

### Testing, the API, and the build

- **A React screen is slow. How do you find the cause before you change code?**

  - I record a Profiler trace first. The fixes that usually show up are `React.memo` on the boundary that re-renders, virtualizing a long list, and splitting the route.
  - I do not wrap every component in memo.

- **How do you test a React screen?**

  - React Testing Library renders it and I assert on what the user sees and does, not on state internals.
  - Jest covers pure functions. Cypress or Playwright covers a few full journeys.

- **The browser blocks the React app from calling the API on another origin. What is that, and how do you fix it?**

  - That is CORS, and the browser enforces it. In development I proxy `/api` through the dev server.
  - In production Spring sends `Access-Control-Allow-Origin` for the real frontend origin. React cannot disable the check.

- **What should the production frontend build do to the bundle?**

  - The bundler code-splits, drops unused imports, and minifies.
  - Output filenames include a content hash so a new deploy is not stuck behind an old cached file.

- **When do you choose a single-page app, and when do you render on the server?**

  - A SPA fits a logged-in app where the next screen should be instant after the first load.
  - I render on the server, or statically, when search ranking or first paint matters, which is the Next.js case.

- **What does the frontend pipeline run before production?**

  - A pull request installs dependencies, builds, and runs the unit tests plus the critical end-to-end tests.
  - The merge publishes the hashed build to the static host or CDN.

### React basics that interviews still ask

- **What is React, and why use it for a frontend?**

  - React builds the UI from components and re-renders the parts whose data changed.
  - I use it when the screen is interactive and the team already works in JavaScript or TypeScript.

- **How is React different from Angular?**

  - React is a UI library. Routing, forms, and HTTP are separate choices.
  - Angular is a full framework with those pieces, dependency injection, and TypeScript built in.

- **What is JSX?**

  - JSX is HTML-like syntax inside JavaScript. The compiler turns it into `React.createElement` calls.
  - I use it because the markup and the data it shows stay in one component.

- **What are state and props?**

  - Props are inputs from the parent and the child does not change them. State is data the component owns and updates with `useState` or a reducer.
  - A state change re-renders that component.

- **How does `useState` work?**

  - `useState` returns the current value and a setter. Calling the setter schedules a re-render with the new value, and the next render sees that new value.
  - I pass a function to the setter when the next value depends on the previous one.

- **What is lifting state up?**

  - When two siblings need the same value, I move that state to their parent and pass it down.
  - Each child receives the value and a callback to request a change.

- **What are the class component lifecycle methods?**

  - `constructor` sets initial state. `render` returns the UI. `componentDidMount` runs after the first paint, `componentDidUpdate` after a later render, and `componentWillUnmount` cleans up.
  - New code uses hooks for the same moments.

- **How do you fetch data with hooks?**

  - I start the request in `useEffect`, store the result in state, and ignore or abort it if the component unmounts.
  - In the app I prefer React Query so loading, error, and cache are not rebuilt in every screen.

- **What is the Context API?**

  - Context passes a value to descendants without threading props through every layer. I use it for the current user, theme, or locale.
  - A value that changes often belongs in a store or a query cache, because every consumer re-renders.

- **What is `React.memo`, and how is it different from `PureComponent`?**

  - `React.memo` skips a function component re-render when its props are shallow-equal to the last props. `PureComponent` does the same shallow check for a class component.
  - Both fail if a parent passes a new object or function every time.

- **What is reconciliation?**

  - Reconciliation is React comparing the new element tree with the previous one and updating only the DOM that changed.
  - Keys tell React which list item is which across that comparison.

- **How do you style a React app?**

  - A component can use a CSS file, a CSS module, or a CSS-in-JS library. I pick one approach per app.
  - Inline styles are for a value that truly depends on state, not for the whole layout.

- **What is React Router, and how do you make a dynamic route?**

  - React Router maps a URL to a component without a full page reload. A path such as `/claims/:id` is dynamic, and `useParams` reads the id.
  - `useNavigate` changes the route from code.

- **What is a higher-order component?**

  - A higher-order component is a function that takes a component and returns a new one with extra behavior, such as requiring a login.
  - Hooks replaced most of these wrappers.

- **How do you handle a form in React?**

  - A controlled form keeps each field in state and validates on change or submit.
  - For a large form I use React Hook Form so typing does not re-render the whole form.

- **What is a React fragment?**

  - A fragment groups children without adding an extra DOM node.
  - I use `<>...</>` when a component must return several elements and the parent layout cannot tolerate a wrapper `div`.

- **What is an error boundary?**

  - An error boundary is a class component that catches a render error in its children and shows a fallback.
  - It does not catch errors in event handlers or in async code. Those I handle where they happen.

### Redux

- **What is Redux, and what are its three principles?**

  - Redux keeps shared client state in one store.
  - The state is read-only except through an action, changes are made by pure reducers, and there is one store.

- **What is an action, a reducer, and the store?**

  - An action is a plain object with a `type` and optional payload. A reducer takes the current state and the action and returns the next state.
  - The store holds that state and accepts `dispatch`.

- **What is Redux middleware, and what does redux-thunk do?**

  - Middleware sits between `dispatch` and the reducer.
  - Thunk lets an action creator return a function, so it can call an API and then dispatch the success or failure action. The reducer stays synchronous.

- **How do `useSelector` and `useDispatch` connect a component to Redux?**

  - `useSelector` reads a slice and re-renders when that slice changes. `useDispatch` returns the store's `dispatch`.
  - I select the smallest slice the component needs so an unrelated update does not re-render it.

- **What does Redux Toolkit change?**

  - Toolkit is the current way to write Redux. `createSlice` generates actions and a reducer, and Immer lets the reducer code look mutable while the stored state stays immutable.
  - I use it instead of hand-written action types.

### More React and Redux questions

- **What is a React component, and how do you create one?**

  - A component is a function that takes props and returns JSX. I name it with a capital letter and export it.
  - A class component is the older form, with `render` returning the JSX.

- **How do you handle an event in React?**

  - I pass a function, such as `onClick={handleSave}`. React calls it with the event.
  - I do not call `handleSave()` in the JSX unless I wrap it, because that would run on every render.

- **How do you pass data between components?**

  - A parent passes data down as props. A child asks the parent to change data by calling a callback prop.
  - Components that are not related share context, a store, or a query cache.

- **How does a child update a parent component?**

  - The parent owns the state and passes a setter down. The child calls that function with the new value.
  - The child does not reach into the parent's state directly.

- **What is the `children` prop?**

  - `children` is whatever is placed between a component's opening and closing tags.
  - A layout or a card uses it to wrap content it does not know in advance.

- **What is a render prop?**

  - A render prop is a function prop that returns the UI to show. The parent owns the behavior, and the caller decides the markup.
  - Custom hooks replaced most render props.

- **How do you guard a route in React?**

  - A wrapper reads the auth state and renders the page or redirects to login.
  - The API still enforces the rule. A hidden route is not security.

- **What is a React portal?**

  - A portal renders children into a DOM node outside the parent, usually `document.body`.
  - I use it for a modal or a tooltip so overflow and stacking on the parent do not clip it.

- **How do you type props in a React TypeScript component?**

  - I define an interface for the props and use it on the function: `function ClaimCard({ id }: ClaimCardProps)`. Optional fields use `?`.
  - I do not type props as `any`.

- **How do you upload a file from React?**

  - The input is `type="file"`. I put the file in `FormData` and post it.
  - I do not set `Content-Type` myself, because the browser adds the multipart boundary.

- **How do you make a React app accessible?**

  - I use real buttons and labels, keep focus visible, and give images alt text. ARIA is for a widget HTML cannot express.
  - A `div` with an `onClick` is not a button.

- **How do you add more than one language to a React app?**

  - Strings live in message files, and a library such as `react-intl` picks the locale. Dates and numbers are formatted for that locale.
  - I do not hard-code English in the component.

- **How do you structure a large React app?**

  - I group by feature: the screen, its hooks, and its API calls live together. Shared UI goes in a small components folder.
  - The route file only wires pages.

- **How is Redux different from local component state?**

  - Local state belongs to one component. Redux holds state that many screens read and update through actions.
  - A form field stays local. The signed-in user and a multi-step workflow can go in the store.

- **Why must Redux state be immutable?**

  - Redux and `useSelector` detect a change by reference. Mutating the old object can leave the UI showing stale data.
  - I return a new object, or I let Toolkit's Immer do that.

- **What does `combineReducers` do?**

  - It joins slice reducers into one root reducer. Each slice owns one key of the state.
  - Toolkit's `configureStore` does this from the reducer map.

- **What is a selector, and what does Reselect add?**

  - A selector reads a value from the store.
  - Reselect memoizes a derived value so the component does not recompute it, and does not re-render, when the inputs did not change.

- **How is redux-saga different from redux-thunk?**

  - Thunk runs an async function and dispatches plain actions. Saga listens for actions and runs a generator, which is easier when the flow must cancel, debounce, or race.
  - I use thunk or RTK Query unless the workflow needs that.

- **What does the React-Redux `Provider` do?**

  - `Provider` puts the store on context so `useSelector` and `useDispatch` can reach it.
  - It wraps the app once, near the root.

- **Why normalize Redux state?**

  - A normalized store keeps each entity once, keyed by id, and lists hold ids.
  - Updating one claim then changes one object. Nested copies drift out of sync.

- **How do you test a reducer?**

  - A reducer is a pure function. I call it with a state and an action and assert the next state.
  - I do not render a component to test that.

- **Should an access token live in the Redux store?**

  - No. Store state is readable from JavaScript and often logged by DevTools.
  - I keep the access token in memory and the refresh token in an HttpOnly cookie. Redux can hold the user profile, not the secret.

## System flow

```mermaid
flowchart LR
  subgraph request [Request]
    browser[Browser] --> bundle[JavaScript bundle]
    bundle --> router[Router]
    router --> guard[Route guard]
    guard --> page[Page component]
    page --> child[Child component]
    child --> hooks[Hooks]
    hooks --> state[Local state]
    child --> query[Server-state cache]
    query --> http[HTTP client]
    http --> cors[CORS]
    cors --> api[Spring API]
  end
  subgraph stateflow [Shared state]
    child --> dispatch[Dispatch]
    dispatch --> action[Action]
    action --> middleware[Thunk or saga]
    middleware --> reducer[Reducer]
    reducer --> store[Store]
    store --> selector[Selector]
    selector --> child
    child --> context[Context]
    context --> child
  end
  subgraph response [Response]
    api --> cors
    cors --> http
    http --> query
    query --> child
    child --> vdom[Virtual DOM]
    vdom --> dom[DOM]
    dom --> browser
    login[Login] --> token[Access token in memory]
    token --> http
    login --> cookie[Refresh token cookie]
  end
```
