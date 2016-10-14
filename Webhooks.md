## Overview
Webhooks allow you to trigger tunnels with an HTTP request. To make use of webhooks, you must provide Antfarm a port to start its included web server:
```js
var af = new Antfarm({port:8081});
// info    message > Server listening on: http://localhost:8081
```

## Webhook nests
Webhooks are created with the [createWebhookNest](https://dominickp.github.io/antfarm/classes/antfarm.html#createwebhooknest) method of the [Antfarm](https://dominickp.github.io/antfarm/classes/antfarm.html) object. The two parameters this method takes are the route path and the HTTP method. If you provide "all" as the HTTP method or do not provide an HTTP method, any HTTP method will trigger this webhook.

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
Jobs created from webhooks have methods to get the entire Express [request](http://expressjs.com/en/api.html#req) and [response](http://expressjs.com/en/api.html#res) objects. You can use these objects to access the headers or body of the request directly, if needed.

```js
// Log the headers received
tunnel.run(function(webhookJob){
    var req = webhookJob.getRequest();
    console.log(req.headers);
});
```

### Accessing request body
To make accessing the request body easier, some helper methods are available.

#### Receiving files
If you're using the POST method, you can send files in encoded as _multipart/form-data_. To retreive these files, you can use the [getFormDataFiles](https://dominickp.github.io/antfarm/classes/webhookjob.html#getformdatafiles) method which returns an array of [FileJobs](https://dominickp.github.io/antfarm/classes/filejob.html).

```js
// Move each file received to the desktop
webhookJob.getFormDataFiles(function(files){
    files.forEach(function(fileJob){
        fileJob.move(af.createFolderNest("/Users/dominickpeluso/Desktop/"));
    });
});
```

### Accessing query string or form data values
Query string or form data parameters can easily be accessed via the [getParameter](https://dominickp.github.io/antfarm/classes/webhookjob.html#getparameter) and [getParameters](https://dominickp.github.io/antfarm/classes/webhookjob.html#getparameter) methods.

```js
// GET: /hooks/my/hook?customer_id=MyCust
var customer_id = webhookJob.getParameter("customer_id");
// customer_id => MyCust
```

```js
// POST [form-data {customer_id: MyCust}]: /hooks/my/hook
var customer_id = webhookJob.getParameter("customer_id");
// customer_id => MyCust
```
#### Access only query string values
If you don't want the form data and query string merged, you can access query string values via the [getQueryStringValue](https://dominickp.github.io/antfarm/classes/webhookjob.html#getquerystringvalue) and [getQueryStringValues](https://dominickp.github.io/antfarm/classes/webhookjob.html#getquerystringvalue) methods.

```js
// GET: /hooks/my/hook?customer_id=MyCust&file_name=MyFile.zip
var query = webhookJob.getQueryStringValues();
// query => {customer_id: "MyCust", file_name: "MyFile.zip"}
```

#### Accessing only form data values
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
    "method": "post"
  }
]
```
## Responses
When making a request to a webhook, antfarm must send a response.
### Standard response
```json
{
  "message": "Job B1EI_RTA was created!",
  "job": {
    "id": "B1EI_RTA",
    "name": "Webhook Job"
  },
  "nest": {
    "name": "test,example"
  }
}
```
### Custom response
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

## Webhook Interfaces
See the page [Webhook Interfaces](https://github.com/dominickp/antfarm/wiki/Webhook-Interfaces).