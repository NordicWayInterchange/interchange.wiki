### Introduction

In order to deploy the Interchange Node to the cloud, making it available for testing and use, we used Helm and Kubernetes with Google Cloud.

As of August 2019, we have two nodes running in the cloud. One node runs the basic interface and was an important milestone on the way to developing the federated interchange. The second node runs the advanced interface, and is ready for testing in a federated interchange network. There is still some work left to do on this node, especially when it comes to dynamically updating the network as capabilities and subscriptions change, but the basic functionality is already present. 

Both nodes have their components running in containers, managed by Kubernetes. We have used Helm to manage the Kubernetes deployment.

:heavy_exclamation_mark: _In order for a federated interchange node to perform a subscription request with another node in the interchange network, it needs to have some Service Providers with subscriptions defined in the database. We are currently (August 2019) working on a REST api for the Service Providers where they can add or remove subscriptions and capabilities, that will automatically update the database and trigger capability posts and new subscription requests. Until this is finished, the Service Providers in the database must be added manually. For the system test we did using docker containers, we containerized the module `test-data-helpers` to fill the databases before the node started. See the docker compose file `systemtest.yml` for an example of this._

:heavy_exclamation_mark: We are also working on setting up a public container registry for already built versions of the Nordic Way component images. As a part of a CI pipeline, images that passes some sort of system test would be uploaded here. The Helm charts depend on built images from a container registry.


### Helm Charts and Templates
Helm uses Charts to pack all the Kubernetes components for an application to deploy, run and scale. This is also where the configuration of the application can be updated and maintained. 

The Kubernetes components that make up the application are created by Helm using templates and a values-file. In the file `values.yml` located under `/helm/interchange` we have defined some default values. 
These values are inserted into the templates by Helm when we create a deployment.  To override these default values, we supply an external values-file when we create the deployment with Helm. An example of this will follow.

The following templates configure the basic Interchange node:
```bash
helm/interchange
├── Chart.yaml
├── templates
│   ├── ixnapp-deployment.yml
│   ├── postgis-deployment.yml
│   ├── postgis-svc.yml
│   ├── qpid-config.yml
│   ├── qpid-deployment.yml
│   ├── qpid-pvc.yml
│   └── qpid-svc.yml
└── values.yaml
```

The following templates configure the federated Interchange node: 
```bash
helm/interchange
├── Chart.yaml
├── templates
│   ├── database-deployment.yml
│   ├── database-svc.yml
│   ├── discoverer-deployment.yml
│   ├── haproxy-config.yml
│   ├── haproxy-deployment.yml
│   ├── haproxy-service.yml
│   ├── ixnapp-deployment.yml
│   ├── message-forwarder-deployment.yml
│   ├── postgis-deployment.yml
│   ├── postgis-svc.yml
│   ├── qpid-config.yml
│   ├── qpid-deployment.yml
│   ├── qpid-pvc.yml
│   ├── qpid-svc.yml
│   ├── routing-configurer-deployment.yml
│   ├── server-deployment.yml
│   └── server-svc.yml
└── values.yaml
```

The Helm templates are as parameterized as possible. The variable name refers to the YAML structure in the values-file. 

For example, the variable `{{ .Values.self.control_channel_port }}` would be filled with the value located at
```yaml
self:
  control_channel_port: 443
```
in this case the number `443`. 

# The Basic Interchange Node
### The Basic Values file
This is an example of the values file used for the basic Interchange Node.

`basic-values.yaml`:
```yaml
external_name: interchange.nordic-way.io
qpid:
  image:
    tag: 875bef0
  expose_amqps: true
  tls_secret_name: qpid
  users:                         # Example users and queues. Defines some queues and users 
  - name: king_harald            # that are configured with qpid from start.
    binding: "where1='NO'"
  - name: king_gustaf
    binding: "where1='SE'"
  additional_queues:
  - name: no_conditions
    binding: "where1='NO' AND what='Conditions'"
    user: king_harald
  - name: se_conditions
    binding: "where1='SE' AND what='Conditions'"
    user: king_gustaf
postgis:
  image:
    tag: c424ff6
interchange:
  image:
    tag: c424ff6
```

### Basic Kubernetes Architecture 
Using the values to deploy the Interchange Node gives a node with the following Kubernetes architecture.
```bash
LAST DEPLOYED: Fri Jan 18 11:30:19 2019
NAMESPACE: prod
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME           DATA  AGE
ixn-prod-qpid  3     204d

==> v1/Service
NAME                  TYPE          CLUSTER-IP     EXTERNAL-IP     PORT(S)         AGE
ixn-prod-postgis      ClusterIP     10.39.249.18   <none>          5432/TCP        204d
ixn-prod-qpid-secure  LoadBalancer  10.39.242.45   xx.xxx.xxx.xxx  5671:30446/TCP  204d
ixn-prod-qpid         ClusterIP     10.39.240.178  <none>          5672/TCP        204d

==> v1/Deployment
NAME                  DESIRED  CURRENT  UP-TO-DATE  AVAILABLE  AGE
ixn-prod-interchange  1        1        1           1          204d
ixn-prod-postgis      1        1        1           1          204d
ixn-prod-qpid         1        1        1           1          204d

==> v1/Pod(related)
NAME                                   READY  STATUS   RESTARTS  AGE
ixn-prod-interchange-5965554bd8-lhv7g  1/1    Running  0         204d
ixn-prod-postgis-6585898569-mgnrk      1/1    Running  0         204d
ixn-prod-qpid-86d55779cb-pfbdm         1/1    Running  0         203d
```

# The Federated Interchange Node

### The Advanced Values file
This is an example of the values file use for the federated Interchange Node.

`federated-values.yaml`:
```yaml
external_name: local.itsinterchange.eu
self:
  domain_name: itsinterchange.eu
  tls_secret_name: qpid
  control_channel_port: 443
  secure_message_channel_port: 5671
  message_channel_port: 5672
  key_store: local.itsinterchange.eu.p12
  key_store_password: secret
  trust_store: truststore.jks
  trust_store_password: secret
  key_password: secret
  secret_mount_path: /jks/keys/
qpid:
  image:
    repository: nordic_way_container_registry/qpid    # We are working on a public registry for the NW images.
    tag: fed_latest
  expose_amqps: true
  tls_secret_name: qpid
  gui_port: 8080
  server_private_key_file: local.itsinterchange.eu.key
  server_certificate_file: local.itsinterchange.eu.crt
  ca_certificate_file: ca.itsinterchange.eu.crt
  interchange_password: secret
  admin_password: secret
  users:                                         # Starting Qpid with some persistent queues and users already
  - name: king_harald                            # set up. This will be removed when the Service Provider
    binding: "where='NO'"                        # onboarding functionality is finished.
    uuid: E0A2484E-24A7-451D-9834-DD7B7D7014CA
  - name: king_gustaf
    binding: "where='SE'"
    uuid: A708D173-BD73-4FEC-BD50-275A7E3AC796
  additional_queues:
  - name: no_conditions
    binding: "where='NO' AND what='Conditions'"
    user: king_harald
    uuid: B4A4DBEB-C303-41D3-8AE2-BA3DE3771D38
  - name: se_conditions
    binding: "where='SE' AND what='Conditions'"
    user: king_gustaf
    uuid: E03707C4-78CD-40BC-94CC-F8576ECCC671
postgis:
  image:
    repository: nordic_way_container_registry/postgis
    tag: c424ff6
interchange:
  image:
    repository: nordic_way_container_registry/interchangenode
    tag: fed_latest
neighbour_discoverer:
  image:
    repository: nordic_way_container_registry/neighbour-discoverer
    tag: 96d1c32
database:
  image:
    repository: postgres
    tag: 9.6
  postgres_user: federation
  postgres_password: federation
  postgres_db: federation
message_forwarder:
  image:
    repository: nordic_way_container_registry/message-forwarder
    tag: 96d1c32
  key_store_type: PKCS12
  trust_store_type: JKS
neighbour_server:
  image:
    repository: nordic_way_container_registry/neighbour-server
    tag: 96d1c32
routing_configurer:
  image:
    repository: nordic_way_container_registry/routing-configurer
    tag: 96d1c32
```

### The Federated Kubernetes Architecture 
The deployment with the advanced values file creates the following deployments, services and pods: 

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

The Interchange Node exposes three ports to the public internet: 443, 5671 and 8080(to be removed). Data arriving on port 5671 and 8080 is for Qpid and data arriving on 443 is for the `neighbour server` component.

A load balancing service(`federated-haproxy`) receives the incoming data on these ports. The service gives the incoming data to the pod running haproxy as a reverse proxy, which routes the data to the `federated-neighbour-server` and `federated-qpid-secure` services. The routing rules for the data is defined in the haproxy config file, haproxy.cfg, which is given to the `federated-haproxy` deployment through the  `federated-haproxy` configmap. In order to not terminate SSL at the load balancer, the SSL traffic is routed to the pods over TCP, whereas the traffic to port 8080 is routed over http. This port is temporarily exposed for easy testing, but will be removed.

For now, there is only one replica of each pod. 


![Nordic Way Kubernetes architecture](https://github.com/NordicWayInterchange/interchange/blob/federation-master/diagrams/Nordic%20Way%20kubernetes%20cluster%20architecture%20(1).png)

# Deploying the Interchange Node 

The deployment of the basic and federated Interchange Node follow the same procedure, the only difference being which Helm templates and which values file is uses. 

:small_blue_diamond: To deploy the basic interchange, use the Helm charts on the branch `master` under `helm/interchange/` with the [basic values file](#the-basic-values-file) as described above.

:small_blue_diamond: To deploy the federated interchange, use the Helm charts on the branch `federation-master` under `helm/interchange` with the [advanced values file](#the-advanced-values-file) as described above.


### Procedure 

1. If this is the first release, the first step is to generate the keys and certificates the Node will use. Use the file `systemtest-keys.yml` to create some certificates and keys for testing. 
```bash
$ docker-compose -f systemtest-keys.yml up --build
```
This is a temporary way of generating certificates to test the Node. To configure the certificates and keys, edit `systemtest-keys.yml`. In the future, the user certificates will be generated by Certificate Signing Requests(CSR). 

2. We  must now create the namespace in the Kubernetes cluster we will deploy the Node to. If the namespace you wish to use already exists, you can skip this step. If not, create the namespace using: 
```bash
$ kubectl create ns <namespace name>
``` 

3. In order to supply the components that communicate on the network with certificates and keys, we create a Kubernetes secret with the keys and certificates that the components can use. The secrets are created on a namespace level and need to be created before the deployment, or else the components will not be able to access the certificates and keys. 
```bash
$ kubectl -n <namespace name> create secret generic --from-file=<path/to/server/certificate/and/key/> <name of secret>
```

4. We are now ready to create our deployment. Using `helm upgrade` we can create or update a release:

```
helm upgrade \                          # perform an upgrade
    --install \                         # install if not already installed
    --namespace <namespace> \           # which k8s namespace the release deploys to
    <release name> \                    # name of the release
    /interchange/helm/interchange \     # the Helm chart directory
    --values <values file>              # path to the value overrides file
```

for example, to install a Node in the namespace `dev` with release name `ixn-dev` and values `values-ixn-dev.yml`: 
```bash
$ helm upgrade --install --namespace dev ixn-dev /interchange/helm/interchange --values values-ixn-dev.yml
```

5. To list the releases deployed to a cluster, use: 
```bash
$ helm list
```

6. Check the status of your release by running: 
```bash
$ helm status <release name>
```

7. Access the logs of individual pods using `kubectl`:
```bash
helm -n <namespace name> logs <pod name>
```

8. Get Kubernetes information about the different components(useful for debugging when a pod dies or something goes wrong):
```bash
kubectl -n <namespace name> describe <component type> <component name>
``` 

## Debugging the Helm templates
Since the Helm templates use a lot of variables, it can be useful to check which values the variables will be filled with when a certain values-file is used. To see what the Helm charts would look like with the values inserted, use:
```bash
$ helm template /helm/interchange --values <values file> --debug
```

***

## Sources

[Helm - The Chart Template Developer's Guide](https://helm.sh/docs/chart_template_guide/)

[A 6 Minute Introduction To Helm](https://medium.com/prodopsio/a-6-minute-introduction-to-helm-ab5949bf425)

