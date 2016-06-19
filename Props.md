### Hello World
#### Completed code
```
$ git checkout react-props
```

#### Add Property
```diff
// src/index.js

import React from 'react'
import ReactDOM from 'react-dom'
import App from './components/App'

ReactDOM.render(
-  <App />,
+  <App name="ReactCounter" />,
  document.querySelector('#app')
)
```

#### Access to Props
```diff
// src/components/App.js

import React from 'react'

class App extends React.Component {
  render() {
    return (
      <div>
-       <h1>Hello ReactHotLoader.</h1>
+       <h1>Hello {this.props.name}.</h1>
      </div>
    )
  }
}

export default App
```

#### Open browser
```
$ open http://localhost:5000
```

message was changed.

### Validation
* type number

```diff
// src/components/App.js

import React from 'react'

class App extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello {this.props.name}.</h1>
      </div>
    )
  }
}

+App.propTypes = {
+  name: React.PropTypes.number
+}

export default App
```

Refresh browser.

show type error message in console ⚠️

![Type Error](images/type-error.png "Type Error")

#### Fix type
```diff
// src/components/App.js

...

App.propTypes = {
-  name: React.PropTypes.number
+  name: React.PropTypes.string
}

export default App
```

Refresh browser.

type message error is gone ✨

### Default Value
* Setting default value

```diff
// src/components/App.js

...

App.propTypes = {
  name: React.PropTypes.string
}

+App.defaultProps = {
+  name: 'ReactCounter'
+}

export default App
```

* Remove property

```diff
// src/App.js

import React from 'react'
import ReactDOM from 'react-dom'
import App from './components/App'

ReactDOM.render(
-  <App name="ReactCounter" />,
+  <App />,
  document.querySelector('#app')
)
```

Default value is displayed 📺

### Children props
```
e.g.

<Component>Hoge</Component>
this.props.children => Hoge

<Component1>
  <Component2 />
</Component1>
this.props.children => Component2 object
```

```diff
// src/App.js

import React from 'react'

class App extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello {this.props.name}.</h1>
+       <h3>{this.props.children}</h3>
      </div>
    )
  }
}
```

```diff
// src/index.js

import React from 'react'
import ReactDOM from 'react-dom'
import App from './components/App'

ReactDOM.render(
-  <App />,
+  <App>
+    React with ES6 Hands on
+  </App>,
  document.querySelector('#app')
)
```

![Children Props](images/children-props.png "Children Props")

Congratulations 🎉
