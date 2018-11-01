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
# Though we probably need to use a modified start command to allow-root ?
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

c.DockerSpawner.remove_containers = True
c.DockerSpawner.remove = True
```

- you should now be able to run `jupyterhub` in the dir container the `jupyterhub_config.py` file.