### State
#### Completed code
```
$ git checkout react-state
```

#### Default State
* `constructor` is ES6 syntax
* called when the class is initialized 💩
* access to state `this.state.counter`

```diff
// src/components/App.js

import React from 'react'

class App extends React.Component {
+ constructor(){
+   super()
+   this.state = {
+     counter: 0
+   }
+ }
  render() {
    return (
      <div>
        <h1>Hello {this.props.name}.</h1>
        <h3>{this.props.children}</h3>
+       <h1>{this.state.counter}</h1>
      </div>
    )
  }
}

...
```

#### Event System
* [Supported Events](https://facebook.github.io/react/docs/events.html#supported-events)
* Event object property
```
boolean bubbles
boolean cancelable
DOMEventTarget currentTarget
boolean defaultPrevented
number eventPhase
boolean isTrusted
DOMEvent nativeEvent
void preventDefault()
boolean isDefaultPrevented()
void stopPropagation()
boolean isPropagationStopped()
DOMEventTarget target
number timeStamp
string type
```

```
e.g.

update(e){
  console.log(e.target.value)
}
...

`<input type="text" onChange={this.update.bind(this)}>`
```

### Add buttons & event function
```diff
// src/components/App.js

import React from 'react'

class App extends React.Component {
  constructor(){
    super()
    this.state = {
      counter: 0
    }
  }
+ countUp(e){
+   this.setState({
+     counter: this.state.counter + 1
+   })
+ }
+ countDown(e){
+   this.setState({
+     counter: this.state.counter - 1
+   })
+ }
  render() {
    return (
      <div>
        <h1>Hello {this.props.name}.</h1>
        <h3>{this.props.children}</h3>
        <h1>{this.state.counter}</h1>
+       <button onClick={this.countUp.bind(this)}>+</button>
+       <button onClick={this.countDown.bind(this)}>+</button>
      </div>
    )
  }
}
```

Click on ➕ and ➖ button

### Different between props and state
#### Change countDown function
```diff
// src/components/App.js

countDown(e){
- this.setState({
-   counter: this.state.counter - 1
- })
+ this.props = {
+   name: "hoge"
+ }
}
```

Click ➖ button

Message have not been changed 😰

Redraw DOM when the state is changed ♻️

#### Restore to original code
```diff
// src/components/App.js

countDown(e){
+ this.setState({
+   counter: this.state.counter - 1
+ })
- this.props = {
-   name: "hoge"
- }
}
```
