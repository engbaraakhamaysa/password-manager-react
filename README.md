# Password Manager — Frontend

A React application for managing saved password records and user accounts. It connects to the dedicated Express and MongoDB backend through a REST API.

**Backend:** [password-manager-node](https://github.com/engbaraakhamaysa/password-manager-node)

## Features

- Registration and login.
- Protected routes for signed-in users.
- User password-record list, creation, editing, and deletion.
- Profile and settings pages.
- Role-specific navigation and administrative user-management screens.
- API requests through centralized Axios configuration.
- Authentication state, custom hooks, reusable components, and CSS styling.

## Tech Stack

React, JavaScript, React Router, Axios, JWT, React Select, and Create React App.

## Application Structure

~~~mermaid
flowchart LR
    P[Pages and components] --> H[Custom hooks and auth context]
    H --> S[API services]
    S --> X[Axios client]
    X --> B[Password Manager backend]
~~~

The Axios interceptor attaches the saved bearer token to authenticated requests.

## Getting Started

### 1. Start the backend

Follow the [backend setup guide](https://github.com/engbaraakhamaysa/password-manager-node) first. The frontend currently expects the API at:

~~~text
http://localhost:5000/api
~~~

If the backend uses another address, update the Axios base URL in `src/api/api.js`.

### 2. Install and run

~~~bash
git clone https://github.com/engbaraakhamaysa/password-manager-react.git
cd password-manager-react
npm ci
npm start
~~~

Open `http://localhost:3000` in your browser. Use demonstration accounts and sample password records only.

## Main Routes

| Route | Page |
| --- | --- |
| `/` | Home |
| `/login` | Login |
| `/register` | Registration |
| `/profile` | User profile |
| `/settings` | Account settings |
| `/user/passwords` | Password records |
| `/user/passwords/add` | Create a record |
| `/user/passwords/edit/:id` | Edit a record |
| `/admin/users` | Admin user management |
| `/admin/users/:id` | Admin user details |

## Project Structure

~~~text
src/
├── api/
├── components/
├── constants/
├── context/
├── hooks/
├── pages/
├── services/
├── styles/
├── utils/
└── App.js
~~~

## Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the development server |
| `npm run build` | Create a production build |
| `npm test` | Start the React test runner |

## Project Status

This frontend demonstrates full-stack authentication, API integration, state management, and role-specific UI. The administrative screens exist, but the current frontend admin service uses `/users` while the backend exposes its administrative operations under `/api/admin/users`; that integration needs alignment. Treat the application as a portfolio project rather than a security-audited password manager.
