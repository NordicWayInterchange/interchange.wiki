### Introduction

In order to deploy the Interchange Node to the cloud, making it available for testing and use, we used Helm and Kubernetes with Google Cloud.

As of August 2019, we have two nodes running in the cloud. One node runs the basic interface and was an important milestone on the way to developing the federated interchange. The second node runs the advanced interface, and is ready for testing in a federated interchange network. There is still some work left to do on this node, especially when it comes to dynamically updating the network as capabilities and subscriptions change, but the basic functionality is already present. 

Both nodes have their components running in containers, managed by Kubernetes. We have used Helm to manage the Kubernetes deployment.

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
  users:
  - name: king_harald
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

### The Advanced Values file
This is an example of the values file use for the federated Interchagne Node.

`federated-values.yaml`:
```yaml
external_name: local.itsinterchange.eu
self:
  domain_name: itsinterchange.eu
  tls_secret_name: qpid
  control_channel_port: 443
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
  server_private_key_file: local.itsinterchange.eu.key
  server_certificate_file: local.itsinterchange.eu.crt
  ca_certificate_file: ca.itsinterchange.eu.crt
  interchange_password: secret
  admin_password: secret
  users:
  - name: king_harald
    binding: "where='NO'"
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

## Deploying the Interchange Node 



```bash
helm upgrade --install <release name> --values <values file> <chart directory>
```



To perform upgrades/installs of the Nordic Way Interchange Helm chart, you
must have both the bitbucket k8s repo and the GitHub interchange repo on your local machine, and
will have to reference it in the upgrade/install command

### Deploying a release to an environment
1. If this is the first release, the first step is generating the qpid server certifiate and server key. Run the `qpid/.generate-keys.sh` scrips to automatically generate the server certificate and key, along with the certificates and keys for two dummy users.
```bash
$ SERVER_CN="interchange-dev.nordic-way.io" ./generate-keys.sh
```

2. The `values.yaml` file will specify the release in detail. Here you define the image tags for the docker containers that will run in the cluster, the users and their queues with filters. Here we also specify the `vhost` name of the qpid server. This is defined in `external_name`. It is very important that the `vhost`-name(external name) exactly matches the common name(CN) of the qpid server certificate. If it does not match, we will not be able to connect to the qpid server. For example, if the qpid server certificate CN is `interchange-dev.nordic-way.io`, then the external name must be the same:
```yaml
external_name: interchange-dev.nordic-way.io
```

3. We are now ready to release to the kubernetes cluster. If the appropriate namespace for the release has not been created, create a namespace using:
```bash
$ kubectl create ns example_namespace
``` 

4. **Important**: If this is the first release a secret for the namespace must be created using the server key and certificate.
```bash
$ kubectl -n dev create secret generic --from-file=path/to/server/certificate/and/key/ qpid
```
5. In the values file we need to specify the names of the server certificate and key. The default key and certificate names can be found in `interchange/helm/interchange/values.yaml`, and to override the default `server.key` and `server.crt` values, set the variables `private_key_file` and `certificate_key_file` in the custom values-file:
```yaml
# Overrides the default server.key and server.crt values
private_key_file: local.itsinterchange.eu.key 
certificate_file: local.itsinterchange.eu.crt
```
If this is not the first release and you are trying to connect to a running Qpid pod using keys downloaded from the storage in Google Cloud, you will have to generate a secret with these files in the same manner as in step 4. Again, the names of the files must match exactly the file names provided to Qpid in the values file.  The Qpid `entrypoint.sh` relies upon these files to initiate the Qpid server, and if the key and crt names in the secret does not match those expected by the Qpid server, the release with crash. 

6. To list the releases deployed to a cluster, use: 
```bash
$ helm list
```
Use the output of the "helm list" command to determine the name of the release
and the namespace it's deployed to, to run an upgrade command.

7. You can check the status of your release by running: 
```bash
$ helm status release-name
```

8. To create a first release, select the appropriate namespace, or create a new one if needed. Please name the release by following the naming convention of _ixn-namespace_, for example:  `ixn-dev`, `ixn-test`, `ixn-prod`. 

8. To upgrade(or create) a release, used `helm upgrade`.

```
helm upgrade \                          # perform an upgrade
    --install \                         # install if not already installed
    --namespace test \                  # which k8s namespace the release deploys to
    ixn-test \                          # name of the release
    ../interchange/helm/interchange \   # path to the Helm chart
    -f values-ixn-test.yml              # path to the value overrides file
```

for example
```bash
$ helm upgrade --install --namespace dev ixn-dev ../interchange/helm/interchange -f values-ixn-dev.yml
```

7. To see running services in the dev environment, use 
```bash
$ kubectl -n dev get services
```

8. To see what the Helm charts would look like with the values inserted, use:
```bash
$ helm template ../path/to/helm/charts/root/folder --values overriding-values-file.yml --debug
```


Sources:
[Helm - The Chart Template Developer's Guide](https://helm.sh/docs/chart_template_guide/)
[A 6 Minute Introduction To Helm](https://medium.com/prodopsio/a-6-minute-introduction-to-helm-ab5949bf425)

