# Jobs
Jobs are objects which are produced from a given nest which trigger behavior. In most cases, a job is a file -- but that is not always the case.

## Usage
Within a [tunnel](https://github.com/dominickp/antfarm/wiki/Tunnels) runner, job objects are provided.
```js
tunnel.run(function(job, nest, done){
    console.log(job.getName());
});
```

### Methods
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