## Overview
Tunnels are defined workflows which modularize and run your program code.

```js
// Build a Tunnel
var tunnel = af.createTunnel("Hotfolder sorting workflow");
```

## Usage
### Nest watching
Tunnels are triggered by the arrival of [jobs](https://github.com/dominickp/antfarm/wiki/Jobs) in [nests](https://github.com/dominickp/antfarm/wiki/Nests). Tunnels can watch multiple nests.
```js
// Attach the Nest to our Tunnel to watch for new files
tunnel.watch(hotfolder)
```
### Runners
Runners are how you access and manipulate jobs that arrive in your workflow. They also help you break up your workflow components into component parts. When a nest triggers a tunnel, it triggers a given runner is called. Each run callback is given a job and nest object, to access properties from those objects within your application. You can have multiple runners.

#### run
This function runs application code asynchronously.
```js
// When a new file is found, execute the following
tunnel.run(function(job, nest){
    // your application code
});
```

#### runSync
This function runs application code synchronously. Use the _done_ function to complete the runner, moving on to the next one.
```js
tunnel.runSync(function(job, nest, done){
    console.log("Do this first");
    done();
});

tunnel.runSync(function(job, nest, done){
    console.log("Do this second");
    job.move(my_ftp, function(){
        done();
    });
});
```

#### match
The match runner pairs files together based on glob-like filename patterns. If a match is not found, the job fails with an orphan timeout. A jobs object is returned, which is just an array of matched jobs.

```js
// Match .pdf with .xml with a 1 minute timeout
tunnel.match(["*.xml", "*_art.pdf"], 1, function(jobs){
    console.log("MATCHES FOUND " + jobs[0].getName(), jobs[1].getName());
    // => MATCHES FOUND myFile.xml myFile_art.pdf
});
```

### Handling problems
When an exception is thrown, the following fail runner is called.
#### fail
```js
// When a job fails, execute the following
tunnel.fail(function(job, nest, reason){
    console.log("Job " + job.getName() + " failed: " + reason);
});
```