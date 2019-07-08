
To get the external IPs of the nodes in the kubernetes cluster: 
```bash
$ kubectl -n federation get nodes --output wide

NAME                                        STATUS   ROLES    AGE    VERSION         INTERNAL-IP   EXTERNAL-IP     OS-IMAGE                             KERNEL-VERSION   CONTAINER-RUNTIME
gke-interchange-interchange-8851538e-jzqc   Ready    <none>   172d   v1.10.9-gke.5   10.166.0.15   35.228.49.182   Container-Optimized OS from Google   4.14.65+         docker://17.3.2
gke-interchange-interchange-b355691e-f9fv   Ready    <none>   172d   v1.10.9-gke.5   10.166.0.14   35.228.96.139   Container-Optimized OS from Google   4.14.65+         docker://17.3.2
gke-interchange-interchange-ea14d0d3-3ptx   Ready    <none>   172d   v1.10.9-gke.5   10.166.0.16   35.228.128.13   Container-Optimized OS from Google   4.14.65+         docker://17.3.2
```

Sources:
https://cloud.google.com/kubernetes-engine/docs/how-to/exposing-apps