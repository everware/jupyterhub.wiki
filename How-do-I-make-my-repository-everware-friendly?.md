To make your repository `everware` friendly it needs to contain a `Dockerfile` which describes how to
build the container you want your code to run in. The only requirement your container has to meet
is that it has to execute a special script in its `RUN` statement.

The simplest thing you can do is make your container inherit `FROM` one that already works with `everware`:

1. Create a `Dockerfile` with the following contents:

  ```
FROM anaderi/rep-jupyterhub
MAINTAINER Noel Dawe <noel.dawe@cern.ch>

RUN pip2 install rootpy==0.8.0 root_numpy==4.3.0
  ```

  This container inherits from the `rep-jupyterhub` container which takes care of the special `RUN` statement and contains lots of useful scientific software already. In addition we install the `rootpy` and `root_numpy` libraries. This `Dockerfile` is used in the [everware-dimuon-example](https://github.com/everware/everware-dimuon-example/blob/master/Dockerfile). REP stands for [Reproducible Experiment Platform](http://github.com/yandex/rep) and is itself an environment which supports doing Machine Learning research in reproducible way.

2. Test that docker container builds locally by running `docker build .` from your repository's directory
3. Commit & push `Dockerfile` to your repository
4. Test that your repository works on the [everware demostand](http://login.miptcloud.com:55009/).


# Starting from scratch

If you want to start from scratch or have an existing `Dockerfile` you want to modify take a look at the [`basic-container`](//github.com/everware/basic-container) repository.

The `basic-container/base` directory contains the most basic container that will work. The three requirements are that you need to install `ipython-notebook`, a special single-user entry point to the notebook, and the `singleuser.sh` script.

The notebook used for the web interface runs in `python3`. You can use what ever version you like for your notebook kernels.

The `jupyterhub-singleuser` entry point script takes care of starting the notebook server and registering it with the rest of `everware` when it starts up.

The `singleuser.sh` script takes care of cloning the git repository into the container once it has started and then starts the notebook server.

You should make sure your version of `singleuser.sh` makes use of all the `JPY_*` environment variables. They tell you which repository to clone, and how the notebook server can connect to the rest of `everware` so that users can get connected to the container once it is up and running.