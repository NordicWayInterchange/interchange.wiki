The first federated version of the Nordic Way interchange node is run in a Google Kubernetes Cluster. 

### Docker
Before the node is deployed to the cluster, each component of the node is built as a docker image and pushed to the Google Container Registry.  All images are tagged with fed_latest tag.

### Helm
When the docker images have been pushed to the Google Container Registry, we can create the deployment using Helm. The Helm deployment consists of two elements, the charts and the values. The charts specifies how to run the pods/deployments/services. Some values from the charts have been replaces with parameters. These parameters are defined in the values-file for easier configuration. Currently, in order to use the Helm charts to create a new release, a values-file for the release must be present as not all of the paramters have default values. The existing default values are specified in a chart in the github repository, but these can be overwritten by the custom values chart. 

The values file specifies values such as image tags, environment variables and ssl-configuration.  All Helm charts can be found in the Nordic Way github repository.

### Creating a deployment
A deployment is created to a namespace federation using the following command


```bash
$ helm upgrade --install --namespace federation federated ../interchange/helm/interchange -f values-federated-interchange-test.yml
```

`--namespace federation`	which namespace to deploy to

`federated` the name of the release

`../interchange/helm/interchange`	the path to the helm charts

`-f values-federated-interchange-test.yml`	the path to the values-file to use together with the chart. 


### The Kubernetes architecture 
The deployment using Helm creates the following deployments, services and pods: 



```bash
$ helm status federated                                                                                                                 
LAST DEPLOYED: Thu Jul 11 10:39:58 2019
NAMESPACE: federation
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME               DATA  AGE
federated-haproxy  1     68s
federated-qpid     3     68s

==> v1/Service
NAME                        TYPE          CLUSTER-IP     EXTERNAL-IP    PORT(S)                                      AGE
federated-database          ClusterIP     10.39.246.108  <none>         5432/TCP                                     68s
federated-haproxy           LoadBalancer  10.39.250.84   xx.xxx.xx.xxx  5671:32115/TCP,8080:30642/TCP,443:30598/TCP  67s
federated-postgis           ClusterIP     10.39.248.217  <none>         5432/TCP                                     67s
federated-qpid-secure       ClusterIP     10.39.244.47   <none>         5671/TCP,8080/TCP                            67s
federated-qpid              ClusterIP     10.39.245.90   <none>         5672/TCP                                     67s
federated-neighbour-server  ClusterIP     10.39.253.252  <none>         443/TCP                                      67s

==> v1/Deployment
NAME                            DESIRED  CURRENT  UP-TO-DATE  AVAILABLE  AGE
federated-database              1        1        1           1          67s
federated-neighbour-discoverer  1        1        1           1          67s
federated-haproxy               1        1        1           1          67s
federated-interchange           1        1        1           1          67s
federated-message-forwarder     1        1        1           1          67s
federated-postgis               1        1        1           1          67s
federated-qpid                  1        1        1           1          67s
federated-routing-configurer    1        1        1           1          67s
federated-neighbour-server      1        1        1           1          67s

==> v1/Pod(related)
NAME                                            READY  STATUS   RESTARTS  AGE
federated-database-5f8c6c448-9j6pj              1/1    Running  0         67s
federated-neighbour-discoverer-8789bff9b-9cvcz  1/1    Running  0         67s
federated-haproxy-55977bbd99-zwcc2              1/1    Running  0         67s
federated-interchange-86f88d65d-wmjnm           1/1    Running  0         67s
federated-message-forwarder-657578655-h8kwk     1/1    Running  0         67s
federated-postgis-746d8fffb9-6c7s5              1/1    Running  0         67s
federated-qpid-6844846969-vp6zh                 1/1    Running  0         67s
federated-routing-configurer-fd96b4cdf-zjkc5    1/1    Running  0         67s
federated-neighbour-server-86dd7668b-p74pd      1/1    Running  0         66s
```

The node exposes three ports to the public internet: 443, 5671 and 8080(to be removed). Data arriving on port 5671 and 8080 is for Qpid and data arriving on 443 is for the neighbour server.

A load balancing service(`federated-haproxy`) receives the incoming data on these ports. The service gives the incoming data to the pod running haproxy as a reverse proxy, which routes the data to the `federated-neighbour-server` and `federated-qpid-secure` services. The routing rules for the data is defined in the haproxy config file, haproxy.cfg, which is given to the `federated-haproxy` deployment through the  `federated-haproxy` configmap. In order to not terminate SSL at the load balancer, the SSL traffic is routed to the pods over TCP, whereas the traffic to port 8080 is routed over http. This port is temporarily exposed for easy testing, but will be removed.

For now, there is only one replica of each pod. 


![Nordic Way Kubernetes architecture](https://github.com/NordicWayInterchange/interchange/blob/federation-master/diagrams/Nordic%20Way%20kubernetes%20cluster%20architecture%20(1).png)