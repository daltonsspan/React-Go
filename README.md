## Project Structure

The project is organized into the following directories and files:

```
go-react-ssr/
├── frontend
│   ├── app
│   │   ├── About.jsx
│   │   └── Home.jsx
│   ├── app.js
│   ├── components
│   │   ├── About.jsx
│   │   └── Home.jsx
│   ├── css
│   │   └── app.css
│   ├── img
│   └── server
│       ├── About.jsx
│       ├── Home.jsx
│       └── polyfill.js
├── go.mod
├── go.sum
├── main.go
├── modules
│   ├── app
│   │   └── app.go
│   ├── lib
│   │   └── env
│   │       └── env.go
│   └── server
│       ├── server.go
│       └── template.go
├── package.json
├── package-lock.json
├── README.md
└── templates
    ├── about.html
    ├── index.html
    └── layout
        ├── base.html
        ├── footer.html
        └── header.html
```

## Key Components

### Frontend

- **React Components:**
  - `frontend/components/About.jsx`: Defines the `About` component.
  - `frontend/components/Home.jsx`: Defines the `Home` component.

- **Entry Points:**
  - `frontend/app/About.jsx`: Entry point for the `About` page.
  - `frontend/app/Home.jsx`: Entry point for the `Home` page.

- **CSS:**
  - `frontend/css/app.css`: Contains the global styles for the application.

### Backend

- **Go Server:**
  - `modules/app/app.go`: Defines the routes and handlers for the Go server.
  - `modules/server/server.go`: Configures and starts the Echo server.
  - `modules/server/template.go`: Handles the rendering of templates and React components using v8go to run the JavaScript.

- **Environment Configuration:**
  - `modules/lib/env/env.go`: Provides utility functions for environment variables.

### Build Tools

- **esbuild:**
  - The project uses esbuild to bundle the JavaScript files. esbuild is a fast JavaScript bundler and minifier that compiles the React components and other JavaScript code into a single bundle that can be served by the Go server. This ensures that the JavaScript code is optimized and ready for production use.

- **v8go:**
  - v8go is used to run the JavaScript on the server. It is a Go library that embeds the V8 JavaScript engine, allowing the Go server to execute JavaScript code. This is particularly useful for server-side rendering (SSR) of React components, as it enables the server to render the initial HTML content before sending it to the client, improving performance and SEO.

### Templates

- **HTML Templates:**
  - `templates/about.html`: Template for the About page.
  - `templates/index.html`: Template for the Home page.
  - `templates/layout/base.html`: Base layout template.
  - `templates/layout/footer.html`: Footer template.
  - `templates/layout/header.html`: Header template.
