+++
title = "Exploring Podman Part 2 - Quadlets"
date = "2026-12-10 17:15:22"

[taxonomies]
tags = ["podman", "quadlet", "rootless"]
+++


{% <detail title="Podman Version: 5.8.9" default_open={false}> %}
```yaml
host:
  arch: amd64
  buildahVersion: 1.43.5
  cgroupControllers:
  - cpu
  - memory
  - pids
  cgroupManager: systemd
  cgroupVersion: v2
  conmon:
    package: conmon-2.2.1-2.fc44.x86_64
    path: /usr/bin/conmon
    version: 'conmon version 2.2.1, commit: '
  cpuUtilization:
    idlePercent: 99.86
    systemPercent: 0.06
    userPercent: 0.08
  cpus: 8
  databaseBackend: sqlite
  distribution:
    distribution: fedora
    version: "44"
  eventLogger: journald
  freeLocks: 2039
  hostname: argus
  idMappings:
    gidmap:
    - container_id: 0
      host_id: 1001
      size: 1
    - container_id: 1
      host_id: 589824
      size: 65536
    uidmap:
    - container_id: 0
      host_id: 1001
      size: 1
    - container_id: 1
      host_id: 589824
      size: 65536
  kernel: 7.3.6-200.fc44.x86_64
  linkmode: dynamic
  logDriver: journald
  memFree: 12090908672
  memTotal: 16613847040
  networkBackend: netavark
  networkBackendInfo:
    backend: netavark
    defaultNetwork: podman
    dns:
      package: aardvark-dns-1.17.1-1.fc44.x86_64
      path: /usr/libexec/podman/aardvark-dns
      version: aardvark-dns 1.17.1
    package: netavark-1.17.2-1.fc44.x86_64
    path: /usr/libexec/podman/netavark
    version: netavark 1.17.2
  ociRuntime:
    name: crun
    package: crun-1.30-1.fc44.x86_64
    path: /usr/bin/crun
    version: |-
      crun version 1.30
      commit: a6e70f254e509ceac317027c858082cc6da34cf2
      rundir: /run/user/1001/crun
      spec: 1.0.0
      +SYSTEMD +SELINUX +APPARMOR +CAP +SECCOMP +EBPF +CRIU +LIBKRUN +WASM:wasmedge +JSON_C
  os: linux
  pasta:
    executable: /usr/bin/pasta
    package: passt-0^20261002.gcba3570-1.fc44.x86_64
    version: |
      pasta 0^20261002.gcba3570-1.fc44.x86_64
      Copyright Red Hat
      GNU General Public License, version 2 or later
        <https://www.gnu.org/licenses/old-licenses/gpl-2.0.html>
      This is free software: you are free to change and redistribute it.
      There is NO WARRANTY, to the extent permitted by law.
  remoteSocket:
    exists: true
    path: /run/user/1001/podman/podman.sock
  rootlessNetworkCmd: pasta
  security:
    apparmorEnabled: false
    capabilities: CAP_CHOWN,CAP_DAC_OVERRIDE,CAP_FOWNER,CAP_FSETID,CAP_KILL,CAP_NET_BIND_SERVICE,CAP_SETFCAP,CAP_SETGID,CAP_SETPCAP,CAP_SETUID,CAP_SYS_CHROOT
    rootless: true
    seccompEnabled: true
    seccompProfilePath: /usr/share/containers/seccomp.json
    selinuxEnabled: true
  serviceIsRemote: false
  slirp4netns:
    executable: ""
    package: ""
    version: ""
  swapFree: 8589930496
  swapTotal: 8589930496
  uptime: 122h 1m 24.00s (Approximately 5.08 days)
  variant: ""
plugins:
  authorization: null
  log:
  - k8s-file
  - none
  - passthrough
  - journald
  network:
  - bridge
  - macvlan
  - ipvlan
  volume:
  - local
registries:
  search:
  - registry.fedoraproject.org
  - registry.access.redhat.com
  - docker.io
store:
  configFile: /home/podrunner/.config/containers/storage.conf
  containerStore:
    number: 7
    paused: 0
    running: 3
    stopped: 4
  graphDriverName: overlay
  graphOptions: {}
  graphRoot: /home/podrunner/.local/share/containers/storage
  graphRootAllocated: 248338448384
  graphRootUsed: 5428756480
  graphStatus:
    Backing Filesystem: btrfs
    Native Overlay Diff: "true"
    Supports d_type: "true"
    Supports shifting: "false"
    Supports volatile: "true"
    Using metacopy: "false"
  imageCopyTmpDir: /var/tmp
  imageStore:
    number: 25
  runRoot: /run/user/1001/containers
  transientStore: false
  volumePath: /home/podrunner/.local/share/containers/storage/volumes
version:
  APIVersion: 5.8.9
  BuildOrigin: Fedora Project
  Built: 1791763200
  BuiltTime: Sun Oct 11 20:00:00 2026
  GitCommit: 40030f4073bd4e1bf4f2fd9df2f6952b4d9d350a
  GoVersion: go1.26.9-X:nodwarf5
  Os: linux
  OsArch: linux/amd64
  Version: 5.8.9
```
{% </detail> %}


## What are Quadlets?

Taken directly from [my last post](@/posts/exploring-podman.md#what-are-quadlets), a Quadlet is any configuration file used to define a Podman resource. The most relevant ones for running containers are [`.container`](https://docs.podman.io/en/latest/markdown/podman-container.unit.5.html), [`.network`](https://docs.podman.io/en/latest/markdown/podman-network.unit.5.html), [`.pod`](https://docs.podman.io/en/latest/markdown/podman-pod.unit.5.html) and [`.volume`](https://docs.podman.io/en/latest/markdown/podman-volume.unit.5.html) - but there are also [`.build`](https://docs.podman.io/en/latest/markdown/podman-build.unit.5.html), [`.image`](https://docs.podman.io/en/latest/markdown/podman-image.unit.5.html) and [`.kube`](https://docs.podman.io/en/latest/markdown/podman-kube.unit.5.html).

All Quadlets are a special type of `systemd` unit file. This means they follow [INI-style configuration](https://en.wikipedia.org/wiki/INI_file) rather than the [YAML format](https://yaml.org/about/) commonly found with Docker/Kubernetes. I will first outline configuration of the first four types (since there is a ton of information), and then initialization next since the process is not straightforwards.

Note that this post exclusively covers a rootless Podman setup. I'm using the rootless `podrunner` user that I [created here](@/posts/exploring-podman.md#rootless-setup).




### `.container`

_Container Quadlet Reference Documentation: [`podman-container.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-container.unit.5.html)_

The most minimal valid Container Quadlet only needs to specify the `Image=`:

```ini,name=hello-world.container
[Container]
Image=docker.io/library/hello-world:latest
```

However, you will likely want to do more. For example, here is a super minimal `nginx` instance that serves up a single HTML page: 

```ini,name=nginx.container
[Container]
ContainerName=nginx
Image=docker.io/library/nginx:latest
PublishPort=8080:80
Volume=%h/nginx-html:/usr/share/nginx/html:rw,Z
```

```html,name=~/nginx-html/index.html
<h1>Hello from your NGINX Quadlet!</h1>
```

> [!TIP]
> I cover 'installing' and starting this [in this section below](@/posts/exploring-podman-part-2-quadlets.md#installing-and-starting-a-quadlet)

But maybe you want something more, like the container automatically restarting if `nginx` crashes. To do this, add a `Restart=` value under the `systemd`-specific `[Service]` section:

```ini,name=nginx.container,hl_lines=7-8
[Container]
ContainerName=nginx
Image=docker.io/library/nginx:latest
PublishPort=8080:80
Volume=%h/nginx-html:/usr/share/nginx/html:rw,Z

[Service]
Restart=on-failure
```

> [!NOTE]
> Here are a few pretty online manpage references for the `Restart=` option under systemd.service(5): [Dash Dash](https://dashdash.io/5/systemd.service#Restart=), [BetterMan](https://betterman.sh/man/systemd.service/5) or [ManKier](https://www.mankier.com/5/systemd.service#Options-Restart). 
>
> If you still prefer barebones HTML renders, here is the [`freedesktop` reference](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#Restart=).
>
> `%h` is a [`systemd` Specifier](https://dashdash.io/5/systemd.unit#specifiers) that references the user's home directory.

If you want this container to automatically start on system boot, add the `[Install]` section:

```ini,name=nginx.container,hl_lines=14-15
[Container]
ContainerName=nginx
Image=docker.io/library/nginx:latest
PublishPort=8080:80
Volume=%h/nginx-html:/usr/share/nginx/html:rw,Z

# Optionally add a description
[Unit]
Description=Minimal NGINX webserver Quadlet

[Service]
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

> [!IMPORTANT]
> For this to work, [lingering](https://dashdash.io/1/loginctl#Commands-User_Commands) must be enabled for the user by an admin with `sudo` privileges:
> ```bash
> sudo loginctl enable-linger podrunner
> ```
> You can check it with:
> ```bash
> [podrunner@argus]~% loginctl list-users
>  UID USER      LINGER STATE
> 1001 podrunner yes    active
> 
> 1 users listed.
> ```

The Podman reference for `[Install]` can be [found here](https://docs.podman.io/en/latest/markdown/podman-container.unit.5.html#install-section), while the actual definition is found in the [systemd.unit(5) manpage](https://dashdash.io/5/systemd.unit#install-section-options).


### `.network`

_Network Quadlet Reference Documentation: [`podman-network.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-network.unit.5.html)_

Rootless Podman containers do not automatically connect to the default `podman` bridge network. If you want to place your application on its own dedicated bridge, you can create a custom network:

```ini,name=nginx-frontend.network
[Network]
NetworkName=nginx-frontend
```

This one is extremely simple, and I've let Podman automatically pick the IPv4 subnet for me. There are many more options, but they are out of scope here.


### `.pod`

_Pod Quadlet Reference Documentation: [`podman-pod.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-pod.unit.5.html)_

A Pod is a convenient way to group multiple containers belonging to one application together. This one is very simple, and only has the name `nginx-webserver`:

```ini,name=nginx-webserver.pod
[Pod]
PodName=nginx-webserver

[Unit]
Description=NGINX webserver
```


### `.volume`

_Volume Quadlet Reference Documentation: [`podman-volume.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-volume.unit.5.html)_

You can also do quite a lot with Volumes, including making them expose mountpoints or images. However, this one is very simple, and is only intended to contain the `index.html` created above (I show how to copy it into the volume in the [Installation section](@/posts/exploring-podman-part-2-quadlets.md#automatic-with-podman-quadlet-install)):

```ini,name=nginx-static-html.volume
[Volume]
VolumeName=nginx-static-html

# Another optional description
[Unit]
Description=Static HTML files that are mounted into NGINX
```


## The `.quadlets` File

These scattered configuration files can feel pretty disorganized, coming from Docker Compose.

However, as I was browsing around local Podman manpages, I came across a something helpful in [`podman-quadlet-install(1)`](https://docs.podman.io/en/latest/markdown/podman-quadlet-install.1.html): you can place all of the Quadlet configurations in a single file, with the (albeit confusing) `.quadlets` filename extension (it is technically NOT a Quadlet).

The format looks like this:

```ini,name=example.quadlets
# FileName=<file name of to-be-generated Quadlet 1>
<Quadlet 1 definition here>
---
# FileName=<file name of to-be-generated Quadlet 2>
<Quadlet 2 definition here>
---
# <repeat for as many Quadlets that you have>
```

Then, when you run `podman quadlet install example.quadlets`, it turns each value from the `# FileName=` header into the Quadlet filename in [the install directory](@/posts/exploring-podman-part-2-quadlets.md#installing-and-starting-a-quadlet), and everything up until the `---` is included in this file.

![quadlet-naming](/assets/exploring-podman-part-2-quadlets/quadlets-install.png)

> [!NOTE]
> Confusingly, even though it starts with an octothorpe, the `# FileName=` header is not considered a comment & is mandatory.

Now, taking all the components above, this is a complete `nginx-webserver.quadlets` file that defines the whole application:

```ini,name=nginx-webserver.quadlets
# FileName=nginx
[Container]
ContainerName=nginx
Pod=nginx-webserver.pod
Image=docker.io/library/nginx:latest
Network=nginx-frontend.network
PublishPort=8080:80
Volume=nginx-static-html.volume:/usr/share/nginx/html:rw,Z

[Unit]
Description=Minimal NGINX webserver Quadlet

[Service]
Restart=on-failure

[Install]
WantedBy=multi-user.target
---

# FileName=nginx-webserver
[Pod]
PodName=nginx-webserver

[Unit]
Description=NGINX webserver
---

# FileName=nginx-frontend
[Network]
NetworkName=nginx-frontend
---

# FileName=nginx-static-html
[Volume]
VolumeName=nginx-static-html

[Unit]
Description=Static HTML files that are mounted into NGINX
---
```

> [!WARNING]
> The `.pod` suffix is mandatory for the `Pod=nginx-webserver.pod` definition for the container. It will fail to generate if you do not have it.


## Installing and starting a Quadlet

### Manual

'Installation' involves simply copying your Quadlet file(s) into the directory:

```
~/.config/containers/systemd/
```

```bash
cp nginx.container ~/.config/containers/systemd/
```

However, `systemd` can't read them directly. Instead, it has to turn those files (`.container`, `.network`, `.volume`, etc..) into generated `.service` files. To do this, run:

```bash
systemctl --user daemon-reload
```

Then, you have to directly `start` the `.service`. If you've wired multiple Quadlets together, then `start`ing the container is enough:

```bash
systemctl --user start nginx.service
```

You can list all the installed Quadlets with `podman quadlet list`:

```
[podrunner@argus]~% podman quadlet list
NAME                   UNIT NAME                    PATH ON DISK                                                      STATUS          APPLICATION
nginx.container        nginx.service                /home/podrunner/.config/containers/systemd/nginx.container        active/running  .nginx.container.app
```

If you're curious, you can see the generated `.service` file by running:

```bash
systemctl --user cat nginx.service
```

{% <detail title="Generated nginx.service:" default_open={false}> %}
```ini,name=/run/user/1001/systemd/generator/nginx.service
# /run/user/1001/systemd/generator/nginx.service
# Automatically generated by /usr/lib/systemd/user-generators/podman-user-generator
#
[X-Container]
ContainerName=nginx
Image=docker.io/library/nginx:latest
PublishPort=8080:80
Volume=%h/nginx-html:/usr/share/nginx/html:rw,Z

# Optionally add a description
[Unit]
Wants=podman-user-wait-network-online.service
After=podman-user-wait-network-online.service
Description=Minimal NGINX webserver Quadlet
SourcePath=/home/podrunner/.config/containers/systemd/nginx.container
RequiresMountsFor=%t/containers

[Service]
Restart=on-failure
Environment=PODMAN_SYSTEMD_UNIT=%n
KillMode=mixed
ExecStop=/usr/bin/podman rm -v -f -i nginx
ExecStopPost=-/usr/bin/podman rm -v -f -i nginx
Delegate=yes
Type=notify
NotifyAccess=all
SyslogIdentifier=%N
ExecStart=/usr/bin/podman run --name nginx --replace --rm --cgroups=split --sdnotify=conmon -d -v %h/nginx-html:/usr/share/nginx/html:rw,Z --publish 8080:80 docker.io/library/nginx:latest

[Install]
WantedBy=multi-user.target

# /usr/lib/systemd/user/service.d/10-timeout-abort.conf
# This file is part of the systemd package.
# See https://fedoraproject.org/wiki/Changes/Shorter_Shutdown_Timer.
#
# To facilitate debugging when a service fails to stop cleanly,
# TimeoutStopFailureMode=abort is set to "crash" services that fail to stop in
# the time allotted. This will cause the service to be terminated with SIGABRT
# and a coredump to be generated.
#
# To undo this configuration change, create a mask file:
#   sudo mkdir -p /etc/systemd/user/service.d
#   sudo ln -sv /dev/null /etc/systemd/user/service.d/10-timeout-abort.conf

[Service]
TimeoutStopFailureMode=abort
```
{% </detail> %}


### Automatic with `podman quadlet install`

I stumbled on another method [in the manpages](https://docs.podman.io/en/latest/markdown/podman-quadlet-install.1.html) that simplifies the first two steps above:

```bash
podman quadlet install nginx.container
```

This automatically makes a copy of your Quadlet file into `~/.config/containers/systemd/` and runs `systemctl --user daemon-reload` right after. Your Quadlet file(s) don't need to be in any special directory for this to work, and you can even point the `install` command at a directory that contains a bunch of them.

Then, you can start the service(s) (still manually):

```bash
systemctl --user start nginx.service
```

To install the `nginx-webserver.quadlets` [file above](@/posts/exploring-podman-part-2-quadlets.md#the-quadlets-file), run the following commands:

```bash
podman quadlet install nginx-webserver.quadlets
systemctl --user start nginx.service
```

> [!IMPORTANT]
> Despite our Pod configuration, the core of the Quadlet is the container, and it needs to be started directly. `systemd` handles wiring the rest of the components together. If you try to manage your deployment with `podman pod ...` commands, _it __will__ break_.

Additionally, since we created an empty Volume, we'll have to copy our `index.html` into it:

```bash
podman cp ~/nginx-html/index.html nginx:/usr/share/nginx/html/
```

This is what the generated `nginx.service` looks like with the `.quadlets` configuration:

{% <detail title="Generated nginx.service:" default_open={false}> %}
```ini,name=/run/user/1001/systemd/generator/nginx.service
# /run/user/1001/systemd/generator/nginx.service
# Automatically generated by /usr/lib/systemd/user-generators/podman-user-generator
#
# FileName=nginx
[X-Container]
ContainerName=nginx
Pod=nginx-webserver.pod
Image=docker.io/library/nginx:latest
Network=nginx-frontend.network
PublishPort=8080:80
Volume=nginx-static-html.volume:/usr/share/nginx/html:rw,Z

[Unit]
Wants=podman-user-wait-network-online.service
After=podman-user-wait-network-online.service
Description=Minimal NGINX webserver Quadlet
SourcePath=/home/podrunner/.config/containers/systemd/nginx.container
RequiresMountsFor=%t/containers
Requires=nginx-frontend-network.service
After=nginx-frontend-network.service
Requires=nginx-static-html-volume.service
After=nginx-static-html-volume.service
BindsTo=nginx-webserver-pod.service
After=nginx-webserver-pod.service

[Service]
Restart=on-failure
Environment=PODMAN_SYSTEMD_UNIT=%n
KillMode=mixed
ExecStop=/usr/bin/podman rm -v -f -i nginx
ExecStopPost=-/usr/bin/podman rm -v -f -i nginx
Delegate=yes
Type=notify
NotifyAccess=all
SyslogIdentifier=%N
ExecStart=/usr/bin/podman run --name nginx --replace --rm --cgroups=split --network nginx-frontend --sdnotify=conmon -d -v nginx-static-html:/usr/share/nginx/html:rw,Z --publish 8080:80 --pod nginx-webserver docker.io/library/nginx:latest

[Install]
WantedBy=multi-user.target

# /usr/lib/systemd/user/service.d/10-timeout-abort.conf
# This file is part of the systemd package.
# See https://fedoraproject.org/wiki/Changes/Shorter_Shutdown_Timer.
#
# To facilitate debugging when a service fails to stop cleanly,
# TimeoutStopFailureMode=abort is set to "crash" services that fail to stop in
# the time allotted. This will cause the service to be terminated with SIGABRT
# and a coredump to be generated.
#
# To undo this configuration change, create a mask file:
#   sudo mkdir -p /etc/systemd/user/service.d
#   sudo ln -sv /dev/null /etc/systemd/user/service.d/10-timeout-abort.conf

[Service]
TimeoutStopFailureMode=abort
```
{% </detail> %}


## Visual Diagram

There's a lot of moving components here, and I understand things better when they are visual. Here's a diagram that makes the process more visually clear:

![podman-quadlets-workflow](/assets/exploring-podman-part-2-quadlets/podman-quadlets-workflow.png)

> [!TIP]
> Technically, you don't manually place a `*.quadlets` file in the install directory. The `podman quadlet install` command turns all the definitions inside the file into actual Quadlet files, and then places them in the install directory.


## Name Generation

You may have noticed that I've configured all my Quadlets with names that are identical to their filenames. This comes down to a matter of personal preference, and has to do with how `systemd` autogenerates the Quadlet resource names.

Podman does not use the name of your Quadlet file as the actual name of the resource (container, network, pod, volume, etc...) like it does with the generated Service. Instead, it prepends the `systemd-` prefix to that filename. This is confusing to manage, so I set the `<...>Name=` value to make them all align:

![quadlet-naming](/assets/exploring-podman-part-2-quadlets/quadlet-naming.png)


## Updating a Quadlet

While you can diligently overwrite the Quadlet files and `daemon-reload` every time, I run:

```bash
podman quadlet install --replace nginx.container
```

Then, if there is **no Pod configured**, I can run:

```bash
systemctl --user restart nginx.service
```

If there is a Pod, you will **have** to manually `stop` and then `start` the container:

```bash
podman quadlet install --replace nginx-webserver.quadlets
systemctl --user stop nginx.service
systemctl --user start nginx.service
```

It is important to note that Networks don't always pick up changes. For example, only DNS modifications can be updated for a Network, otherwise, you have to delete and recreate the Network for any other change to apply (refer to the [`podman-network-update(1)` manpage](https://docs.podman.io/en/latest/markdown/podman-network-update.1.html#description)).


## Deleting Quadlets

Deleting or 'uninstalling' a Quadlet is tricky if you get the order wrong.

1. First, get the list of Quadlet **services** and stop them with `systemctl --user stop`:

```bash
podman quadlet list --filter name=nginx*
```

Result:
```
NAME                      UNIT NAME                         PATH ON DISK                                                         STATUS          APPLICATION
nginx-frontend.network    nginx-frontend-network.service    /home/podrunner/.config/containers/systemd/nginx-frontend.network    active/exited   .nginx-webserver.app
nginx-static-html.volume  nginx-static-html-volume.service  /home/podrunner/.config/containers/systemd/nginx-static-html.volume  active/exited   .nginx-webserver.app
nginx-webserver.pod       nginx-webserver-pod.service       /home/podrunner/.config/containers/systemd/nginx-webserver.pod       active/running  .nginx-webserver.app
nginx.container           nginx.service                     /home/podrunner/.config/containers/systemd/nginx.container           active/running  .nginx-webserver.app
```

(Note that these are the `.service` files):

```bash
systemctl --user stop nginx-frontend-network.service nginx-static-html-volume.service nginx-webserver-pod.service nginx.service 
```

2. Remove/Delete any Networks or Volumes, since they do not automatically clean up:

```bash
podman network rm nginx-frontend
podman volume rm nginx-static-html
```

3. Finally, you can actually delete the Quadlets (note that this uses the Quadlet file name):

```bash
podman quadlet rm nginx.container
```

Annoyingly, you can't specify the `.quadlets` file to remove everything in it. In this case, since everything is wired up to the Container, I can specify only its name and Podman will clean up everything else. However, I would not rely on this & would make sure to `rm` all the Quadlets by name.


## Reflections

Despite having fairly extensive knowledge of not only Linux systems, `systemd`, Docker, and container/cluster concepts in general, Podman Quadlets still posed a challenge for me. Very careful setup is required, and even taking a week to carefully investigate a vast swath of manpages was still not enough to get this minimal NGINX configuration working on the first try.

After all the effort of setting up a correct `.quadlets` definition, Podman was still extremely brittle and failed to start up without extensive investigation. I blew hours figuring out all the different footguns, some as small as not including the `.pod` suffix to the Pod name configuration for the container (which is not a problem for any other Quadlet name). You cannot `systemctl --user restart` containers without the Pod breaking. Podman Pods will automatically create a `<pod name>-infra` container, and it doesn't always stop when the rest of the Quadlets are removed. Quadlets exist in this strange realm where they are almost `systemd`-native but not quite.

In contrast, Docker is clearly plug-and-play, even with Compose.

I could not have got this far, this quickly, without an AI LLM. I have started leaning on one heavily to 'rubber duck' or reason with different ideas and assumptions I had, and it was invaluable for resolving problems that could have taken days otherwise. Podman in particular was an excellent case, given how challenging it is to find any useful relevant information online.

That being said, this entire post was still hand-written and painfully tested.


#### _Addendum:_

_To leave this on a more positive note, it would be much nicer if Podman was a transparent YAML-to-`systemd`-translator, leaving Quadlets as a behind-the-scenes implementation detail and resulting in a much better user experience._

_I haven't dug into `podman-compose` or the `.kube` Quadlet yet, but I'm aware that the former has been a work-in-progress for over half a decade, and the second feels like it may be overkill/unrelated._


## Aliases

There's a lot of different commands, with different flags and syntaxes, that are required for basic maintenance of Quadlets. I've put together a few simple aliases below that I've found helpful:

```bash
# Start, stop and get the status of unit(s):
alias q.start='systemctl --user start'
alias q.stop='systemctl --user stop'
alias q.restart='systemctl --user restart' # Do not use if a Pod is defined
alias q.status='systemctl --user status'
# Usage:
# $ q.start nginx.service nginx-static-html-volume.service
# $ q.status nginx.service

# List all the installed Quadlets:
alias q.list="podman quadlet list --format {% raw %}'{{.Status}}\t - {{.Name}} -> {{.UnitName}}'"{% endraw %}
# Usage:
# $ q.list
# $ q.list --filter name=nginx*

# Get the logs of a Quadlet:
alias q.logs='journalctl --quiet --pager-end --user-unit'
# Usage:
# $ q.logs nginx.service
# $ q.logs nginx.service -f
# $ q.logs nginx.service --follow

# Install, overwrite, and uninstall Quadlets
alias q.install='podman quadlet install'
alias q.overwrite='podman quadlet install --replace'
alias q.uninstall='podman quadlet rm'
# Usage:
# q.install nginx.container
# q.overwrite nginx.quadlets
# q.uninstall nginx.container
```

(Tab formatting appears to be broken for the `podman quadlet list` command):

```
[podrunner@argus]~% q.list --filter name=nginx*
STATUS   - NAME -> UNIT NAME
active/exited  - nginx-frontend.network -> nginx-frontend-network.service
active/exited  - nginx-static-html.volume -> nginx-static-html-volume.service
active/running   - nginx-webserver.pod -> nginx-webserver-pod.service
active/running   - nginx.container -> nginx.service
```

---

## Resources

Official documentation for Quadlets is sparse, disjointed and inconsistent. There are no clear online resources like for [Docker Compose](https://docs.docker.com/reference/compose-file/) - instead, your best bet are the online HTML renders of the manpages (eg., [`podman-systemd.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)).

Even my local system (latest up-to-date Fedora 44 installation) doesn't have all of them; the sub-Quadlet manpages are missing, and my specific version of Podman (v5.8.9) [doesn't even have a functional online reference](https://docs.podman.io/en/v5.8.9/markdown/podman-systemd.unit.5.html).

Here are a few manpages I relied on:

- Main Quadlets page: [`podman-systemd.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
- Container Quadlets: [`podman-container.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-container.unit.5.html)
- Network Quadlets: [`podman-network.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-network.unit.5.html)
- Pod Quadlets: [`podman-pod.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-pod.unit.5.html)
- Volume Quadlets: [`podman-volume.unit(5)`](https://docs.podman.io/en/latest/markdown/podman-volume.unit.5.html)
- Podman Quadlet install: [`podman-quadlet-install(1)`](https://docs.podman.io/en/latest/markdown/podman-quadlet-install.1.html)
- Podman `container create`: [`podman-create(1)`](https://docs.podman.io/en/latest/markdown/podman-create.1.html)
- Podman `network create`: [`podman-network-create(1)`](https://docs.podman.io/en/latest/markdown/podman-network-create.1.html)
- Podman `pod create`: [`podman-pod-create(1)`](https://docs.podman.io/en/latest/markdown/podman-pod-create.1.html)
- Podman `volume create`: [`podman-volume-create(1)`](https://docs.podman.io/en/latest/markdown/podman-volume-create.1.html)
- [`systemd` `Restart=` directive](https://dashdash.io/5/systemd.service#Restart=)
- [`systemd` `Install=` directive](https://dashdash.io/5/systemd.unit#install-section-options)
- [`systemd` Specifiers like `%h`](https://dashdash.io/5/systemd.unit#specifiers)

(_Another Note: Even using the search box on the official docs manpage is frustrating. As of this post, an explicit search for `podman-network-create` lists the manpage [as the 28th result](https://docs.podman.io/en/latest/search.html?q=podman-network-create), below even pages like `podman-pod-create`_)
