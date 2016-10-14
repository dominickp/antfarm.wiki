## Overview



## Interfaces
You can provide optional additional meta information for your webhook which can be used to render a user interface. This is done with the [InterfaceManager](https://dominickp.github.io/antfarm/classes/interfacemanager.html) which is created via the [getInterfaceManager](https://dominickp.github.io/antfarm/classes/webhooknest.html#getinterfacemanager) method. When constructed, a new route will become available which will describe the acceptable fields and the types of data the webhook expects.
```js
var im = webhook.getInterfaceManager();
// => GET /hooks-ui/proof/create
```

The global /hooks route will now display an additional parameter _interface_path_ for webhooks with a registered interface.

_GET http://localhost:8081/hooks_
```json
[
  {
    "id": "HkOmpOgC",
    "path": "/hooks/proof/create",
    "nest": "proof,create",
    "tunnel": "Webhook tunnel test",
    "methods": {
      "get": true
    },
    "interface_path": "/hooks-ui/proof/create"
  }
]
``` 

### Fields
Fields are constructed with the [addField](https://dominickp.github.io/antfarm/classes/webhookinterface.html#addfield) method and take a [FieldOptions](https://dominickp.github.io/antfarm/interfaces/fieldoptions.html) object in its constructor. 

```js
im.addField({
    id: "job_number",
    name: "Job Number",
    type: "text"
});
im.addField({
    id: "action",
    type: "select",
    name: "Action",
    acceptableValues: ["Append proof", "Submit new proof"],
    required: true
});
im.addField({
    id: "csr_email",
    placeholder: "john.smith@shawmutdelivers.com",
    name: "CSR Email",
    type: "text"
});
```

Visiting the interface route for this webhook (via GET) displays all of the field information.

_GET http://localhost:8081/hooks-ui/proof/create_
```json
{
  "fields": [
    {
      "id": "job_number",
      "name": "Job Number",
      "type": "text"
    },
    {
      "id": "action",
      "type": "select",
      "name": "Action",
      "acceptableValues": [
        "Append proof",
        "Submit new proof"
      ],
      "required": true
    },
    {
      "id": "csr_email",
      "placeholder": "john.smith@shawmutdelivers.com",
      "name": "CSR Email"
    }
  ]
}
```

Here is an example of how [antfarm-ui](https://github.com/dominickp/antfarm-ui) displays this information:
<img src="https://i.imgur.com/dNTt822.png" width="600">

### Checkpoints
Webhook interfaces can also be tied to nests via the _checkNest_ method. This allows the interface to see pending jobs within a nest, allowing users to make decisions about how they should be processed.

```js
var pending = af.createAutoFolderNest("outfolder");
ui.checkNest(pending);
```

The interface will now have a array of pending jobs that are waiting in the nest.
_GET http://localhost:8081/hooks-ui/proof/create_ (excerpt)
```json
"jobs": [
    {
      "id": "rkUmCYeC",
      "name": "hello copy 5art.pdf",
      "path": "./example/automanaged/outfolder/hello copy 5art.pdf"
    },
    {
      "id": "B1xU7RFxA",
      "name": "hello copyart.pdf",
      "path": "./example/automanaged/outfolder/hello copyart.pdf"
    }
]
```

