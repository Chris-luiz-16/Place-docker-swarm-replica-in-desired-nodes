# Place docker swarm replica in desired worker nodes
We come accross situation where at times docker service replicas are not placed in desired worker nodes. Today, we will find a solution for this

# My current cluster
I have 3 manager nodes and 4 worker nodes. Please see the node lists
```bash
[root@dockerdev-manager01 ~]# docker node ls
ID                            HOSTNAME                            STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
obk3n3x8wpw7y7g57aqod34ec *   dockerdev-manager01.net.tible.com   Ready     Active         Reachable        29.3.0
uhzj0r4q2su00t854vrxdd4nc     dockerdev-manager02.net.tible.com   Ready     Active         Reachable        29.3.0
lreyzb1woprepnjj4n59tmg5v     dockerdev-manager03.net.tible.com   Ready     Active         Leader           29.3.0
mpdcaebojtidn8ift3abguzex     dockerdev-worker01.net.tible.com    Ready     Active                          29.3.0
1903h79g4yfubn71o2ycsgt4i     dockerdev-worker02.net.tible.com    Ready     Active                          29.3.0
ra6vnwwv2x1v0dwg43ktieulu     dockerdev-worker03.net.tible.com    Ready     Active                          29.3.0
rmmu2y5ixs6rr4ie7xkaltatm     dockerdev-worker04.net.tible.com    Ready     Active                          29.3.0
```
