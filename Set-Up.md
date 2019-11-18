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