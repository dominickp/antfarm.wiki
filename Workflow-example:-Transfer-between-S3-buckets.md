# Transferring between S3 buckets

<img src="https://i.imgur.com/v2tZqT5.png" width="400">

```js
var Antfarm = require('../lib/antfarm'),
    af = new Antfarm({
        log_out_level: "debug"
    });

var input_bucket = af.createS3Nest("my-input-bucket", "", 5, true);
var output_bucket = af.createS3Nest("my-output-bucket", "", 5, true);

var tunnel = af.createTunnel("S3 download workflow");

tunnel.watch(input_bucket);

tunnel.run(function(job, nest) {
    console.log("Downloaded job" + job.getName() + " from input bucket!");
    job.move(bucket_out, function(s3Job) {
        console.log("Uploaded to " + s3Job.getPath());
    });
});
```