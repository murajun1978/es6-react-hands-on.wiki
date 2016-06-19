## Development Environment Setup
#### Completed code
```
$ git checkout development-environment-setup
```

#### Install node.js
* Download installer & install
[Node.js Downloads](https://nodejs.org/en/download/)
* npm update
```
$ npm update npm -g
```

#### Create project directory
```
$ mkdir react-counter && cd react-counter
$ npm init -y
```

#### Install packages
```
$ npm i -S react react-dom
$ npm i -D webpack webpack-dev-server babel-core babel-loader babel-preset-react babel-preset-es2015
```

#### Setting webpack
```
// webpack.config.js

module.exports = {
  entry: './src/index',
  outpur: {
    filename: 'bundle.js',
    publicPath: '/static/'
  },
  module: {
    loaders: [{
      test: /\.js$/,
      exclude: /node_modules/
      loader: 'babel'
    }]
  },
  devServer: {
    inline: true,
    port: 5000
  }
}
```

#### Setting babel presets
```
// .babelrc
{
  "presets": ["es2015", "react"]
}
```

#### Add npm scripts
* add `start` to `scripts`

```diff
// package.json

{
  ...,
  "scripts": {
+   "start": "webpack-dev-server",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  ...
}
```
