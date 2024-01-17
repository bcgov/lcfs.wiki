# Code Guidelines and Conventions

## General

## Frontend

### Directory structure
Generally all working files are in the `./frontend/src` directory. e2e tests and config files are in the `./frontend` directory.
The `src` directory is separated into categories and should be adhered to to provide easy access to the necessary files.
```bash
.
├── backend
└── frontend
    ├── .husky #...git hooks
    ├── .storybook #...storybook settings
    ├── cypress #...cypress e2e test files
    ├── public #...static assets (assets here are copied to the root of dist 'as is' durnig build)
    ├── src
    │   ├── assets
    │   │   ├── fonts
    │   │   ├── icons
    │   │   └── images
    │   ├── components #...ui components that are reused in more than one file
    │   ├── constants #...variables that do not typically change
    │   ├── hooks #...custom react hooks
    │   ├── layouts #...wrappers with common ui elements for page layouts
    │   ├── services #...for interacting with external services ( apis etc )
    │   ├── stores #...zustand stores
    │   ├── themes #...theme files ( mui etc )
    │   ├── utils #...utility functions
    │   ├── pages/views #...ui page components
    │   ├── global.scss
    │   ├── App.jsx
    │   └── main.jsx
    ├── .eslnit.cjs #...linting configurations
    ├── .gitignore
    ├── .prettierignore
    ├── .prettierrc #...code format configurations
    ├── cypress.config.js #...cypress configuration
    ├── cypress.env.json #...cypress environment varianbles
    ├── Dockerfile.dev
    ├── index.html
    ├── jsconfig.json
    ├── package-lock.json
    ├── package.json
    ├── README.md
    ├── vite.config.js #...vite configurations
    └── vitestSetup.js #...vitest setup file
```

Files that do not have dependency files can live in its respective directory as is.
```bash
.
└── frontend/
    └── src/
        ├── components/
        │   └── exampleComponent.jsx
        ├── views/
        │   └── examplePage.jsx
```
If a dependancy file is exclusive to its consumer those files should be within its own directory.
```bash
.
└── frontend/
    └── src/
        ├── components/
        │   └── exampleComponent/
        │       ├── ExampleComponent.jsx #...houses main component
        │       ├── ExampleComponent.test.jsx #...houses main component unit tests
        │       ├── ExampleComponent.stories.jsx #...storybook component
        │       ├── index.js #...redirects to main component
        │       ├── styles.scss #...shouldnt need to extract styles often but if you do it would go in here. most of the time it is taken care of with mui components
        │       └── ComponentSpecificComponent.jsx #...is not reused elsewhere so stays in this folder
        └── pages/views/
            └── examplePage/
                ├── ExamplePage.jsx #...houses main component
                ├── ExamplePage.test.jsx #...houses main component unit tests
                ├── ExampleComponent.stories.jsx #...storybook component
                ├── index.js #...redirects to main component
                ├── styles.scss #...shouldnt need to extract styles often but if you do it would go in here. most of the time it is taken care of with mui components
                └── PageSpecificComponent.jsx #...is not reused elsewhere so stays in this folder
```

note that `index.js` is used as an entry point. This avoids writing imports like so: `@/components/exampleComponent/exampleComponent` and can be shortened to `@/components/exampleComponent`.
```js
// index.js
export {ExampleComponent} from './exampleComponent`
```

### Libraries and their docs
* [Zustand](https://docs.pmnd.rs/zustand/getting-started/introduction) - Application state management
* [React Query](https://tanstack.com/query/v5/docs/react/overview) - Data fetching/syncing
* [React Hook Form](https://react-hook-form.com/docs) - Forms
* [AG Grid](https://www.ag-grid.com/react-data-grid/getting-started/) - React grids & tables
* [Material UI](https://mui.com/material-ui/getting-started/) - React theming & component library


## Backend