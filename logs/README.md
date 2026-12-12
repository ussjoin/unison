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


## How to configure a new host to send data and be a local relay:

```bash
sudo apt install -y syslog-ng

sudo mv /etc/syslog-ng/syslog-ng.conf /etc/syslog-ng/syslog-ng.conf.bak
sudo vim /etc/syslog-ng/syslog-ng.conf

### Paste in:
@version: 4.2
@include "scl.conf"

source s_internal {
    internal();
};
source s_system {
    system();
};
source s_network {
    # 514, both TCP and UDP, for RFC-3164 (BSD-syslog) formatted traffic
    # 601 TCP, for RFC-5424 (IETF-syslog) formatted traffic
    # 6514 TCP, for TLS-encrypted traffic
    default-network-drivers();
};
destination d_ewmm {
    syslog-ng(server("logs.hippo-acoustic.ts.net"));
};
log { source(s_internal); source(s_system); source(s_network); destination(d_ewmm); };
log {source(s_internal); destination{ stdout(); }; };
###

sudo systemctl enable syslog-ng
sudo systemctl restart syslog-ng
```

## How to configure a Mikrotik to send data:

```
/system logging action
set 3 cef-event-delimiter="" remote=192.168.86.100 remote-log-format=cef remote-protocol=tcp src-address=CHANGEMETOTHEIPADDRESSOFTHISROUTER
/system logging
set 0 action=remote prefix=:Info
set 1 action=remote prefix=:Error
set 2 action=remote prefix=:Warning
set 3 action=remote prefix=:Critical
add action=remote disabled=no prefix=:Firewall topics=firewall
add action=remote disabled=no prefix=:Account topics=account
add action=remote disabled=no prefix=:Caps topics=caps
add action=remote disabled=no prefix=:Wireless topics=wireless
```
