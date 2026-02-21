# Feral
*A no-build reactive frontend library.*

Modern frontend development has been infected by a plague of over-engineered frameworks, complex build steps, and bloated bundlers. Feral is built on a simple philosophy: languages and technologies are tools to achieve a goal, not trends to chase. 

Feral is a lean, dependency-free JavaScript library that provides pure runtime reactivity. It runs natively in the browser without compilation, keeping your stack fast and your codebase sane.

## Why Feral?
* **Zero Build Steps:** No Webpack, no Vite, no bundlers required to run your UI.
* **Pure Runtime:** Uses native ES modules loaded directly in the browser. What you write is exactly what runs.
* **Painless Debugging:** Since there is no compilation step, you debug the exact code you wrote natively in the browser's dev tools without wrestling with source maps.
* **Pragmatic:** Designed for engineers who want to bind state to the DOM efficiently and get back to solving real problems.

## Installation (The Anti-Install)
There is no `npm install` and no heavy `node_modules` folder. Just drop `feral.js` into your project and load it directly as a native browser module.
