# React Learning Roadmap (2026)

A roadmap from beginner to advanced React, with an emphasis on building enterprise applications and integrating with .NET Web APIs.

## 1. JavaScript fundamentals

Before React, make sure you understand modern JavaScript (ES6+).

- Variables: `let`, `const`, `var`
- Functions: arrow functions and callbacks
- Objects: object destructuring
- Arrays: `map`, `filter`, `reduce`, `find`
- ES6: spread and rest operators
- Modules: `import` and `export`
- Async JavaScript: promises and `async`/`await`
- Array methods: `map()`, `filter()`, `some()`, `every()`
- Advanced JavaScript: closures and the event loop

## 2. React fundamentals

- What React is and how it works
- Project setup using Vite
- JSX (JavaScript XML)
- Functional components
- Props and passing data between components
- State with `useState`
- Event handling: `onClick`, `onChange`, `onSubmit`
- Conditional rendering
- Lists and keys
- Component composition
- Parent-child communication
- Controlled and uncontrolled components

## 3. React Hooks

Hooks are among the most important React concepts.

| Hook | Purpose |
|---|---|
| `useState` | Manage component state |
| `useEffect` | Handle side effects |
| `useContext` | Share data through context |
| `useRef` | Access DOM elements and retain values |
| `useReducer` | Manage complex state |
| `useMemo` | Memoize calculated values |
| `useCallback` | Memoize functions |
| Custom Hooks | Reuse application logic |

Also learn:

- Rules of Hooks
- Dependency arrays
- Component lifecycle concepts
- Effect cleanup functions
- Avoiding unnecessary re-renders

## 4. React routing

Learn React Router and these concepts:

1. `BrowserRouter`
2. `Routes` and `Route`
3. `Link` and `NavLink`
4. `useNavigate`
5. `useParams`
6. `useLocation`
7. Nested routing
8. Protected routes
9. Authentication-based navigation
10. Lazy-loaded routes

## 5. API integration

This is particularly important when working with .NET Web APIs.

1. Fetch API
2. Axios
3. GET, POST, PUT and DELETE
4. Async/await
5. API error handling
6. Loading indicators
7. JWT authentication
8. HTTP interceptors
9. Environment variables
10. API service layer
11. Request cancellation using `AbortController`
12. React Query / TanStack Query

### Example: calling an API with Axios

```jsx
import axios from "axios";
import { useEffect, useState } from "react";

function Products() {
    const [products, setProducts] = useState([]);

    useEffect(() => {
        axios.get("https://localhost:7001/api/products")
            .then(response => {
                setProducts(response.data);
            })
            .catch(error => {
                console.error(error);
            });
    }, []);

    return (
        <ul>
            {products.map(product => (
                <li key={product.id}>
                    {product.name}
                </li>
            ))}
        </ul>
    );
}

export default Products;
```

## 6. State management

Understand when and why to use different state management solutions.

1. Local component state
2. Prop drilling
3. Context API
4. Redux Toolkit
5. Zustand
6. Server state vs. client state
7. TanStack Query
8. Global state management patterns

## 7. Forms and validation

1. Controlled forms
2. Form submission
3. Input validation
4. React Hook Form
5. Formik
6. Yup / Zod validation
7. Dynamic forms
8. Error messages
9. File uploads
10. Multi-step forms

## 8. Advanced React concepts

1. Virtual DOM and reconciliation
2. React rendering process
3. Component lifecycle
4. `React.memo`
5. Lazy loading
6. Suspense
7. Error boundaries
8. Code splitting
9. Performance optimisation
10. Concurrent rendering
11. `useTransition`
12. `useDeferredValue`
13. Server-side rendering concepts
14. React Server Components
15. Hydration

## 9. Testing

1. Jest / Vitest
2. React Testing Library
3. Component testing
4. Mocking API calls
5. Testing custom Hooks
6. Integration testing
7. End-to-end testing using Playwright

## 10. Enterprise-level React development

These topics help you build production-ready applications.

- Folder structure and architecture
- Reusable component libraries
- Material UI (MUI)
- Tailwind CSS
- Authentication and authorisation
- Role-based access control
- Security and XSS prevention
- Environment-specific configuration
- Logging and error monitoring
- Accessibility (WCAG)
- Docker deployment
- CI/CD pipelines
- React application performance

## Practical projects to build

Build these projects in sequence.

### 1. Task Management Application — Beginner

Learn components, props, state, events and CRUD operations.

### 2. Product Catalogue — Intermediate

Learn API integration, routing, filtering, search and pagination.

### 3. Appointment Booking Application — Intermediate

Learn authentication, forms, validation, protected routes and state management.

### 4. Enterprise Healthcare Portal — Advanced

Integrate React with ASP.NET Core Web APIs. Include JWT, role-based access, reusable components and testing.

## Recommended learning schedule

Assuming 1–2 hours of learning per day:

| Week | Learning focus |
|---|---|
| 1 | JavaScript ES6+ |
| 2 | React fundamentals |
| 3 | Hooks and component communication |
| 4 | Routing and API integration |
| 5 | Forms and validation |
| 6 | State management |
| 7 | Advanced React and performance |
| 8 | Testing and enterprise project |

## Recommended resources

1. React official documentation: https://react.dev/learn
2. Vite documentation: https://vite.dev/
3. React Router documentation: https://reactrouter.com/
4. TanStack Query documentation: https://tanstack.com/query/latest
5. Redux Toolkit documentation: https://redux-toolkit.js.org/

## Recommended focus

For developers with .NET, Azure, API and enterprise application experience, focus on becoming proficient in **React + TypeScript + ASP.NET Core Web API integration**.

Prioritise these five areas:

1. React Hooks and component architecture
2. TypeScript with React
3. API integration with .NET
4. Authentication using JWT and Azure AD / Microsoft Entra ID
5. State management, performance and testing

### Suggested end goal

Build a complete React frontend integrated with an ASP.NET Core backend, including login, product search, booking, CRUD operations and role-based access.
