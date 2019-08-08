The first version of the federated open source Interchange Node was deployed to Google Cloud using Helm and Kubernetes.


### Using the Helm charts

Each interchange component is defined in a Helm template located [here](https://github.com/NordicWayInterchange/interchange/tree/federation-master/helm/interchange/templates).
The Helm templates use variables to pass values such as names, release numbers and environment variables to the Helm deployment. The values for these variables are supplied in a separate file(we will refer to this file as  `deployment-values.yml` from now on) that is passed in when the release is deployed. Some of the variables have default values that are used if they are not overridden in `deployment-values.yml`.



### Deploying using Helm
```bash
helm upgrade --install <release name> --values <values file> <chart directory>
```








Sources:

[Helm - The Chart Template Developer's Guide](https://helm.sh/docs/chart_template_guide/)