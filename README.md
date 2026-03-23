# Docker Swarm: Control Replica Placement Across Desired Worker Nodes

If you're using Docker Swarm, you may notice that **multiple replicas of a service are scheduled on the same node**, even when other worker nodes are available.

This becomes a problem when:
- Services are CPU or memory intensive
- You need high availability across nodes
- You want **precise control over where replicas run**

In this guide, we’ll cover:
- Why Docker Swarm schedules replicas this way
- How to distribute replicas evenly
- How to place replicas on **specific desired nodes**
- A real-world workaround using node availability (for emergency cases)

---

##  Why Docker Swarm Places Multiple Replicas on One Node

Docker Swarm uses a built-in scheduler that considers:
- Available CPU and memory
- Node availability
- Placement constraints (if defined)

If no rules are specified, Swarm may place multiple replicas on the same node if it considers it optimal.


## My current cluster setup
I have 3 manager nodes and 4 worker nodes. Please see the node lists
```bash
[root@dockerdev-manager01 ~]# docker node ls
ID                            HOSTNAME                            STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
obk3n3x8wpw7y7g57aqod34ec *   dockerdev-manager01.net.example.com   Ready     Active         Reachable        29.3.0
uhzj0r4q2su00t854vrxdd4nc     dockerdev-manager02.net.example.com   Ready     Active         Reachable        29.3.0
lreyzb1woprepnjj4n59tmg5v     dockerdev-manager03.net.example.com   Ready     Active         Leader           29.3.0
mpdcaebojtidn8ift3abguzex     dockerdev-worker01.net.example.com    Ready     Active                          29.3.0
1903h79g4yfubn71o2ycsgt4i     dockerdev-worker02.net.example.com    Ready     Active                          29.3.0
ra6vnwwv2x1v0dwg43ktieulu     dockerdev-worker03.net.example.com    Ready     Active                          29.3.0
rmmu2y5ixs6rr4ie7xkaltatm     dockerdev-worker04.net.example.com    Ready     Active                          29.3.0
```

Let's say if we have mutliple stacks and one of the service's replica is resource intensive and you need to place it in each worker node then you can use an option `--replicas-max-per-node 1`.

If already the stack/service is in production and you need to minimize the downtime one option is to pause and rescale the worker nodes. For example I have a service named `test-nginx` service which have labels set to woker01,02 and 03. But due to docker node ranking system it is place on these random worker node like below. 

```bash
# For example I have an service nginx
[root@dockerdev-manager01 ~]# docker service ps test-nginx
ID             NAME           IMAGE          NODE                               DESIRED STATE   CURRENT STATE           ERROR     PORTS
4iqadvbd5q8q   test-nginx.1   nginx:alpine   dockerdev-worker01.net.example.com   Running         Running 9 seconds ago
8pv5hkic6vsw   test-nginx.2   nginx:alpine   dockerdev-worker01.net.example.com   Running         Running 9 seconds ago
4vb3wale5huu   test-nginx.3   nginx:alpine   dockerdev-worker02.net.example.com   Running         Running 9 seconds ago
# Scale the service back to one, This way it's placed on worker01
docker service update test-nginx --replicas=1
# Pause the worker01 and worker03, so that docker will place it in worker02
docker node update dockerdev-worker01.net.example.com --availability pause
docker node update dockerdev-worker03.net.example.com --availability pause
# Docker node output
[root@dockerdev-manager01 ~]# docker node ls
ID                            HOSTNAME                            STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
obk3n3x8wpw7y7g57aqod34ec *   dockerdev-manager01.net.example.com   Ready     Active         Reachable        29.3.0
uhzj0r4q2su00t854vrxdd4nc     dockerdev-manager02.net.example.com   Ready     Active         Reachable        29.3.0
lreyzb1woprepnjj4n59tmg5v     dockerdev-manager03.net.example.com   Ready     Active         Leader           29.3.0
mpdcaebojtidn8ift3abguzex     dockerdev-worker01.net.example.com    Ready     Pause                           29.3.0
1903h79g4yfubn71o2ycsgt4i     dockerdev-worker02.net.example.com    Ready     Active                          29.3.0
ra6vnwwv2x1v0dwg43ktieulu     dockerdev-worker03.net.example.com    Ready     Pause                           29.3.0
rmmu2y5ixs6rr4ie7xkaltatm     dockerdev-worker04.net.example.com    Ready     Active                          29.3.0
# Rescale the service to 2 so that it will be placed in 2nd worker node
docker service update test-nginx --replicas=2
# Now pause workernode02 and activate workernode3 to place the replica in it
[root@dockerdev-manager01 ~]# docker node ls
ID                            HOSTNAME                            STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
obk3n3x8wpw7y7g57aqod34ec *   dockerdev-manager01.net.example.com   Ready     Active         Reachable        29.3.0
uhzj0r4q2su00t854vrxdd4nc     dockerdev-manager02.net.example.com   Ready     Active         Reachable        29.3.0
lreyzb1woprepnjj4n59tmg5v     dockerdev-manager03.net.example.com   Ready     Active         Leader           29.3.0
mpdcaebojtidn8ift3abguzex     dockerdev-worker01.net.example.com    Ready     Pause                           29.3.0
1903h79g4yfubn71o2ycsgt4i     dockerdev-worker02.net.example.com    Ready     Active                          29.3.0
ra6vnwwv2x1v0dwg43ktieulu     dockerdev-worker03.net.example.com    Ready     Pause                           29.3.0
rmmu2y5ixs6rr4ie7xkaltatm     dockerdev-worker04.net.example.com    Ready     Active                          29.3.0

docker node update dockerdev-worker02.net.example.com --availability pause
docker node update dockerdev-worker03.net.example.com --availability active
docker service update test-nginx --replicas=3
[root@dockerdev-manager01 ~]# docker service ps test-nginx
ID             NAME           IMAGE          NODE                               DESIRED STATE   CURRENT STATE            ERROR     PORTS
4iqadvbd5q8q   test-nginx.1   nginx:alpine   dockerdev-worker02.net.example.com   Running         Running 23 minutes ago
qk99de5ja3x5   test-nginx.2   nginx:alpine   dockerdev-worker02.net.example.com   Running         Running 4 minutes ago
ticjm4bo7fth   test-nginx.3   nginx:alpine   dockerdev-worker03.net.example.com   Running         Running 30 seconds ago

## Make worker nodes active
docker node update dockerdev-worker01.net.example.com --availability active
docker node update dockerdev-worker02.net.example.com --availability active
```

By pause and scaling method we can place replica on our desired nodes, like all 3 replica in one node, or 2 in one worker node etc, this way we can bypass the docker scheduler ranking system. However, this is not highly recommended, it can be used on emergency cases.

