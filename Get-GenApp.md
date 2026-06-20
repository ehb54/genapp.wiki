# Get GenApp

# Get GenApp

The current GenApp source is hosted on GitHub:

```sh
git clone https://github.com/ehb54/genapp.git
cd genapp
```

The active/default development branch is `php7designer`. A normal clone of the
GitHub repository should check out that branch automatically. For an existing
clone, use:

```sh
git fetch origin
git switch php7designer
```

If you wish simply to run a local instance and are not interested in web based targets, you can [follow the instructions here](Setup-Local-Development).

If you wish to setup GenApp for generating web targets, you will need to [follow the instructions here](Install-GenApp).

Historical container notes are preserved in the [DockerHub archive page](Archive-Trac-instance-dockerhub).

The following prepared VM images for GenApp are available:
- [Jetstream Atmosphere instructions](Archive-Trac-instance-jetstream-atmosphere)
- [Jetstream OpenStack API instructions](Archive-Trac-instance-jetstream-api)
- [AWS instructions](Archive-Trac-instance-aws)
- [SGCI/TACC Rodeo instructions](Archive-Trac-instance-rodeo)
 
If you would like a GenApp prepared VM image on another cloud provider, please [get in touch](Archive-Trac-join).

If you wish to install your own virtual machine instance, [here are some notes for VirtualBox](Archive-Trac-docs-vbox).

## Security
- [Secure your public facing website!](Deployment-HTTPS)
