# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

NOTES
package.json- it the brain of the project 
npm run dev → starts your project

npm run build → prepares your project for deployment

main.jsx
this is where the app starts 

🧩 What Is a Component?

React is built using components.

A component is like a small reusable piece of UI.

Example:

function Button() {
  return <button>Click Me</button>;
}

You can reuse that button anywhere.

Think of components like:

Lego blocks 🧱

Small pieces that build a big website

🔁 Why Do Developers Love React?

Because:

It uses components

It updates the page without reloading

It makes large apps easier to manage

Big companies use it

For example:

Facebook

Instagram

Netflix

🧠 Big Picture

HTML → structure
CSS → styling
JavaScript → behavior
React → smarter way to combine them

Now let me ask you something small 💛

When you created your React project, did you see files like:

App.jsx

main.jsx

package.json

If yes, I can explain what each one does in a very simple way.

We build your understanding step by step.

yes

Good Mary 💛 now we build real understanding.

When you created your React project (probably with Vite), you saw files like:

main.jsx

App.jsx

package.json

Let’s break them down slowly and clearly.

📦 1️⃣ package.json — The Brain of the Project

Think of package.json as:

👉 The ID card of your project
👉 The manager file

Inside it you’ll see:

Project name

Dependencies (like React)

Scripts (commands you can run)

Example inside:

{
  "name": "my-app",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
What this means:

npm run dev → starts your project

npm run build → prepares your project for deployment

It also lists:

react

react-dom

Those are the libraries your project needs.

⚡ 2️⃣ main.jsx — The Entry Point

This is where your app starts.

Example:

import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <App />
);
What this does:

Imports React

Imports your App component

Finds <div id="root"></div> in index.html

Renders your App inside it

Think of it like:

🚪 main.jsx = the door into your app

🧩 3️⃣ App.jsx — The Main Component

Example:

function App() {
  return (
    <div>
      <h1>Hello Mary</h1>
    </div>
  );
}

export default App;

This is your main UI.

Everything you see on the screen usually starts here.

🏗 How Everything Connects

Here’s what really happens:

Browser loads index.html

It sees <div id="root"></div>

main.jsx puts <App /> inside it

App.jsx displays your content

So:

index.html → main.jsx → App.jsx → screen

🧠 Now Let Me Make Sure You Really Understand

If you change this:

<h1>Hello Mary</h1>

to:

<h1>I am learning React</h1>