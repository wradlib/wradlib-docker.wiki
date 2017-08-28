This page provides some experiences with Windows 7 and Docker Toolbox.

### Git/bash installation

Docker Quick Start Terminal (QST) uses the `bash` which comes with `git`, and expects to find `bash` at `C:/Program Files/Git/bin`. Usually, this can only be achieved in case you use admin rights during `git` installation. You could also install the `git` which ships together with the docker toolbox installation package - however, the installation of docker *with* git failed on my machine. So I install git manually with admin rights (to `C:/Program Files/Git/bin`, then installed docker with admin rights (unchecking the git installation). Sounds weird? I guess it does...

### Docker PATH

Similar problem: Installing docker with admin rights adds docker to the admin accounts' path, only. In order to use docker with another user, you have to add docker to your system path or your user path manually.  

### Referencing the docker image

When running the image like

```
$ docker run -i -t -p 8888:8888 -v /host/path/to/notebooks:/home/notebooks -v /host/path/to/wradlib-data:/home/wradlib-data -e WRADLIB_DATA=/home/wradlib-data wradlib:latest /opt/conda/envs/wradlib/bin/jupyter notebook --notebook-dir=/home/notebooks --ip='*' --port=8888 --no-browser
```

I had to replace the `wradlib:latest` part by `wradlib/wradlib-docker`. Short test:

```
$ docker pull wradlib/wradlib-docker
$ docker run wradlib/wradlib-docker
```

When I use the `:latest` tag instead, I get `not found`.

### Memory

I had to remove the default VM and create a new one with more memory. Otherwise I'd run into a `no space left on device` error. Instead of removing the default machine (via $ docker-machine rm default), you could also create a new one and name it e.g. `wradlibmachine`.

```
$ docker-machine create -d virtualbox --virtualbox-cpu-count=2 --virtualbox-memory=4096 wradlibmachine
```


### How to mount host directories to the Docker container?

I tried for a long time mounting volumes, but had problems with the file permissions on the mounted directory. This I finally set it up (found [here](https://stackoverflow.com/questions/30864466/whats-the-best-way-to-share-files-from-windows-to-boot2docker-vm/30865500#30865500):

1. Stop the current docker machine (let's say it's name is `wradlibmachine`:
 
   `$ docker-machine stop wradlibmachine`

2. Open the VirtualBox GUI. Right-click the corresponding docker machine (should be powered off), then go for 

   `Settings > Shared Folders > Add new shared folder` 

   Add a name and the corresponding path on your host system (e.g. the paths to your notebooks and to your
   wradlib-data. Check `auto-mount` for each.

3. Via Docker Quickstart Terminal, start your docker machine and ssh into it: 
   
   `$ docker-machine start wradlibmachine`
   `$ docker-machine ssh wradlibmachine`

4. Now perform the mount from docker-side
   
   ```
   $ sudo mkdir /notebooks_share
   $ sudo mount -t vboxsf notebooks /notebooks_share
   $ sudo mkdir /wradlib-data_share
   $ sudo mount -t vboxsf wradlib-data /wradlib-data_share
   ```

   As far as I understand it, the mount is done on the virtual machine box. You can then refer to this mount anytime later when you are running containers. E.g. when you mount the volumes to the wradlib container like this:

5. This is the way to include these volumes on your wradlib-docker container:

   ```
   $ docker run -i -t -p 8888:8888 --volume /notebooks_share:/home/notebooks --volume /wradlib-data_share:/home/wradlib-data -e WRADLIB_DATA=/home/wradlib-data wradlib/wradlib-docker
   ```
 

Obviously, using Docker Toolbox only allows mounting host directories below the home directory. Appears to be different for Docker on Windows 10, but for Windows 7, I had to work in the home directory only.


### Re-create docker-machine from time to time

With a couple of tries starting the notebook server from the docker-machine, I suddenly ran into a `MemoryError` again. Restarting the docker-machine returned

```
$ docker-machine restart default
Restarting "default"...
(default) Check network to re-create if needed...
(default) Waiting for an IP...
Waiting for SSH to be available...
Detecting the provisioner...
Unable to verify the Docker daemon is listening: Maximum number of retries (10)
exceeded
```

Turned out I have to re-create the machine (https://github.com/docker/machine/issues/2879). So I did (see above).


### Checking for IP adress of the docker machine

Get the IP adress via
```
$ docker-machine ip default
```

Then paste that address into your host machine's browser, together with `:8888`. Example:
```
192.168.99.100:8888
```



### Permissions on mounted directories

Due to the weird permissions constellation during the Docker set-up, I had to expicitely share the `home` directory of my user with the local admin account that had been used to install Docker.

### Still not working

These are only the steps I've tried so far. I was not successful running it, yet. I am still trying... this page is just for me not to forget what I've already tried...

Right now, starting the notebook server on the docker machine seems to work, but I cannot connect to the notebook server from my host machine's browser (unable to connect).  

