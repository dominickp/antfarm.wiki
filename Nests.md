## Overview
A nest is a resource that holds or produces jobs. All nests have an arrive method which returns a job when one is found.

## Types
### Folder
A [FolderNest](https://dominickp.github.io/antfarm/classes/foldernest.html) is one of the simplest nests. It refers to a directory accessible by Antfarm on the local filesystem. It can be constructed via the [createFolderNest](https://dominickp.github.io/antfarm/classes/antfarm.html) method.

### Auto managed folder
Like a folder, but this root directory is automatically managed. You must use the _auto_managed_folder_directory_ option to use this feature. It can be constructed with the [createAutoFolderNest](https://dominickp.github.io/antfarm/classes/antfarm.html#createautofoldernest) method.

```js
var af = new Antfarm({            
    auto_managed_folder_directory: __dirname + "/automanaged",
});

var hotfolder = af.createAutoFolderNest(["hotfolders", "mail-send"]);
// creates ./automanaged/hotfolders/mail-send
```

### S3
With an [S3Nest](https://dominickp.github.io/antfarm/classes/s3nest.html), you can watch an S3 bucket for new objects every few minutes. It can be constructed via the [createS3Nest](https://dominickp.github.io/antfarm/classes/antfarm.html) method.

### FTP
With an [FtpNest](https://dominickp.github.io/antfarm/classes/ftpnest.html), you can watch an FTP directory for new files every few minutes. It can be constructed via the [createFtpNest](https://dominickp.github.io/antfarm/classes/antfarm.html) method.

### Webhook
A [WebhookNest](https://dominickp.github.io/antfarm/classes/webhooknest.html) allows you to listen for HTTP requests. When an HTTP request is received, a new job is triggered. This allows you to integrate external systems into your automation logic. It can be constructed via the [createWebhookNest](https://dominickp.github.io/antfarm/classes/antfarm.html) method. 

See the [Webhooks](https://github.com/dominickp/antfarm/wiki/Webhooks) wiki page for more on their usage.

## Usage
### Tunnel watching
Nests can be watched by tunnels. When new jobs arrive in the nest, the tunnel will run.
```js
let hotfolder = af.createFolderNest("/Users/dominickpeluso/Desktop/Hotfolder", true);
tunnel.watch(hotfolder);
```

### Job moving
Jobs can also be easily moved to other nests.
```js
job.move(my_ftp_nest, function(){
    // Uploaded
});
```