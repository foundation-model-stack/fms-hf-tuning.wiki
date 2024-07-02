Refer to the Red Hat docs here for more detail:
https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/2.10/html-single/installing_and_uninstalling_openshift_ai_self-managed/index

Table of Contents
* [Prerequisites]()

## 0. Prerequisites
0.1 OpenShift Cluster up and running. (I've been using OpenShift 4.14.17)

0.2 Logged onto the OpenShift UI. Note, I install everything from the command line, but I need the UI to get the "Copy login command" to get the oc login token.

0.3 Also logged into the terminal with oc login: For example:
```
oc login --token=sha256~OgYOYAA0ONu.... --server=https://api.jim414.cp.fyre.ibm.com:6443
```