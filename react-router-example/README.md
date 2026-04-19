# React Router Example

This project is a simple React Router v6 demo created for the Module 6 Week 3 Day 2 exercise. It demonstrates basic page navigation, nested routes, and dynamic route parameters in a React application.

## Features

- Home route
- About route
- Posts route
- Nested post list
- Dynamic blog post pages using `useParams`
- Navigation links built with `Link`

## Routes

| Route | View |
| --- | --- |
| `/` | Home |
| `/about` | About |
| `/posts` | Blog post list |
| `/posts/:slug` | Individual blog post |

## Setup

Install dependencies:

```bash
npm install
```

Start the app:

```bash
npm start
```

Open `http://localhost:3000` in your browser.

## Scripts

### `npm start`

Runs the development server.

### `npm test -- --watchAll=false`

Runs the test suite once.

### `npm run build`

Builds the app for production.

## Main File

Most of the assignment logic is implemented in `src/App.js`.
