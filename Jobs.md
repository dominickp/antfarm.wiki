## Overview
Jobs are objects which are produced from a given nest which trigger behavior. In most cases, a job is a file -- but that is not always the case.

## Usage
Within a [tunnel](https://github.com/dominickp/antfarm/wiki/Tunnels) runner, job objects are provided.
```js
tunnel.run(function(job, nest, done){
    console.log(job.getName());
});
```

### Basic methods
Depending on what nest your job came from, you may get a different type of job. Each type of job has a different set of methods, although many are common.
```js
if(job.getExtension() == "pdf"){
    // Do stuff to PDFs
} else {
    // Do stuff to all others
}
```

These are the current types:
* [FileJob](https://dominickp.github.io/antfarm/classes/filejob.html)
* [FolderJob](https://dominickp.github.io/antfarm/classes/folderjob.html)
* [FtpFileJob](https://dominickp.github.io/antfarm/classes/ftpfilejob.html)
* [WebHookJob](https://dominickp.github.io/antfarm/classes/webhookjob.html)

### Transferring to other tunnels
Jobs can be easily transferred to other [tunnels](https://github.com/dominickp/antfarm/wiki/Tunnels) with the transfer method.

```js
tunnel1.run(function(job, nest){
    job.transfer(tunnel2);
});
tunnel2.run(function(job){
    console.log("Got " + job.getName() + " in tunnel " + tunnel2.getName());
});
```

### Moving to other nests
You can easily move jobs from one nest to another without having to worry about its type.

```js
tunnel.watch(desktop_nest);

tunnel.run(function(job, nest){
    // Uploads files from desktop to the FTP
    job.move(ftp_nest, function(){
        // Moved
    });
});
```