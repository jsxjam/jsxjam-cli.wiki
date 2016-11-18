```
$ jxsjam input.json
```

#### Example `input.json`
```
{
    "components": {
        "someModule/components/MyComponent": {
            "component": {
                "displayName": "MyComponent",
                "state": {
                    "test": 1
                },
                "defaultProps": {},
                "propTypes": {},
                "props": {
                    "children": ["someFolder/AnotherComponent"]
                }
            }
        },
        "someFolder/AnotherComponent": {
            "component": {
                "displayName": "AnotherComponent",
                "props": {
                    "children": ["someFolder/YetAnotherComponent"]
                }
            }
        },
        "someFolder/YetAnotherComponent": {
            "component": {
                "displayName": "YetAnotherComponent"
            }
        }
    },
    "config": {
        "baseDir": "src/scripts"
    }
}
```

#### The built-in template
```
import React from 'react'<% if (!!locals.children) { Object.keys(children).forEach(function(childComponent) { %>
<%- children[childComponent].importComponent %><% }) } %>

class <%= componentName %> extends React.Component {
    constructor(props) {
        super(props);
        this.displayName = <%= component.displayName %>
        this.state = <%- JSON.stringify(component.state) %>
    }

    render() {
        return (
            <div className="<%= componentName %>">
                <%= componentName %><% if (!!locals.children) { Object.keys(children).forEach(function(childComponent) { %>
                <%- children[childComponent].renderComponent %><% }) } %>
            </div>
        )
    }
}

<%= componentName %>.propTypes = <%- JSON.stringify(component.propTypes) %>
<%= componentName %>.defaultProps = <%- JSON.stringify(component.defaultProps) %>

export default <%= componentName %>
```

#### Output
```
src/
└── scripts
    ├── someFolder
    │   ├── AnotherComponent.jsx
    │   └── YetAnotherComponent.jsx
    └── someModule
        └── components
            └── MyComponent.jsx
```

**AnotherComponent.jsx**
```
import React from 'react'
import YetAnotherComponent from '../someFolder/YetAnotherComponent'

class AnotherComponent extends React.Component {
    constructor(props) {
        super(props);
        this.displayName = AnotherComponent
        this.state = {}
    }

    render() {
        return (
            <div className="AnotherComponent">
                AnotherComponent
                <YetAnotherComponent />
            </div>
        )
    }
}

AnotherComponent.propTypes = {}
AnotherComponent.defaultProps = {}

export default AnotherComponent
```

**YetAnotherComponent**
```
import React from 'react'

class YetAnotherComponent extends React.Component {
    constructor(props) {
        super(props);
        this.displayName = YetAnotherComponent
        this.state = {}
    }

    render() {
        return (
            <div className="YetAnotherComponent">
                YetAnotherComponent
            </div>
        )
    }
}

YetAnotherComponent.propTypes = {}
YetAnotherComponent.defaultProps = {}

export default YetAnotherComponent
```

**MyComponent**
```
import React from 'react'
import AnotherComponent from '../../someFolder/AnotherComponent'

class MyComponent extends React.Component {
    constructor(props) {
        super(props);
        this.displayName = MyComponent
        this.state = {"test":1}
    }

    render() {
        return (
            <div className="MyComponent">
                MyComponent
                <AnotherComponent />
            </div>
        )
    }
}

MyComponent.propTypes = {}
MyComponent.defaultProps = {}

export default MyComponent
```