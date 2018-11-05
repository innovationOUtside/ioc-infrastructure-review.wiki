Recipes for deploying Jupyter installations:

- [The Littlest JupyterHub](https://the-littlest-jupyterhub.readthedocs.io/en/latest/index.html)
- [Zero to JupyterHub with Kubernetes](https://zero-to-jupyterhub.readthedocs.io/en/stable/)
- [Deploying JupyterHub with Kubernetes on OpenStack](https://blog.jupyter.org/how-to-deploy-jupyterhub-with-kubernetes-on-openstack-f8f6120d4b1)
- [On-demand Notebooks with JupyterHub, Jupyter Enterprise Gateway and Kubernetes](https://blog.jupyter.org/on-demand-notebooks-with-jupyterhub-jupyter-enterprise-gateway-and-kubernetes-e8e423695cbf)
- [Deploying a Containerized Jupyterhub Server with Docker](https://opendreamkit.org/2018/10/17/jupyterhub-docker/) (as deployed at the *University of Versailles*)
- [Jupyterhub/nbgrader reference implementation](https://github.com/jupyterhub/jupyterhub-deploy-teaching)  [*incomplete*... you still need to "just know" how to complete some of the admin steps...]
- [Run Jupyter Notebook behind a nginx reverse proxy subpath](https://nathan.vertile.com/blog/2017/12/07/run-jupyter-notebook-behind-a-nginx-reverse-proxy-subpath/) *(when I tried this, the original login did not seem to appear down the path? Running at `/` base level rather than down the `/groot` path did work okay*)
- AWS
  - [Installing JupyterHub on Amazon AWS](http://labs.edina.ac.uk/blog/ben-butchart/installing-jupyterhub-amazon-aws)
  - [Running Jupyter notebooks on AWS](https://www.guru99.com/jupyter-notebook-aws-docker.html)
- IBM [Fabric for Deep Learning](https://github.com/IBM/FfDL) (FfDL, pronounced *fiddle*): *a Deep Learning Platform offering TensorFlow, Caffe, PyTorch etc. as a Service on Kubernetes, fronted by Jupyter notebooks*

| Deployment  | Size  | Examples  |
|---|---|---|
| [Zero to JupyterHub with Kubernetes](https://zero-to-jupyterhub.readthedocs.io/en/stable/)  | Large (100s+)  |   |
| [The Littlest JupyterHub](https://the-littlest-jupyterhub.readthedocs.io/en/latest/index.html)  | Small (10s)  |   |
|  [Deploying a Containerized Jupyterhub Server with Docker](https://opendreamkit.org/2018/10/17/jupyterhub-docker/) |  Medium (100s) |   |


TH:

- [[Running a local Jupyterhub server with custom images]]