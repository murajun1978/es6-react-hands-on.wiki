### Hello World
#### Completed code
```
$ git checkout hello-world
```

#### Add index.html
```
<!-- index.html -->

<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>React Counter</title>
  </head>
  <body>
    <div id="app"></div>
    <script src="/static/bundle.js"></script>
  </body>
</html>
```

#### Add Component
* using [Arrow function](http://babeljs.io/docs/plugins/transform-es2015-arrow-functions/)

```
// src/components/App.js

import React from 'react'

const App =  () => (
  <div>
    <h1>Hello World.</h1>
  </div>
)

export default App
```

#### Add EntryPoint
```
// src/index.js

import React from 'react'
import ReactDOM from 'react-dom'
import App from './components/App'

ReactDOM.render(
  <App />,
  document.querySelector('#app')
)
```

#### Run dev server
```
$ npm start
```

#### Open Browser
```
$ open http://localhost:5000
```

![Hello World](images/hello-world.png "Hello World")

Congratulations 🎉

#### Change message
```diff
// src/components/App.js

import React from 'react'

const App =  () => (
  <div>
-    <h1>Hello World.</h1>
+    <h1>Hello React.</h1>
  </div>
)

export default App
```

![Hello React](images/hello-react.png "Hello React")

but browsers have been reloaded automatically 😣

### React Hot Loader
[React Hot Loader](https://gaearon.github.io/react-hot-loader/)

#### Add package
```
$ npm i -D react-hot-loader
```

#### Add plugin
```diff
// webpack.config.js

+ var webpack = require('webpack');

module.exports = {
  entry: './src/index',
  output: {
    filename: 'bundle.js',
    publicPath: '/static/'
  },
+ plugins: [
+   new webpack.HotModuleReplacementPlugin()
+ ],
  module: {
    loaders: [{
      test: /\.js$/,
      exclude: /node_modules/
-     loader: 'babel'
+     loaders: ['react-hot', 'babel']
    }]
  },
  devServer: {
    inline: true,
-   port: 5000
+   port: 5000,
+   hot: true,
+   historyApiFallback: true
  }
}
```

#### Change Component
```diff
// src/components/App.js

import React from 'react'

-const App =  () => (
-  <div>
-    <h1>Hello World.</h1>
-  </div>
-)
+class App extends React.Component {
+  render() {
+    return (
+      <div>
+        <h1>Hello World.</h1>
+      </div>
+    )
+  }
+}

export default App
```

#### Open Browser
```
$ open http://localhost:5000
```

#### Change message
```diff
import React from 'react'

class App extends React.Component {
  render() {
    return (
      <div>
-       <h1>Hello World.</h1>
+       <h1>Hello ReactHotLoader.</h1>
      </div>
    )
  }
}

export default App
```

Cool ✨
