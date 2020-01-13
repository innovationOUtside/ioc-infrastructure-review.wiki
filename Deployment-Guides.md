Recipes for deploying Jupyter installations:

- [Reference deployment of JupyterHub with docker](https://github.com/jupyterhub/jupyterhub-deploy-docker): runs JupyterHub components in a Docker container on host; OAuthenticator and GitHub OAuth to authenticate users; DockerSpawner to spawn single-user Jupyter Notebook servers in separate Docker containers on same host; persists JupyterHub data in a Docker volume on the host and user notebook directories in Docker volumes on host.
- [The Littlest JupyterHub](https://the-littlest-jupyterhub.readthedocs.io/en/latest/index.html)
- [Zero to JupyterHub with Kubernetes](https://zero-to-jupyterhub.readthedocs.io/en/stable/): an official documentation guide to deploying Jupyterhub on Kubernetes using Google Cloud Engine (GKE), Microsoft Azure Container Service (AKS), Amazon Web Services (AWS) or Red Hat OpenShift. 
- [Deploying JupyterHub with Kubernetes on OpenStack](https://blog.jupyter.org/how-to-deploy-jupyterhub-with-kubernetes-on-openstack-f8f6120d4b1): a tutorial on the official Jupyter blog;
- [Berkeley JupyterHubs](https://github.com/berkeley-dsep-infra/datahub): repo containing a fully reproducible configuration for JupyterHub on datahub.berkeley.edu, as well as its single user image;
- [On-demand Notebooks with JupyterHub, Jupyter Enterprise Gateway and Kubernetes](https://blog.jupyter.org/on-demand-notebooks-with-jupyterhub-jupyter-enterprise-gateway-and-kubernetes-e8e423695cbf) (tutorial on official Jupyter blog); see also [JupyterHub on Google Cloud / Google Container Engine - presentation ](https://docs.google.com/presentation/d/1ELYepgptS7LcpBwjrotPRcQENr_WlxX0eQaBvzZonxs/edit)
- [Deploying a Containerized Jupyterhub Server with Docker](https://opendreamkit.org/2018/10/17/jupyterhub-docker/) (as deployed at the *University of Versailles*): uses Docker Compose to assemble a Traefic reverse proxy container, a Jupyterhub container runner dockerspawner and oauthenticator, a custom JupyterLab container, and docker volumes to persist user state
- [Installing Jupyterhub on Digital Ocean](https://pythonforundergradengineers.com/installing-jupyter-hub.html): walkthrough of a deployment developed for courses at a community college in the Pacific Northwest;
- [Jupyterhub/nbgrader reference implementation](https://github.com/jupyterhub/jupyterhub-deploy-teaching)  [*incomplete*... you still need to "just know" how to complete some of the admin steps...]
- [Run Jupyter Notebook behind a nginx reverse proxy subpath](https://nathan.vertile.com/blog/2017/12/07/run-jupyter-notebook-behind-a-nginx-reverse-proxy-subpath/) *(when I tried this, the original login did not seem to appear down the path? Running at `/` base level rather than down the `/groot` path did work okay*)
- [Configuration of Jupyterhub on AWS](https://github.com/jamesfolberth/stem-camp-deploy): *"configuration of Jupyterhub, Docker containers for Jupyter notebook instances, and NFS mounted home partitions for the Northrop Grumman STEM Camp - Data Science Track (25 students using Jupyter notebooks in a week-long Introduction to Data Science Summer camp)"*;
- [A take on Zero-to-JupyterHub with Kubernetes using a very specific tech stack](https://github.com/parente/z2jh-aws) (Mac);
- [JupyterHub on Hadoop](https://jupyterhub-on-hadoop.readthedocs.io/en/latest/)
- AWS
  - [Installing JupyterHub on Amazon AWS](http://labs.edina.ac.uk/blog/ben-butchart/installing-jupyterhub-amazon-aws) (Edina Labs blog post)
  - [Running Jupyter notebooks on AWS](https://www.guru99.com/jupyter-notebook-aws-docker.html) (blog post)
  - [Launch The Littlest JupyterHub on AWS using Terraform ](https://github.com/joshuakalla/tf-jupyterhub-aws)
  - [Zero to JupyterHub with Ansible](https://mast-labs.stsci.io/2019/02/zero-to-jupyterhub-with-ansible), MAST Labs, *self-healing, Kubernetes-managed JupyterHub cluster on Amazon Web Services using Ansible*.
  - [Jupyter notebook with persistence on AWS spot instance](https://medium.com/@sdhnshu/pro-deep-learning-setup-at-90-off-e9e68f5e84ec)
- IBM [Fabric for Deep Learning](https://github.com/IBM/FfDL) (FfDL, pronounced *fiddle*): *a Deep Learning Platform offering TensorFlow, Caffe, PyTorch etc. as a Service on Kubernetes, fronted by Jupyter notebooks*
- [How to Setup Your JupyterLab Project Environment](https://towardsdatascience.com/how-to-setup-your-jupyterlab-project-environment-74909dade29b): simple, single web page app configurator to help set up a personal JupyterLab environment running on a local machine with docker installed. Reuses a third party container, allows user to define a login password and local host port the service should run; local environment files shared from a directory on host mounted into the container. The configurator generates a simple script to build and launch the container with the relevant settings (the configurator can also optionally set to download and install docker). This is a simple, but powerful, idea. It should be possible to create a simple variant of the configurator that allows you to select different base containers, for example, or perhaps use repo2docker or similar to build the image from a repo.
- [`Carme`](https://carme.ai/): an emerging framework for creating *"Jupyter and Container centric data science workflows for building AI applications"*. The framework includes helpers for launching Jupyterhub, and the Carme framework, using various cloud providers:
  - [Creating Jupyterhub on Google Cloud Platform (GCP)](https://carme.ai/blog/installing-jupyterhub-gcp/)
  - [Creating Jupyterhub on Azure with Cloud Shell](https://carme.ai/blog/installing-jupyterhub-azure-cloudshell/)
- [Personal Jupyterhub deployment with GPU-supporting Base Containers](https://negativesign.com/blog/2018/11/11/docker-and-jupyterhub-for-deep-learning/)
- [Jupyterhub w/ Postgres backend running in Docker](https://github.com/PHI-Toolkit/jupyterhub-deploy-docker-localhost): setup includes domain name mapping; config settings to manage tmp_authenticator, dummy_authenticator (default), github_authenticator
- [Jupyter in a single Docker container, reference deployment](https://github.com/IzODA/jupyterhub): (Runs the JupyterHub components in a Docker container on the host, Uses DockerSpawner to spawn single-user nb2kg Jupyter Notebook servers in separate Docker containers on the same host, Persists JupyterHub data in a Docker volume on the host, Persists user notebook directories in Docker volumes on the host, Uses LDAPAuthenticator to authenticate users)
- [add SSL with Let's Encrypt](https://janakiev.com/blog/jupyter-notebook-server/) to the mix...
- [JupyterHub on Hadoop](https://jcrist.github.io/jupyterhub-on-hadoop/index.html)
- [JupyterHub on GCloud](https://github.com/DigiKlausur/jupyterhub-on-gcloud): Jupyterhub deployment on Google cloud engine for teaching; *"configs to deploy JupyterHub for teaching on Google Cloud Engine capable of handling 50 to 60 students. It uses systemd spawner to spawn users. However, due to unreliability of a single server running JupyterHub, we are switching to Kubernetes. This deployment is useful for small class consisting of maximum 50-60 students"*;
- [Binderhub on Azure](https://github.com/alan-turing-institute/binderhub-deploy) from Alan Turing Institute
- And Another from the Turing Institute, this [Zero to BinderHub](https://github.com/alan-turing-institute/the-turing-way/blob/master/workshops/build-a-binderhub/workshop-presentations/zero-to-binderhub.md) guide;
- [Vagrant Testing Environment for Jupyterhub CAS Authenticator](https://github.com/cwaldbieser/vagrant_jhub_cas_test_env): example of using Vagrant to bring up JupyterHub in a VM with a particular auth setup;
- [JupyterLab on Oracle Cloud](https://gianniceresa.com/2019/12/jupyter-sandbox-in-an-oracle-cloud-compute-instance/)


| Deployment  | Size  | Examples  |
|---|---|---|
| [Zero to JupyterHub with Kubernetes](https://zero-to-jupyterhub.readthedocs.io/en/stable/)  | Large (100s+)  |   |
| [The Littlest JupyterHub](https://the-littlest-jupyterhub.readthedocs.io/en/latest/index.html)  | Small (10s)  |   |
|  [Deploying a Containerized Jupyterhub Server with Docker](https://opendreamkit.org/2018/10/17/jupyterhub-docker/) |  Medium (100s) |   |

## Tools

- [HubPloy](https://hubploy.readthedocs.io/en/latest/): "a suite of commandline tools & a python library for continuous deployment of JupyterHub on Kubernetes (with Zero to JupyterHub)"; 1) image builder to build images when required; 2) helm wrapper to deploy helm when required.

TH:

- [[Running a local Jupyterhub server with custom images]]