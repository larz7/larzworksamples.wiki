<h2 id="docker-setup" data-subheading-of="getting-started">
  Docker setup
</h2>

Docker is used for deployment infrastructure. The recommended path for installation is to [fetch the installer from docker.com](https://docs.docker.com/engine/installation/mac/) and follow the instructions. The all-in-one Docker Toolbox installer will provide a VirutalBox VM and the relevant docker client binaries. It is also possible to install view Homebew, but these recipes can often be out of date so its typically better to install / upgrade via the toolbox method.

Once installed, the all-one-one toolbox should have created a Docker VM named `default` and given you access to the `docker-machine command`.

```
docker-machine status default
```

If the `default` machine isn't already running, you should be able to start it.

```
docker-machine start default
```

If you are _not_ connected to the VPN (DevNet), then you should be able to ping your VM. If you need to work on the VPN, then see the [Docker on the VPN](#docker-vpn) instructions.

```
ping $(docker-machine ip default)
```

Since your Docker setup is maintained inside a VM, you need to configure some environment variables so that your `docker` commands work. You might want to check out the output of `docker-machine env default` to see which environment variables it thinks you should set. As long as nothing looks troubling, you can go ahead and run it.

```
eval $(docker-machine env default)
```

All images are stored in a private registry (multiple registries in practice), but there is a primary development repository, and in order to configure it you must tell docker how to login to it. Here's an example:

```
docker login -u myuser -p mypass -e myemail docker.xxxx.null.net
```

This will write a JSON configuration file to `~/.docker/config.json`, which contains the login credentials you just provided, and is a standard docker point of configuration. You can ask a service and infrastructure architect for the credentials that you should use.  (Note: if you received just an email and a token, the token may be the username:password, Base64 encoded.)

Verify your installation with the following image pull:

```
docker pull docker.xxxx.xxxx.com/units/foundation-alpine-3-2-jdk8
```