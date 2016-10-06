## Overview
Webhooks allow you to trigger tunnels with an HTTP request. To make use of webhooks, you must provide Antfarm a port to start its included web server:
```js
var af = new Antfarm({port:8081});
// info    message > Server listening on: http://localhost:8081
```

## Webhook nests
Webhooks are created with the _createWebhookNest_ method of the [Antfarm](https://dominickp.github.io/antfarm/classes/antfarm.html) object. The two parameters this method takes are the route path and the HTTP method. If you provide "all" as the HTTP method or do not provide an HTTP method, any HTTP method will trigger this webhook.

```js
var get_webhook = af.createWebhookNest("my_get_web_hook", "get");
var any_webhook = af.createWebhookNest("my_any_web_hook");
// info    message > Watching webhook GET /hooks/my_get_web_hook
// info    message > Watching webhook ANY /hooks/my_any_web_hook
```
You can also pass an array of strings as the route path, which will generate a directory separated path:
```js
var webhook = af.createWebhookNest(["proof", "create"], "post");
// info    message > Watching webhook POST /hooks/proof/create actor > Environment
```

Just like any other nest, they are assigned to tunnels via the _watch_ method:

```js
tunnel.watch(get_webhook);
```

## Webhook jobs
Jobs created from webhooks have methods to get the entire Node [http](https://nodejs.org/api/http.html) ServerRequest and ServerResponse objects. You can use these objects to access the headers or body of the request.

```js
tunnel.run(function(webhookJob){
    var req = webhookJob.getRequest();
    console.log(req.headers);
});
```

### Accessing request body
To make accessing the request body easier, some helper methods are available.

#### Receiving files
If you're using the POST method, you can send files in encoded as _multipart/form-data_. To retreive these files, you can use the [getFormDataFiles](https://dominickp.github.io/antfarm/classes/webhookjob.html#getformdatafiles) method which returns an array of [FileJobs](https://dominickp.github.io/antfarm/classes/filejob.html).

If you're sending binary data, like files, to your webhook, you can use the following:
```js
webhookJob.getFormDataFiles(function(files){
    files.forEach(function(fileJob){
        fileJob.rename("myFile.zip");
        fileJob.move(af.createFolderNest("/Users/dominickpeluso/Desktop/"));
    });
});
```

### Accessing query string values
Query string parameters can easily be accessed by the following method:
```js
// Webhook URL: /hooks/my/hook?customer_id=MyCust
var customer_id = webhookJob.getQueryStringValue("customer_id");
// customer_id => MyCust
```
You can also access all of them in an object:
```js
// Webhook URL: /hooks/my/hook?customer_id=MyCust&file_name=MyFile.zip
var query = webhookJob.getQueryStringValues();
// query => {customer_id: "MyCust", file_name: "MyFile.zip"}
```

### Accessing form data values
Similarly, the [getFormDataValue](https://dominickp.github.io/antfarm/classes/webhookjob.html#getformdatavalue) and [getFormDataValues](https://dominickp.github.io/antfarm/classes/webhookjob.html#getformdatavalue) methods return field values from form data.

## Available hooks
When using webhooks, you can send a GET request to /hooks which will return a JSON array of available webhooks.

_GET http://localhost:8081/hooks_
```json[
  {
    "id": "HkOmpOgC",
    "path": "/hooks/proof/create",
    "nest": "proof,create",
    "tunnel": "Webhook tunnel test",
    "methods": {
      "post": true
    }
  }
]
```

## Custom response
If you'd like to return a custom HTTP response, you can do so by using the optional _handleRequest_ callback parameter when constructing the webhook. This callback is provided the [request](http://expressjs.com/en/api.html#req), [response](http://expressjs.com/en/api.html#res), [job](https://dominickp.github.io/antfarm/classes/webhookjob.html), and [nest](https://dominickp.github.io/antfarm/classes/webhooknest.html). It is up to you to complete the response.

```js
var webhook = af.createWebhookNest(["proof", "create"], "post", function(req, res, job, nest){
    res.setHeader("Content-Type", "application/json; charset=utf-8");
    res.json({
        job_name: job.getName(),
        job_id: job.getId(),
        message: "Proof created!"
    });
});
```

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

