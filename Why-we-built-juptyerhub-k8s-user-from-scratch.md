## What is juptyerhub-k8s-user?
[juptyerhub-k8s-user](https://hub.docker.com/r/data8/jupyterhub-k8s-user/) is a docker image that contains the functionality for a juptyerhub user notebook server. When a student logs in and clicks "Start My Server", Kubespawner creates a pod with this image.

## Why we build juptyerhub-k8s-user from scratch
Docker follows a simple inheritance model which allows the developer to build upon. Our initial approach was to inherit from [jupyterhub/singleuser](https://github.com/jupyterhub/dockerspawner/tree/master/singleuser) and then add functionality that was specific to data-8's needs. This was similar to the [past approach](https://github.com/data-8/systemuser/blob/nodrive/Dockerfile) that we used for data-8's deployment when we were using Dockerspawner. However, we experienced a lot of issues with trying to inherit from jupyterhub/singleuser. After discussion with [@yuvipanda](https://github.com/yuvipanda), we concluded that it was better to build our entire jupyterhub user image from scratch for the following reasons:

### 1. Multiple levels of inheritance is confusing
The inheritance tree for jupyterhub/singleuser was as follows: juptyerhub-k8s-user > [jupyterhub/singleuser](https://github.com/jupyterhub/dockerspawner/tree/master/singleuser) > [jupyter/scipy-notebook](https://github.com/jupyter/docker-stacks/blob/master/scipy-notebook) > [jupyter/minimal-notebook](https://github.com/jupyter/docker-stacks/tree/master/minimal-notebook) > [jupyter/base-notebook](https://github.com/jupyter/docker-stacks/tree/master/base-notebook) > debian

### 2. The inability to control ancestors
There's not really a flexible way to control the commands being run in the parent Dockerfiles. One of the biggest pitfalls of this is stated in the next point.

### 3. Unnecessary things being installed
Many of the ancestors we were inheriting from were simply unnecessary for data-8's needs. For example in [jupyter/scipy-notebook](https://github.com/jupyter/docker-stacks/blob/master/scipy-notebook/Dockerfile), we install python2 packages which we then later disable in the actual Dockerfile we control: `RUN mv /usr/local/share/jupyter/kernels/python2 /var/tmp/`. Building from scratch allows us to simply just not install python2 packages. By not installing unnecessary things, we were able to decrease the size of our user image by approximately 1GB.

### 4. A better understanding of your image
Needless to explain, building from the ground up gave us better understanding of what exactly was happening in our image.

