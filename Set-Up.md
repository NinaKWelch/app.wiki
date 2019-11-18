## Create React App

1. Create a GitHub repository

2. Create a local react app with command `npx create-react-app app`

3. Navigate to the root directory with command `cd app`

4. Run `git push origin master` (new: create react app does the initial commit automatically)

5. Open the app with VS Code

6. Change the app title in _public/index.html_

```
<title>Front-end development by Nina Welch</title>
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

## ESLint and Prettifier

Create React App already has a basic ESLint configuration, but it can be extended.

Using AirBnB's linting guidelines makes reading and maintaining code easier. Prettier will fix and beautify code automatically in line with ESLint configuration.

1. Run `npm install --save-dev eslint-config-airbnb eslint-config-prettier eslint-plugin-jsx-a11y eslint-plugin-prettier prettier`

2. Create _.eslintrc_ file in the project root folder

```
{
    "extends": [
      "react-app",
      "airbnb",
      "plugin:jsx-a11y/recommended",
      "prettier",
      "prettier/react"
    ],
    "plugins": [
      "jsx-a11y",
      "prettier"
    ],
    "rules": {
      //no semicolons at the end of every statement
      "semi": 0,
      //allow both file extensions
      "react/jsx-filename-extension": [1, { "extensions": [".js", ".jsx"] }],
      "prettier/prettier": [
        "error", {
          "semi": false
        }
      ]
    }
  }
```

3. Add lint to scripts in _package.json_

```
  "scripts": {
    ...
    "lint": "eslint ."
  },
```

4. Run `npm run lint` to lint the code

Configuring ESLint and Prettier can also be done with VSCode plugins.

You can run linting and prettify checks and fixes before every git commit by installing [Husky](https://github.com/typicode/husky) and [Lint Staged](https://github.com/okonet/lint-staged).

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

Now before every commit, **Husky** calls **Lint Staged** to run **eslint** and **prettier** command only on staged files.

### Links

- [AirBnB’s Javascript Style Guide for React](https://github.com/airbnb/javascript/tree/master/react)
- [Extend “Create React App” with AirBnB’s ESLint config, Prettier, Flow and React Testing Library](https://medium.com/@pppped/extend-create-react-app-with-airbnbs-eslint-config-prettier-flow-and-react-testing-library-96627e9a9672)
- [Setting up Your Editor](https://create-react-app.dev/docs/setting-up-your-editor/)
- [Configuring Prettier](https://prettier.io/docs/en/options.html)

## material UI for React

## Deployment 

Run `npm run build` to create minified production build

## Updates

### Create React App

Run `npm install react-scripts@latest` to update 
