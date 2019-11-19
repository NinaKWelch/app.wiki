# Create React App

## New Create React App project with Git

1. Create a GitHub repository

2. Create a local react app with command `npx create-react-app app-name`

3. Navigate to the root directory with command `cd app-name`

4. Run `git push origin master` (new: create react app does the initial commit automatically)

5. Open the app with VS Code

6. Change the app title in _public/index.html_

```
<title>App Title</title>
```

7. Remove _logo.svg_, _App.css_ and _index.css_ files form _src_ folder

8. Remove _index.css_ import form _index.js_

9. Update _App.js_

```
import React from 'react'

const App = () => {
  return (
    <div>
       App
    </div>
  )
}

export default App
```

10. Run `npm start`

### Links

- [Create React App](https://create-react-app.dev/)
- [Create React App at Github](https://github.com/facebook/create-react-app)

## ESLint and Prettier

Create React App already has a basic ESLint configuration, but it can be extended.

Applying AirBnB's linting guidelines makes reading and maintaining code easier. Prettier will fix and beautify code automatically in line with ESLint configuration.

1. Run `npm install --save-dev eslint-config-airbnb eslint-config-prettier eslint-plugin-jsx-a11y eslint-plugin-prettier prettier`

2. Create _.eslintrc_ file in the project root folder

```
{
    "extends": [
      "react-app",
      "airbnb",
      "prettier",
      "prettier/react"
    ],
    "plugins": [
      "prettier"
    ],
    "rules": {
      //no semicolons at the end of every statement
      "semi": 0,
      //allow both file extensions
      "react/jsx-filename-extension": [1, { "extensions": [".js", ".jsx"] }],
      "prettier/prettier": [
        "error", {
          "semi": false,
          "singleQuote": true
        }
      ]
    }
  }
```

3. Add `lint` to scripts in _package.json_

```
  "scripts": {
    ...
    "lint": "eslint ."
  },
```

4. Run `npm run lint` to lint the code and fix errors

You can check and fix linting on all staged files before every git commit by installing [Husky](https://github.com/typicode/husky) and [Lint Staged](https://github.com/okonet/lint-staged).

5. Run `npm install --save-dev husky lint-staged`

6. Create _.huskyrc.json_ file in the project root folder

```
{
  "hooks": {
    "pre-commit": "lint-staged"
  }
}
```

7. Create _.lintstagedrc.json_ file in the project root folder

```
{
  "*.+(js|jsx)": ["eslint --fix", "git add"],
  "*.+(json|css|md)": ["prettier --write", "git add"]
}
```

***
NOTE: Set up ESLint and Prettier plugins in VSCode as well.
***

### Links

- [AirBnB’s Javascript Style Guide for React](https://github.com/airbnb/javascript/tree/master/react)
- [Extend “Create React App” with AirBnB’s ESLint config, Prettier, Flow and React Testing Library](https://medium.com/@pppped/extend-create-react-app-with-airbnbs-eslint-config-prettier-flow-and-react-testing-library-96627e9a9672)
- [Setting up Your Editor](https://create-react-app.dev/docs/setting-up-your-editor/)
- [Configuring Prettier](https://prettier.io/docs/en/options.html)

## Type checking with Flow

1. Run `npm install --save-dev flow-bin flow-typed`

2. Create _.flowconfig_ file in the project root folder

```
[ignore]
<PROJECT_ROOT>/node_modules/.*
[include]
[libs]
[lints]
[options]
[strict]
```

3. Include Flow in _package.json_

```
"scripts": {
  ...
  "lint": "eslint . && flow"
}

or 

"scripts": {
  ...
  "flow": "flow"
}
```

4. Add `// @flow` on top of any files you want to type check and [start using Flow](https://flow.org/en/docs/usage/)

5. Run `npm run lint` (first option) or `npm run flow` to check for errors

***
NOTE: Set up Flow Language Support plugin in VSCode as well.
***

### Links

- [Adding Flow to Create React App](https://create-react-app.dev/docs/adding-flow/)
- [Why use static types in JavaScript?](https://medium.com/free-code-camp/why-use-static-types-in-javascript-part-1-8382da1e0adb)
- [Flow-typed at Github](https://github.com/flow-typed/flow-typed)
- [Flow for VSCode](https://github.com/flowtype/flow-for-vscode)

## React Testing Library

1. Run `npm install --save @testing-library/jest-dom @testing-library/react`

2. Create _src/setupTests.js_ file 

```
// add custom jest matchers from jest-dom
import '@testing-library/jest-dom/extend-expect'
```

3. Update _src/App.test.js_ file

```
import React from 'react'
import { render } from '@testing-library/react'
import App from './App'

it('renders without crashing', () => {
  const { getByText } = render(<App />)
  expect(getByText('App')).toBeInTheDocument()
})
```

4. Run `npm test`

### Links

- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)
- [React Testing Library Examples](https://codesandbox.io/s/github/kentcdodds/react-testing-library-examples)
- [React Testing Library for Create React App](https://create-react-app.dev/docs/running-tests/#option-2-react-testing-library)
- [jest-dom](https://github.com/testing-library/jest-dom#custom-matchers)

## Basic Components

1. Create _src/components_ folder

2. Create _src/components/Portfolio.js_, _src/components/About.js_, _src/components/Contact.js_ and _src/components/Footer.js_ files

3. To create react arrow function component fast, type `rafce` on each

4. Create Create _src/components/Home.js_ file 

```
import React from 'react'
import Portfolio from './Portfolio'
import About from './About'
import Contact from './Contact'
import Footer from './Footer'

const Home = () => {
  return (
    <div>
      <Portfolio />
      <About />
      <Contact />
      <Footer />
    </div>
  )
}

export default Home
```

## React Router

1. Run `npm install --save react-router-dom`

2. Create _src/components/Header.js_ file 

```
import React from 'react'
import { Link } from 'react-router-dom'

const Header = () => {
  return (
    <>
      <header>
        <Link to="/">
          <h1>Nina Welch</h1>
        </Link>
        <ul>
          <li>
            <Link to="/">Home</Link>
          </li>
          <li>
            <a href="/#portfolio">Portfolio</a>
          </li>
          <li>
            <a href="/#about">About</a>
          </li>
          <li>
            <a href="/#contact">Contact</a>
          </li>
        </ul>
      </header>
    </>
  )
}

export default Header
```

3. Add basic routing for _App.js_

```
...
import {
  BrowserRouter as Router,
  Switch,
  Route,
  Redirect
} from 'react-router-dom'
import Header from './components/Header'
import Home from './components/Home'

const App = () => {
  return (
    <Router>
      <div>
        <Header />
        <Switch>
          <Route exact path="/">
            <Home />
          </Route>
          <Redirect from="*" to="/" />
        </Switch>
      </div>
    </Router>
  )
}
```

***
NOTE: Remember to [configure production server](https://create-react-app.dev/docs/deployment#serving-apps-with-client-side-routing) to support client-side routing if needed.
***

### Links

- [React Router](https://reacttraining.com/react-router/)
- [Adding React Router to Create React App](https://create-react-app.dev/docs/adding-a-router)

## material UI for React

1. Run `npm install @material-ui/core`

2. Run `npm install @material-ui/icons`

3. Add content to meta viewport in _public/index.html_ 

```
<head>
  ...
  <meta name="viewport" content="minimum-scale=1, initial-scale=1, width=device-width, shrink-to-fit=no" />
  ...
</head>
```

4. Add Roboto font to the head of _public/index.html_ 

```
<head>
  ...
  <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap" />
</head>
```

5. Create _src/theme.js_ file (default theme styles)

```
import { createMuiTheme, responsiveFontSizes } from '@material-ui/core/styles';

const theme = createMuiTheme({
  palette: {
    // add palette
  },
  overrides: {
    // add overrides
  }
})

export default responsiveFontSizes(theme)
```

6. Import theme styles to _index.js_

```
...
import CssBaseline from '@material-ui/core/CssBaseline'
import { ThemeProvider } from '@material-ui/core/styles'
import theme from './theme'

ReactDOM.render(
  <ThemeProvider theme={theme}>
    <CssBaseline />
    <App />
  </ThemeProvider>,
  document.getElementById('root')
)
```

7. Start using [material UI styles](https://material-ui.com/getting-started/usage/)

### Links

- [Material UI](https://material-ui.com/)

## Accessibility

Have a look at [React Axe](https://github.com/dequelabs/react-axe)

## Deployment 

Run `npm run build` to create minified production build

## Updates

Run `npm install react-scripts@latest` to update

## TODO

