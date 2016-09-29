# Nests
A nest is a resource that holds or produces jobs. All nests have an arrive method which returns a job when one is found.

## Folder
A [FolderNest](https://dominickp.github.io/antfarm/classes/foldernest.html) is one of the simplest nests. It refers to a directory accessible by Antfarm on the local filesystem. It can be constructed via the [createFolderNest](https://dominickp.github.io/antfarm/classes/antfarm.html) method.

## FTP
With an [FtpNest](https://dominickp.github.io/antfarm/classes/ftpnest.html), you can watch an FTP directory for new files every few minutes. It can be constructed via the [createFtpNest](https://dominickp.github.io/antfarm/classes/antfarm.html) method.

## Webhook
A [WebhookNest](https://dominickp.github.io/antfarm/classes/webhooknest.html) allows you to listen for HTTP requests. When an HTTP request is received, a new job is triggered. This allows you to integrate external systems into your automation logic. It can be constructed via the [createWebhookNest](https://dominickp.github.io/antfarm/classes/antfarm.html) method.