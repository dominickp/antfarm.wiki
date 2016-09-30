## Receiving files from a webhook

```js
var Antfarm = require('antfarm'),
    af = new Antfarm({port:8081});

var webhook = af.createWebhookNest(["proof", "upload"], "post");
var tunnel = af.createTunnel("Proof uploading workflow");

tunnel.watch(webhook);

tunnel.run(function(webhookJob){
    console.log(
        "Received a webhook request! Found " + 
        Object.keys(webhookJob.getUrlParameters()).length + " parameters."
    );
    webhookJob.getDataAsFileJob(function(fileJob){
        fileJob.rename(webhookJob.getUrlParameter("filename"));
        fileJob.move(af.createFolderNest("/Users/dominickpeluso/Desktop/Proofs Out/"));
    });
});
```