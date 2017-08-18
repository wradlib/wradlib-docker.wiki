This page provides some experiences with Windows 7

### Git/bash installation

Docker Quick Start Terminal (QST) uses bash which comes with git, and expect this to be under C:/Program Files/Git/bin. Usually, this can only be achieved in case you use admin rights during installation. Installing git together with docker toolbox failed on my machine. So I has to install git manually with admin rights to C:/Program Files/Git/bin, then install docker with admin rights (unchecking git installation).

### Docker PATH

Similar problem: Installing docker with admin rights only add docker to the admin accounts path. In order to use docker with another user, you have to add docker to your system path or your user path.  

### Tags

wradlib:latest did not work for me, I had to use wradlib:latest_py36

### Memory

I had to remove the default VM and create a new one with more memory. Otherwise I'd run into a `no space left on device` error.

```
$ docker-machine rm default
$ docker-machine create -d virtualbox --virtualbox-cpu-count=2 --virtualbox-memory=4096 default
```

### Using image ID instead of name

I repeatedly ran into the problem that the image could not be found:

```
$ docker run wradlib/wradlib:latest_py36
Unable to find image 'wradlib/wradlib:latest_py36' locally
```

Instead, I used the image id and it worked. Get the image id via

```
$ docker images
REPOSITORY               TAG                 IMAGE ID            CREATED         SIZE
wradlib/wradlib-docker   latest_py36         0baf4d4f0b20        7 weeks ago     2.97GB
```

### Beware

I was not successful running it, yet. I am still trying... so this page is just for me not to forget.

