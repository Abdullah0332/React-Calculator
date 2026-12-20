# React Calculator

A basic calculator built with React class components. The project was created with Create React App.

## Features

- Addition, subtraction, multiplication and division
- Decimal numbers
- `C` to reset and `DEL` to remove the last digit
- The pending number and operator are shown above the input

## Built with

React, Material UI, Create React App

## Project structure

```
src/App.js                  Calculator state, logic and button layout
src/components/Button.js    Button component
src/components/Style.css    Styles
```

## Getting started

```
npm install
npm start
```

The app opens on `http://localhost:3000`. `npm run build` creates a production build in `build/`.

## Status and limitations

Learning project from 2020. It uses older library versions and may need an older Node.js release.

- Only the last operator is applied when `=` is pressed, so chained input such as `1 + 2 + 3` is not added up in full.
- The result is calculated with JavaScript `eval`.
