https://app.pluralsight.com/library/courses/react-js-getting-started/

# Course Overview
- Stateful function components with React hooks
- More verbose class components
- React's design concepts; JSX and event handlers, data and APIs; React hooks; communicating between components; creating local dev environment

# The Basics
## Introduction
- React 16.8+
- Some JS basics: http://jscomplete.com/js-labs
- Common JS issues when using React: https://jscomplete.com/react-cfp

## Why React?
- Library not a framework to build UIs (not a complete solution)
- React is declarative for 'dynamic data' UIs
- Frameworks have limited flexibility (e.g. conventions) and feature-rich (and so hard to customise)
- "Write programs that do one thing and do it well. Write programs to work together. Write programs to handle text streams, because that is a univeral interface. " Doug McIlory
- React - A "language" to model the state of UIs, not the transactions on them
- The "virtual" browser (vs. DOM API)
- "Just JavaScript"
- React Native allows leveraging same knowledge for mobile apps
- Defines a declarative language to model UI and state. Define the UI in terms of a final state, just like a function. **This is widely considered the key strength of React**.  See http://jscomplete.com/why-react/

## React's Basic Concepts
1. Components (can be vanilla JS functions)
- Input: props, state | Output: UI
- Reusable and composable
- `<Component />`
- Can manage a private state
2. Reactive updates
- When the state changes (the Input) the output is updated (the UI)
- React will react
- Updates the browser automatically (the parts of the DOM that need updating)
3. - Virtual views in memory: generate HTML using JavaScript, no HTML template language, virtual DOM/tree reconciliation
- Component types: function (much simpler), class (more powerful)
- props (immutable) and state (mutable) => Component => DOM
- JSX is NOT HTML - JSX is compiled to React function calls e.g. `React.createElement()` which is shipped to the browser.  React can ship these to the browser which React can ship to the browser to efficiently be performed on the DOM in the browser

## Your First React Component
- A button that records the number of times it is clicked
- http://jscomplete.com/playground
- Install React Developer Tools browser extension
- React Developer Tools displays props and state.  State values can be updated in the extension and trigger component update in the app
- Use jsdrops.com links to go to start of each step in this course
- JSX JavaScript library
- Babel - compiles JSX into JavaScript that is executed in the browser, e.g. `React.createElement()`
- A simple function component - https://jscomplete.com/playground/rgs1.1

## Your First React Hooks
- Using a React hook () - https://jscomplete.com/playground/rgs1.3

## Your First One-way Data Flow
- Data and functions flow in one drection: from parent component to child components
- `props` is passed to every component and contains key/value pairs. The values can be data or a function
- A Component design consideration is to only pass data/functions that the component should be concerned with (separaton of concerns)
- When deciding where in a Component to define state, it should in the closest parent component containing all the child components that require access to the state

## Components Reusability





