## Overview
The Antfarm object is the factory that creates all of the basic components.
```js
var Antfarm = require('antfarm');
var af = new Antfarm();
var folder = af.createFolderNest("/var/my/folder");
var tunnel = af.createTunnel("My workflow");
```

## Options
When instantiating Antfarm, you may pass it an [antfarm options](https://dominickp.github.io/antfarm/interfaces/antfarmoptions.html) object.

```js
var Antfarm = require('antfarm'),
    af = new Antfarm({
        log_out_level: "warning"
    });
```

###Example

Configuring your email credentials

```js
var Antfarm = require('antfarm'),
    af = new Antfarm({
        log_out_level: "warning"
        email_credentials: {
            host: "smtp.gmail.com",
            port: 465,
            secure: true,
            auth: {
                user: "noreply@gmail.com",
                pass: "emailpassword123",
            }
        }
    });
```

## Loading workflow modules
You can put your workflows in separate node modules in another directory and have Antfarm load them all.
```js
// Import Antfarm
var Antfarm = require('antfarm'),
    af = new Antfarm({});

// Load your workflow directory
af.loadDir("./workflows");
```
Your workflow files should export a function that takes an Antfarm object in its constructor, like so:
```js
// ./workflows/workflow_a.js
var WorkflowA = function(antfarm){
    var wf = this;
    wf.af = antfarm;
    wf.tunnel = wf.af.createTunnel("Workflow A");
    // etc...
};
module.exports = WorkflowA;
```

