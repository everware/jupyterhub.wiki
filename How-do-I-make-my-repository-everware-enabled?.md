1. Create `Dockerfile`, that describes Docker image 

  - launches jupyterhub wrapper for IPython (Jupyter)
  - installs all necessary libraries/modules for your code

  it can be as simple as this:

  ```
FROM anaderi/rep-jupyterhub
MAINTAINER Noel Dawe <noel.dawe@cern.ch>

RUN pip2 install rootpy==0.8.0 root_numpy==4.3.0
  ```
  (taken from https://github.com/everware/everware-dimuon-example/blob/master/Dockerfile, REP stands for [Reproducible Experiment Platform](http://github.com/yandex/rep) and is an environment to support running Machine Learning research in reproducible way).

2. Test that docker container builds locally by running `docker build .` from your repository directory
3. Commit & push `Dockerfile` to your repository
4. Test that your repository creates successfully on [everware demostand](http://login.miptcloud.com:55009/).