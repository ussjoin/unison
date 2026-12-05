# Log Server

## Purpose

To increase shareholder value by doing stuff.

## How to configure a new host to send data to this:

```bash
sudo apt install -y syslog-ng
sudo mv /etc/syslog-ng/syslog-ng.conf /etc/syslog-ng/syslog-ng.conf.bak
sudo vim /etc/syslog-ng/syslog-ng.conf

### Paste in:
@version: 4.2
@include "scl.conf"
source s_src {
    internal();
    system();
};
destination d_ewmm {
    syslog-ng(server("logs.hippo-acoustic.ts.net"));
};
log { source(s_src); destination(d_ewmm); };
###

sudo systemctl enable syslog-ng
sudo systemctl restart syslog-ng
```

## How to configure a host to send its Docker logs (with useful metadata):

```bash
sudo vim /etc/docker/daemon.json
### Paste in:
{
  "log-driver": "journald",
  "log-opts": {
    "tag": "ImageName:{{.ImageName}}|ContainerName:{{.Name}}|ImageID:{{.ImageID}}|ContainerID:{{.ID}}"
  } 
}
###

sudo vim /lib/systemd/system/docker.service
### Check for a --log-opt tag bit, drop entirely if present

sudo vim /etc/systemd/system/multi-user.target.wants/docker.service
### Check for a --log-opt tag bit, drop entirely if present

sudo systemctl daemon-reload
# Shut down all running containers (otherwise it won't pick up the syslogd configuration strings EVEN IF YOU RESTART DOCKER; it has to be a container spawned from its image *after* Docker is restarted), then:
sudo systemctl restart docker
# Then bring back all running containers
```
