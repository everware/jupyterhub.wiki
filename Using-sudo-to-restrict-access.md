Since Jupyter Hub needs to spawn processes as other users (that's kinda the point of it),
the simplest way to run it is as root.
But this isn't especially safe, because you have a process running on the web as root.
Any vulnerability in the JupyterHub process would be pretty catastrophic.

A more prudent way to run the server while preserving functionality
is to create a dedicated user with sudo access restricted to the single-user launch script.
To do this, first create a user:

    sudo useradd rhea

This user shouldn't have a login shell or password.

Give the user sudo permissions *only for launching the single-user server*,
by adding the following to /etc/sudoers (use `visudo` for safe sudoers editing):

    rhea ALL=NOPASSWD: /usr/local/bin/jupyterhub-singleuser

*The exact path for jupyterhub-singleuser may differ, depending on how it was installed.*

Then, when you start the multi-user server, do it as this new user:

    sudo -u rhea jupyterhub



