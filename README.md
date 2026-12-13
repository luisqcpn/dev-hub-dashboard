# DevHub Dashboard

A modular dashboard built to practise static typing, separation of concerns and global state management. It covers the whole path from consuming an external API, to modelling the data, to checking the app's behaviour with automated tests.

## Stack

- **Next.js 15** (App Router)
- **React 19**
- **TypeScript**
- **Zustand** (global state)
- **styled-components** (styling and theming)
- **Axios** (HTTP requests)
- **Jest + Testing Library** (unit tests)

## Features

- Fetches data from the public API `jsonplaceholder.typicode.com`
- Maps the response into a typed `Dev` model with TypeScript
- Filters developers by profile: `frontend`, `backend` and `fullstack`
- Favourite / unfavourite developers with **global state in Zustand**
- **Light / dark theme** toggle with styled-components + Zustand
- Unit tests for a component (`DevCard`) and for the store (`DevStore`)

## Run locally

```bash
npm install     # install dependencies
npm run dev     # start the dev server at http://localhost:3000
npm test        # run the tests
```
