## 1. What is JSX, and why is it used?

    JSX is a syntax extension for JavaScript that looks like HTML.
    It makes writing UI components easier and more readable.
    React converts JSX into JavaScript (React.createElement) behind the scenes.

## 2. What is the difference between State and Props?

    State → Local data, managed within a component, can change over time.
    Props → Data passed from parent to child component, read-only.

## 3. What is the useState hook, and how does it work?

    useState is a React hook to manage state in functional components.
    It returns two values: the current state and a function to update it.

## 4. How can you share state between components in React?

     Lift the state up to the common parent component.
     Pass the state and updater function down as props to child components.

## 5. How is event handling done in React?

     React uses camelCase syntax for events (e.g., onClick, onChange).
     Event handlers are passed as functions.
