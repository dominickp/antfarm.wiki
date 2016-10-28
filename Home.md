Welcome to the antfarm wiki!

[API reference](https://dominickp.github.io/antfarm)

## Overview
The antfarm framework provides several useful abstractions to make workflows easy and quick to build. Tunnels are divided workflows which contain all of the program logic. Like antfarm itself, tunnels can be as large or as small as you'd like. Jobs are created when a tunnel watches a nest. A nest is an object that stores or produces jobs (S3 bucket, folder, webhook, FTP, etc...). If a tunnel is watching a nest, when an item arrives in the nest, it triggers the tunnel's program logic. 

<img src="https://i.imgur.com/5kmUK9j.png" alt="antfarm overview" width="500">