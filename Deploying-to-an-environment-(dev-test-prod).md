## Existing environments

|ixn-dev|ixn-test|ixn-prod| 
|-------|--------|--------|


To perform upgrades/installs of the Nordic Way Interchange Helm chart, you
must have both the bitbucket k8s repo and the GitHub interchange repo on your local machine, and
will have to reference it in the upgrade/install command

### Deploying a release to an environment
1. If this is the first release, qpid must be instantiated with a server certificate and key. We therefore start by creating the server certificate and the sample user keys, specifying the server CN argument: 
```bash
$ SERVER_CN="interchange-dev.nordic-way.io" ./generate-keys.sh
```

2. Create a values.yaml file that specifies the release. 
Make sure that the `external_name` is equal to the CN on the server certificate. 
In the values-file, the `external_name` will become the v-host name on the qpid server.
Because of this, the `external_name` must match the CN of the server certificate, otherwise we will not be able to connect. 
```yaml
external_name: interchange-dev.nordic-way.io
```

2. If the appropriate namespace has not been created, create a namespace for the release
```bash
$ kubectl create ns dev
``` 

3. If this is the first release a secret for the namespace must be created.
```bash
$ kubectl -n dev create secret generic --from-file=../interchange/tmp/keys qpid
```

5. List releases deployed to a cluster
```bash
$ helm list
```
Use the output of the "helm list" command to determine the name of the release
and the namespace it's deployed to, to run an upgrade command.

4. Apply the changes to the selected namespace with an appropriate name. When creating a new release, we name it by following the naming convention _ixn-namespace_, for example:  `ixn-dev`, `ixn-test`, `ixn-prod`. 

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

5. To see running services in the dev environment, use 
```bash
$ kubectl -n dev get services
```



