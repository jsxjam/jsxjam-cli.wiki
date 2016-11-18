```bash
$ jxsjam input.json
```

#### Example `input.json`
```json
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

#### Using the built-in template
Found in [/templates/component.jsx](https://github.com/jsxjam/jsxjam-cli/blob/master/templates/component.jsx)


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

##### Available variables passed to the template file
```json
{
    "config": {
        "baseDir": "src/scripts",
        "output": "/www",
        "template": "/www/_repos/jsxjam/jsxjam-cli/templates/component.jsx"
    },
    "componentName": "MyComponent",
    "componentPath": "someModule/components/MyComponent",
    "children": {
        "someFolder/AnotherComponent": {
            "component": {
                "component": {
                    "displayName": "AnotherComponent",
                    "props": {
                        "children": [
                            "someFolder/YetAnotherComponent"
                        ]
                    }
                }
            },
            "importComponent": "import AnotherComponent from '../../someFolder/AnotherComponent'",
            "renderComponent": "<AnotherComponent />"
        }
    },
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
                    "children": [
                        "someFolder/AnotherComponent"
                    ]
                }
            }
        },
        "someFolder/AnotherComponent": {
            "component": {
                "displayName": "AnotherComponent",
                "props": {
                    "children": [
                        "someFolder/YetAnotherComponent"
                    ]
                }
            }
        },
        "someFolder/YetAnotherComponent": {
            "component": {
                "displayName": "YetAnotherComponent"
            }
        }
    },
    "component": {
        "displayName": "MyComponent",
        "state": {
            "test": 1
        },
        "defaultProps": {},
        "propTypes": {},
        "props": {
            "children": [
                "someFolder/AnotherComponent"
            ]
        }
    },
    "meta": {},
    "context": {}
}
```