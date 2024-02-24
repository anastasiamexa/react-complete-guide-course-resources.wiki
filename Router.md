React Router is a popular library for managing routing in React applications. It allows developers to create single-page applications with multiple views, each represented by its own URL. React Router is commonly used with React applications, and react-router-dom is a package within React Router that provides DOM bindings for React Router, enabling routing in web applications.

First, you need to install react-router-dom in your project:
```console
npm install react-router-dom
```
For complete setup and installation guide use the official [documentation](https://reactrouter.com/en/main/start/tutorial#setup).

_**1. Adding a Router:**_

First thing to do is create a [Browser Router](https://reactrouter.com/en/main/routers/create-browser-router) and configure our first route. This will enable client side routing for our web app.
```jsx
import { RouterProvider, createBrowserRouter } from "react-router-dom";
```
`createBrowserRouter` is used to create a custom router instance.
Routes are defined in an array. Each route object contains:
* **path:** the URL path for the route.
* **element:** the component to render when the path matches.
* **children:** nested routes relative to the parent route.
```jsx
const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    children: [
      { index: true, element: <HomePage /> },
      {
        path: "events",
        element: <EventsRootLayout />,
        children: [
          { index: true, element: <EventsPage /> },
          { path: ":id", element: <EventDetailPage /> },
          { path: "new", element: <NewEventPage /> },
          { path: ":id/edit", element: <EditEventPage /> },
        ],
      },
    ],
  },
]);
```

_**2. Using the Router:**_

In the `App` component that serves as the root component of the application, we add the `RouterProvider` which is provided by React Router to supply the router instance to the entire application.
```jsx
function App() {
  return <RouterProvider router={router} />;
}
```

_**3. Redirecting:**_

`Link` is a component provided by react-router-dom for declarative navigation around the application. It renders an anchor tag (`<a>`) with a specified destination to prop.
Example:
```jsx
import { Link } from 'react-router-dom';

function MyComponent() {
  return (
    <div>
      <Link to="/about">About</Link>
    </div>
  );
}
```
`NavLink` is similar to `Link`, but it adds styling attributes when its to prop matches the current URL. This is useful for styling navigation links based on whether they're currently active.
Example:
```jsx
import { NavLink } from 'react-router-dom';

function Navigation() {
  return (
    <nav>
      <NavLink to="/about" className={({ isActive }) =>isActive ? classes.active : undefined}>About</NavLink>
      <NavLink to="/contact" className={({ isActive }) =>isActive ? classes.active : undefined}>Contact</NavLink>
    </nav>
  );
}
```

_**4. Passing params:**_

`useParams` is a hook provided by react-router-dom for accessing parameters in the URL. It returns an object containing key-value pairs of the URL parameters.
Example:
```jsx
import { useParams } from 'react-router-dom';

function UserProfile() {
  const params = useParams();
  return <h1>User Profile: {params.username}</h1>;
}
```

_**5. Handling Not Found Errors:**_

Anytime your app throws an error while rendering, loading data, or performing data mutations, React Router will catch it and render an error screen. Let's make our own error page.
Example:
```jsx
import { useRouteError } from "react-router-dom";

export default function ErrorPage() {
  const error = useRouteError();
  console.error(error);

  return (
    <div id="error-page">
      <h1>Oops!</h1>
      <p>Sorry, an unexpected error has occurred.</p>
      <p>
        <i>{error.statusText || error.message}</i>
      </p>
    </div>
  );
}
```
Set the `<ErrorPage>` as the `errorElement` on the root route.
```jsx
import ErrorPage from "./error-page";

const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    errorElement: <ErrorPage />,
    children: [
      { index: true, element: <HomePage /> },
      {
        path: "events",
        element: <EventsRootLayout />,
        children: [
          { index: true, element: <EventsPage /> },
          { path: ":id", element: <EventDetailPage /> },
          { path: "new", element: <NewEventPage /> },
          { path: ":id/edit", element: <EditEventPage /> },
        ],
      },
    ],
  },
]);
```

React Router simplifies routing in React applications by providing a declarative and intuitive way to manage navigation and views. With components like `<Link>`, `<NavLink>`, and hooks like `useParams`, you can create dynamic and flexible routing systems in your applications. Additionally, features like relative paths and nested layout routes allow for better organization and scalability in larger projects.