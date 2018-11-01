Working notes on building up a custom docker image to run with Jupyterhub dockerspawner on a local machine:

- install jupyterhub: `pip3 install jupyterhub`
- create a working directory, cd into it and create a config file:

```
mkdir -p jupyterhubdemo
cd jupyterhubdemo
jupyterhub --generate-config
#which creates: jupyterhub_config.py

#We need the following to make sure the container matches version number
jupyterhub --version

```
- via https://github.com/jupyterhub/dockerspawner#dockerspawner, minimal container:
  - the following minimal python package requirements:
    1. Python >= 3.4
    2. JupyterHub
    3. Jupyter notebook
    4. `CMD` launches `jupyterhub-singleuser` OR the `c.Spawner.cmd` configuration sets the start command.
  - TO DO: how do we launch one or more additional services (eg a database server) over and above `jupyterhub-singleuser` ? Can we run `jupyterhub-singleuser` as part of, or alongside, a `supervisord` call? (eg [Running Multiple Services, such as Jupyter Notebooks and a Postgres Database, in a Single Docker Container](https://blog.ouseful.info/2018/09/12/fragment-running-multiple-services-in-a-single-docker-container/)).
```
ARG JUPYTERHUBVERSION=0.9.4
ARG NBUSER=jovyan

FROM python:3.6
RUN pip3 install \
    jupyterhub==$JUPYTERHUBVERSION \
    'notebook'
#The jupyterhub version in the container should match the Jupyterhub version used to launch it

#I'm not sure if we can go even more minimal, though insecure, by commenting out the non-root user?
#eg I'm not sure if `jupyterhub-singleuser` would need modifying with --allow-root somehow?

# create a user, since we don't want to run as root
RUN useradd -m $NBUSER
ENV HOME=/home/$NBUSER
WORKDIR $HOME
USER $NBUSER

CMD ["jupyterhub-singleuser"]
```

- build the container: `docker build --build-arg JUPYTERHUBVERSION=0.9.3 -t ioc/demojhcontainer .`

- edit the `jupyterhub_config.py` file:
  - `c.JupyterHub.spawner_class = 'dockerspawner.DockerSpawner'`
  - `c.DockerSpawner.image = 'ioc/demojhcontainer'`
  - the container should really be tagged, so eg you can track/call on images with different Jupyterhub versions
 
- running `jupyterhub` with the above config didn't work out of the can for me - there seemed to be a network issue getting the local docker IP addresses right; via https://github.com/jupyterhub/dockerspawner/issues/198#issuecomment-404412344 the following seemed to help (add the following to `jupyterhub_config.py`):

```
from jupyter_client.localinterfaces import public_ips
ip = public_ips()[0]

c.JupyterHub.hub_ip = ip
c.DockerSpawner.host_homedir_format_string = "/home/{username}/jupyterhub"

#TH: I'm not sure what these do? When is what removed?
c.DockerSpawner.remove_containers = True
c.DockerSpawner.remove = True
```

- you should now be able to run `jupyterhub` in the dir containing the `jupyterhub_config.py` file. The container that is launched will be the container identified by the `c.DockerSpawner.image` parameter.

- login can be simplified to allow any username to login to the server without any password by using the dummy authenticator:
  - `pip3 install jupyterhub-dummyauthenticator`
  - `c.JupyterHub.authenticator_class = 'dummyauthenticator.DummyAuthenticator'`
  - optionally, add the same password for any username: `c.DummyAuthenticator.password = "PA$$WORD"`

- alternatively, to run the notebook as a temporary "disposable" notebook server, without the need for any login, use the `tmpauthenticator`:
  - `pip3 install jupyterhub-tmpauthenticator`
  - `c.JupyterHub.authenticator_class = 'tmpauthenticator.TmpAuthenticator'`

See also: [[Running Jupyterhub with user selected Docker containers]]