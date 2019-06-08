Should really automate lots of this from search on Github API.

Really need a column for Auth? GPU support? Organisation? Also distinguish between proxy (nginx or Traefik. At least one of below was Traefik, I think, but I didn't record it...)

Maybe also a table for configurators, eg [lean-data-science/jupyterlab-configuration](https://github.com/lean-data-science/jupyterlab-configuration), a simple form based UI to help generate config files.

| Repo | Application | Desc  | Usecase  | Provisioner | Infrastructure | Notes | Latest Commit |
|---|---|---|---|---|---|---|---|
|  [jupyterhub/jupyterhub-deploy-docker](https://github.com/jupyterhub/jupyterhub-deploy-docker) | Jupyterhub  | Official reference deployment  |  Reference deployment |  Docker |   |   | Sep 18|
| [jupyterhub/zero-to-jupyterhub-k8s](https://github.com/jupyterhub/zero-to-jupyterhub-k8s)  | JupyterHub  | Official reference deployment  | Reference deployment  |  Kubernetes/Helm |   |   | Nov 18 |
|  [jupyterhub/jupyterhub-deploy-teaching](https://github.com/jupyterhub/jupyterhub-deploy-teaching)  (but issues? [here](https://mechmotum.github.io/blog/jupyter-winter-2019.html))|  Notebook+nbgrader+nginx | Reference deployment of JupyterHub and nbgrader on a single server  | Reference deployment  |  Ansible |   |  Use (optionally) https://letsencrypt.org/ for generating SSL certificates | Jan 18 |
|  [NERSC/jupyterhub-deploy](https://github.com/NERSC/jupyterhub-deploy) | JupyterHub  |   |   |  Docker |   | including auth and spawner modules  | Nov 18|
|  [1and1/debianized-jupyterhub](https://github.com/1and1/debianized-jupyterhub) |  JupyterHub | | Debian packaging |  Docker |   | Debian packaging of JupyterHub | Nov 18 |
|  [pl31/heroku-jupyter](https://github.com/pl31/heroku-jupyter) | Notebook |   | Course  | Manual  | Heroku; CloudFoundry  |   | Mar 18 |
| [SeaDude/Azure-JupyterHub](https://github.com/SeaDude/Azure-JupyterHub)  |  JupyterHub+nginx |   | |  Manual | Azure  |   | Nov 18 |
|  [esa-esdl/jupyterhub-deploy](https://github.com/esa-esdl/jupyterhub-deploy) |  JupyterHub | | Reference deployment  |    Docker | |  | Jun 18 |
|  [esa-esdl/jupyterhub-k8s](https://github.com/esa-esdl/jupyterhub-k8s) | JupyterHub | JupyterHub deployment for ESDL project |  Project deployment | Manual  |   Google Cloud | Uses Kubernetes; main focus is project customisation | Nov 18 |
|  [esa-esdl/jupyterhub-swarm](https://github.com/esa-esdl/jupyterhub-swarm) |  | |  Reference deployment  | Docker+Docker Swarm   |  |   | Nov 18 |
|  [ProfessorKazarinoff/jupyterhub-engr114](https://github.com/ProfessorKazarinoff/jupyterhub-engr114) | JupyterHub+nginx+SSL |   |   | Manual | Digital Ocean | ENGR114 Winter 2018  | Nov 18 |
|  [ProfessorKazarinoff/jupyterhub-svr](https://github.com/ProfessorKazarinoff/jupyterhub-svr) |  JupyterHub+nginx | |  Course  | Manual |  Digital Ocean |   | Nov 18|
|  [DigiKlausur/jupyterhub-on-gcloud](https://github.com/DigiKlausur/jupyterhub-on-gcloud) | JupyterHub  |   |   | Manual  |  Google Cloud |   | Oct 18 |
| [DigiKlausur/jupyterhub-on-kubernetes](https://github.com/DigiKlausur/jupyterhub-on-kubernetes)  | JupyterHub  |   |   | Kubernetes/manual  |  Google Cloud |   | Oct 18 |
|  [ianblenke/docker-jupyterhub](https://github.com/ianblenke/docker-jupyterhub) | JupyterHub  | |  |  docker-compose |   |   Dockerized deployment on an IBM ppc64le or generic x86_64 docker engine host. | Sep 18 |
|  [compbiocore/jupyterfleet](https://github.com/compbiocore/jupyterfleet) |   | |  | Jupyterfleet  | AWS   | Deploy and configure a group of AWS instances running Jupyter for teaching  | Sep 18 |
|  [jupyter-on-openshift/poc-hub-singapore-ntu](https://github.com/jupyter-on-openshift/poc-hub-singapore-ntu) |  JupyterHub+LDAP | Teaching environment  | Proof of concept | Manual | OpenShift |   Proof of concept teaching environment; useful checklist of considerations  | Sep 18 |
|  [vsoch/repo2docker-jupyterlab](https://github.com/vsoch/repo2docker-jupyterlab) |  JupyterLab | |  Template  | repo2docker |   |  build->test->deploy containershare template for a jupyterlab container | Aug 18 |
| [ektar/docker-jupyter-ldap](https://github.com/ektar/docker-jupyter-ldap)  | Jupyter+LDAP  |   |   | Manual |  |  Intended for use w/ Kubernetes deployment   | Aug 18 |
|  [opendatacube/odc-docker-jupyterhub](https://github.com/opendatacube/odc-docker-jupyterhub) | JupyterHub+Github_OAuth+ODC  |   |   | Docker  |   |   | Feb 18 |
|  [aeksco/hackathon_jupyterhub](https://github.com/aeksco/hackathon_jupyterhub) | JupyterHub+nginx+Github_OAuth  |   |   | Docker  |   |  Hackathon-friendly JupyterHub deployment with Docker & NGINX. | Jun 18 |
|  [valiantone/openshift-jupyter-ds](https://github.com/valiantone/openshift-jupyter-ds) |   |   |   | Docker  | OpenShift  |  Alpine Linux  | May 18 |
|  [RodionChachura/deploy-notebook](https://github.com/RodionChachura/deploy-notebook) | Notebook  | |  |  Shell script   |  AWS Lambda  |   | May 18 |
|  [lsst-sqre/k8s-ncsa-jupyterlab-config](https://github.com/lsst-sqre/k8s-ncsa-jupyterlab-config) | JupyterLab  |  | Config | | Kubernetes |   | May 18 |
|  [zifeo/deep-jupyter](https://github.com/zifeo/deep-jupyter) | Notebook  | |  |  Docker  |   | Spawn a GPU-powered and dockerized jupyter instance  | May 18 |
|  [CRIStAL-PADR/jupyterhub-template](https://github.com/CRIStAL-PADR/jupyterhub-template) | JupyterHub  |   |   |  Manual | AWS EC2  |   | Feb 18 |
|  [brockpalen/tf-jupyterhub](https://github.com/brockpalen/tf-jupyterhub) |   |   |   |  Terraform | Kubernetes  |  University of Michigan | Jan 18 |
|  [FeherBalazs/text-analytics-service](https://github.com/FeherBalazs/text-analytics-service) | Notebook+[JupyterKernelGateway,Flask]  |   | Microservice  |   | CloudFoundry  |   | Dec 17 |
|  [EdwardJKim/jupyterhub-accy-openstack](https://github.com/EdwardJKim/jupyterhub-accy-openstack) | JupyterHub  |  |Course  | Ansible  | OpenStack   |  ACCY 570 & 571, University of Illinois; hub server is both a NFS server (to serve user's home directories) and the JupyterHub server; auth via Shibboleth handshake | Oct 17 |
|  [jenkstom/ansible-jupyterhub](https://github.com/jenkstom/ansible-jupyterhub) |  JupyterHub |  | | Ansible  | Digital Ocean  |  | Jun 18 |
|  [deebuls/vagrant_ansible_jupyterhub](https://github.com/deebuls/vagrant_ansible_jupyterhub) | JupyterHub+nbgrader  |   |   |  vagrant+Ansible |   |   | Sep 18 |
|  [andrewrothstein/ansible-jupyter-supervisord](https://github.com/andrewrothstein/ansible-jupyter-supervisord) |  Notebook+supervisord |  | | Ansible  |   |   | Jan 18 |
|  [UMD-DCIC/jupyterhub-ansible](https://github.com/UMD-DCIC/jupyterhub-ansible) | JupyterHub  | |  |  Ansible   |   | UMD-DCIC ; uses LDAP | Feb 18 |
|  [cbertinato/ansible-jupyterhub](https://github.com/cbertinato/ansible-jupyterhub) | JupyterHub  |   |   |  Ansible |  |  | Nov 18 |
|  [nuitrcs/ansible-jupyterhub](https://github.com/nuitrcs/ansible-jupyterhub) |  JupyterHub  |   | Workshops  | Ansible  |   | Jupyterhub setup for workshops  | Nov 18 |
|  [CyVerse-Ansible/ansible-jupyterhub](https://github.com/CyVerse-Ansible/ansible-jupyterhub) | JupyetrHib+Cyverse_auth+docker  |   |   |   |   |   | Jul 18 |
|  [packer-jupyternotebook](https://github.com/NeCTAR-RC/packer-jupyternotebook) | Notebook  |   |   |  Packer+Ansible | OpenStack  |  NeCTAR Research Cloud environment ; requires QEMU| May 18 |
|  [davidedelvento/ansible-jupyterextension](https://github.com/davidedelvento/ansible-jupyterextension) |   |  extensions-management | extensions-management  |  Ansible |   | ansible role to install, remove or update Jupyter nbextensions, serverextensions and bundlerextensions  | Sep 17 |
|  [yuvipanda/jupyterhub-singlenode-deploy](https://github.com/yuvipanda/jupyterhub-singlenode-deploy) |   JupyterHub+nginx  | |  | vagrant+Puppet  |   |   | Mar 17 |
|  [RSE-Sheffield/jupyterhub-gridengine-sharc](https://github.com/RSE-Sheffield/jupyterhub-gridengine-sharc) |   JupyterHub |   |  Cluster deployment |  Puppet  |  | University of Sheffield's ShARC cluster; configuring JupyterHub for a Grid Engine HPC cluster so that JupyterHub can spawn and monitor a single-user Jupyter session per user on worker node(s) that satisfy user-specified resource requests| Oct 18 |
|  [FAU-DLM/GPU-Jupyterhub](https://github.com/FAU-DLM/GPU-Jupyterhub) | JupyterHub+Tensorflow+Pytorch+Keras  |   |   | Docker  |   | GPU support  | Nov 18 |
|  [defeo/jupyterhub-docker](https://github.com/defeo/jupyterhub-docker) | JupyterHub+Traefik  |   |   |  Docker Compose |   | JupyterHub+DockerSpawner+OAuth2 server with Traefik proxy, based on docker-compose  |  Nov 18 |
|  []() |   |   |   |   |   |   | |
