# Module 6 Week 3 Day 2 Exercise

This repository contains a React Router v6 practice project built for the Module 6 Week 3 Day 2 in-class exercise. The application demonstrates basic routing, nested routes, and dynamic route parameters with `react-router-dom`.

## Project Overview

The React app is located in `react-router-example` and includes:

- A `Home` page at `/`
- An `About` page at `/about`
- A `Posts` page at `/posts`
- Dynamic blog post pages at `/posts/:slug`
- Navigation with `Link`
- Nested routing with `Outlet`

The routing logic for the exercise is primarily implemented in `react-router-example/src/App.js`.

## Technologies Used

- React
- React Router DOM v6
- Create React App
- JavaScript

## Routes

| Route | Description |
| --- | --- |
| `/` | Home view |
| `/about` | About view |
| `/posts` | Blog post list |
| `/posts/1` | First blog post |
| `/posts/2` | Second blog post |

## Folder Structure

```text
m6-w3-d2-exercise/
|-- Instructions/
|   `-- Module6-Week3-Day2-Exercise.pdf
|-- react-router-example/
|   |-- public/
|   |-- src/
|   |   |-- App.js
|   |   |-- App.test.js
|   |   `-- index.js
|   |-- package.json
|   `-- README.md
`-- README.md
```

## Getting Started

1. Open a terminal in the repository root.
2. Move into the project folder:

```bash
cd react-router-example
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm start
```

5. Visit `http://localhost:3000` in your browser.

## Available Commands

Run these from the `react-router-example` directory.

### `npm start`

Runs the app in development mode.

### `npm test -- --watchAll=false`

Runs the test suite once.

### `npm run build`

Creates a production build in the `build` folder.

## Learning Goals

- Set up `BrowserRouter`
- Define routes with `Routes` and `Route`
- Create navigation with `Link`
- Render nested route content with `Outlet`
- Read dynamic route params with `useParams`

## Reference

The assignment instructions are included in `Instructions/Module6-Week3-Day2-Exercise.pdf`.
