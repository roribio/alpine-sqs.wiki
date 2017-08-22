This page gives instructions for sharing files/volumes/directories/folders between the docker container and the host machine.

> This extract has been taken verbatim from [rocker's](https://github.com/rocker-org/rocker/wiki/Sharing-files-with-host-machine) wiki page.

## Mac ##

The ability to share volumes with Mac hosts is [built into Docker `>= 1.3`](http://blog.docker.com/2014/10/docker-1-3-signed-images-process-injection-security-options-mac-shared-directories/). Just link any volume (under /Users/) as you would on Linux: 

```
docker run -v /Users/bob/myapp/src:/src [...]
```

_Still need to test if this requires any special handling of permissions_.  

## Windows ##

boot2docker provides two current workarounds for sharing directories on Windows, though more native sharing might follow.  The official instructions are [here](https://github.com/boot2docker/boot2docker#folder-sharing) but are more complicated than our preferred method of using the `-v` flag, which you can do like so:

```bash
docker run -d -p 8787:8787 -v /c/Users/foobar:/home/rstudio/foobar rocker/rstudio
```

In this case, `/c/Users/foobar` corresponds to an existing folder on your computer at `C:/Users/foobar`, and `foobar` can be anything. You can now connect to RStudio at http://192.168.59.103:8787 and log in with rstudio/rstusio. With this `-v` method you can read and write files both ways between Windows and RStudio.

The above approach may not always work, as described in [this bug report](https://github.com/boot2docker/boot2docker/issues/846). The workaround is to either use a double slash or $(pwd):

```bash
docker run -d -p 8787:8787 -v //c/Users/foobar:/home/rstudio/foobar rocker/rstudio
```

or

```bash
docker run -d -p 8787:8787 -v /$(pwd):/home/rstudio/foobar rocker/rstudio
```

## Linux ##

As docker runs natively on Linux, you can always link any volume to the container with the `-v` or `--volume` flag, as described in the [docker documentation](http://docs.docker.com).  Note that this overwrites anything on the container that already exists in the target location, and will create the necessary directories if they do not already exist.  We recommend running as a non-root user and linking to a subdirectory in that user's home directory as shown below. 
