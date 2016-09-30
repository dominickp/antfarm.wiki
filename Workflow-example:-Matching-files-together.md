## Matching files together
This workflow pairs an xml and a pdf file together. The xml and pdf filenames have to match and the pdf has to end with _art.pdf.
```js
var Antfarm = require('antfarm'),
    af = new Antfarm();

var hotfolder = af.createFolderNest("/Users/dominickpeluso/Desktop/Antfarm Example/FTP Out/");
var tunnel = af.createTunnel("Matching workflow");

tunnel.watch(hotfolder);

// Match .pdf with .xml with a 1 minute timeout
tunnel.match(["*.xml", "*_art.pdf"], 1, function(jobs){
    console.log("MATCHES FOUND " + jobs[0].getName(), jobs[1].getName());
    // => MATCHES FOUND myFile.xml myFile_art.pdf
});

// Orphaned files fail out
tunnel.fail(function(job, nest, reason){
    console.log("Job " + job.getName() + " failed:" + reason);
});
```