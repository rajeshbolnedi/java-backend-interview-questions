# React / Frontend

27 questions. Each answer is what you would say out loud.

- Walk through the end-to-end authentication flow using Spring Security with JWT, starting from the React frontend.

  The React app posts credentials to the login API, stores the short-lived access token in memory and the refresh token in an HttpOnly cookie, and sends `Authorization: Bearer` on later calls. When the API returns 401, the app calls the refresh endpoint once and retries. Logout clears both.

- How would you secure a single-page application (SPA) — which protocols would you use?

  OAuth2 with authorization-code and PKCE against the company identity provider. The SPA never sees the client secret. APIs are resource servers that only accept the issued JWT.

- Why do we use a wrapper in JavaScript when working with numbers?

  `Number` is a 64-bit float, so big integers and money lose precision. I wrap those in a decimal library, or I keep money as integer cents, and I avoid `==` on floats.

- How did you handle state management in your frontend (Angular/React)?

  Server data stays in a query cache. UI-only state, such as which panel is open, stays in component state or a small store. I do not copy API responses into a second global store.

- Did you use a state library (NgRx / Redux — store, actions, reducers, effects) or a custom approach?

  For a large Angular app I used NgRx: a component dispatches an action, an effect calls the API, and a reducer writes the result. For a smaller React app, React Query plus local `useState` was enough. Redux is worth it when many screens share the same client workflow.

- How did you implement shared state storage (services, `BehaviorSubject`, context)?

  In Angular, a service holds a `BehaviorSubject` and components subscribe. In React, context is only for data that is truly global, such as the current user and the theme. Lists and forms do not go in context, because every consumer re-renders.

- How would you manage state for a list of customers?

  The list, page, and filter live in the server-state cache, keyed by those parameters. Selecting a row is local state. A successful edit invalidates that query so the list refetches.

- How would you design state management using computed functions/signals instead of Observables?

  A signal holds the source value, and a `computed` derives the view, so the template reads it without a manual subscribe. I use signals for synchronous UI state and keep Observables or async/await for HTTP.

### Components, rendering, and hooks

- Why do you write functional components instead of class components?

  Hooks cover state and side effects, so a component is a function that returns JSX. I open a class component only when the file is already legacy.

- What causes a React component to re-render, and how do you stop a child from re-rendering when nothing it uses changed?

  New state, a new prop, or a new context value re-renders that component and its children. I wrap the child in `React.memo`, and I stabilize the props that were breaking the memo with `useCallback` and `useMemo`.

- What is the virtual DOM, and what does React actually change on the page?

  React diffs the new in-memory tree against the previous one and patches only the DOM nodes that changed. The browser does not rebuild the page on every state update.

- Why does each row in a list need a key, and why is the array index a bad key?

  The key is how React matches a row to its existing DOM node. An index stops matching as soon as the list is sorted, filtered, or inserted into, so I use a stable id from the data.

- What is a custom hook, and what rules do you follow when you write one?

  It is a function named with `use` that shares stateful logic, such as a fetch. I call hooks at the top level only, never inside a condition, a loop, or a nested function.

- How do you use `useEffect`, and what is the dependency array for?

  It runs after the browser paints, which is where fetch, subscriptions, and timers belong. An empty array runs on mount, listed values re-run the effect when they change, and the function I return cancels the subscription or the request.

- When would you use `useLayoutEffect` instead of `useEffect`?

  Almost never. I use it only when I must read the DOM and adjust layout before paint, such as positioning a tooltip, because it blocks the paint and `useEffect` does not.

- How do you keep a route out of the first JavaScript download?

  The route component is loaded with `React.lazy`, and `Suspense` shows a fallback until that chunk arrives. The user downloads the page when they open it, not on first load.

### Data, forms, and shared state

- Walk through what happens when a screen dispatches a Redux action.

  The component dispatches a plain action, a pure reducer returns the next state, and components whose selectors read that slice re-render. Async calls live in middleware such as Thunk, not in the reducer.

- When is the Context API enough, and when do you add Redux?

  Context is enough for the current user, the theme, or the locale, because those change rarely. I add Redux when many screens share a workflow that updates often and I want the action history while debugging.

- What is prop drilling, and how do you remove it?

  Prop drilling is passing a value through components that never use it. I put it in context when it is truly global, or I render the child next to the data so the middle layers disappear.

- What is the difference between a controlled and an uncontrolled input, and when do you use React Hook Form?

  A controlled input keeps its value in React state, so I can validate on each change. An uncontrolled input leaves the value in the DOM. I use React Hook Form for large forms because it stays uncontrolled and does not re-render the form on every keystroke.

- How do you load and cache data from a Spring API in React?

  A one-off screen can call `fetch` or Axios inside `useEffect` and ignore the result after unmount. In the app I use React Query, which owns loading, error, cache, and refetch, so each screen does not rebuild that with `useState`.

### Testing, the API, and the build

- A React screen is slow. How do you find the cause before you change code?

  I record a Profiler trace first. The fixes that usually show up are `React.memo` on the boundary that re-renders, virtualizing a long list, and splitting the route. I do not wrap every component in memo.

- How do you test a React screen?

  React Testing Library renders it and I assert on what the user sees and does, not on state internals. Jest covers pure functions. Cypress or Playwright covers a few full journeys.

- The browser blocks the React app from calling the API on another origin. What is that, and how do you fix it?

  That is CORS, and the browser enforces it. In development I proxy `/api` through the dev server. In production Spring sends `Access-Control-Allow-Origin` for the real frontend origin. React cannot disable the check.

- What should the production frontend build do to the bundle?

  The bundler code-splits, drops unused imports, and minifies. Output filenames include a content hash so a new deploy is not stuck behind an old cached file.

- When do you choose a single-page app, and when do you render on the server?

  A SPA fits a logged-in app where the next screen should be instant after the first load. I render on the server, or statically, when search ranking or first paint matters, which is the Next.js case.

- What does the frontend pipeline run before production?

  A pull request installs dependencies, builds, and runs the unit tests plus the critical end-to-end tests. The merge publishes the hashed build to the static host or CDN.
