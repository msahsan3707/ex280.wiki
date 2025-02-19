<pre>

[mahsan@r9 ~]$ htpasswd -c -B -b /tmp/htpasswd mahsan redhat
Adding password for user mahsan
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd bob redhat
Adding password for user bob
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd qwerty redhat
Adding password for user qwerty
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd john redhat
Adding password for user john
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd armstrong redhat
Adding password for user armstrong
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd natasha  redhat
Adding password for user natasha
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd harry  redhat
Adding password for user harry
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd susan  redhat
Adding password for user susan
[mahsan@r9 ~]$ cat /tmp/htpasswd
mahsan:$2y$05$4qDFagCrC6MlEsJ1OJmcDubGhYyIvBBQXZsSH0gwUW.FYq0gqIM9i
bob:$2y$05$ggPvRVQCcfEZ3QDE7BWzQu3m5GJzsX6im.CIWJxkRIvy/AsCMQ4KK
qwerty:$2y$05$1NYMMNT.0LDR8tewBFh69OVzzu/RPnl0jeKLi2HEL/SkZ9M/vJ8hy
john:$2y$05$ckPNjY30ksMAfl82ZxlMueDjY3W04vyT8wwlZvC6kCipuYHBOgplW
armstrong:$2y$05$N3OUSzLrgMFjYIyUw5gW7.0RajTPRwXH8nU/vuWIn2gfubC9mKgf6
natasha:$2y$05$NieDguw4LFvgQbaoPjCsDuc6wUKoxqLY8bNPn1wCPFp3DMstxclmi
harry:$2y$05$OPoTIC3Em9uneiSD1GmYRuenXJDQBDsL6FLbOqec7lOKZaeTYpFlW
susan:$2y$05$0kRXanFwWXJ7Qw9S92yA3uDBLw5Iiut.TRR/wqK8GffjzXytcibnO
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd new_admin  redhat
Adding password for user new_admin
[mahsan@r9 ~]$ htpasswd  -B -b /tmp/htpasswd new_developer  redhat
Adding password for user new_developer
[mahsan@r9 ~]$ oc create secret generic ex280-secure --from-file htpasswd=/tmp/htpasswd -n openshift-config
secret/ex280-secure created
[mahsan@r9 ~]$ oc get oauth cluster -o yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  annotations:
    include.release.openshift.io/ibm-cloud-managed: "true"
    include.release.openshift.io/self-managed-high-availability: "true"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"config.openshift.io/v1","kind":"OAuth","metadata":{"annotations":{},"name":"cluster"},"spec":{"identityProviders":[{"htpasswd":{"fileData":{"name":"htpass-secret"}},"mappingMethod":"claim","name":"developer","type":"HTPasswd"}],"templates":{"login":{"name":"login-template"}},"tokenConfig":{"accessTokenMaxAgeSeconds":0}}}
    release.openshift.io/create-only: "true"
  creationTimestamp: "2024-12-03T08:02:20Z"
  generation: 2
  name: cluster
  ownerReferences:
  - apiVersion: config.openshift.io/v1
    kind: ClusterVersion
    name: version
    uid: 1de19896-228b-4a9d-913f-0d775bc4bebc
  resourceVersion: "20146"
  uid: 34972387-914d-47a6-8643-c440983c06f2
spec:
  identityProviders:
  - htpasswd:
      fileData:
        name: htpass-secret
    mappingMethod: claim
    name: developer
    type: HTPasswd
  templates:
    login:
      name: login-template
  tokenConfig:
    accessTokenMaxAgeSeconds: 0
[mahsan@r9 ~]$ oc get oauth cluster -o yaml > /tmp/oauth.yaml
[mahsan@r9 ~]$ tail /tmp/oauth.yaml
      fileData:
        name: htpass-secret
    mappingMethod: claim
    name: developer
    type: HTPasswd
  templates:
    login:
      name: login-template
  tokenConfig:
    accessTokenMaxAgeSeconds: 0
[mahsan@r9 ~]$ vim /tmp/oauth.yaml
[mahsan@r9 ~]$ tail /tmp/oauth.yaml
      fileData:
        name: ex280-secure
    mappingMethod: claim
    name: ex280-idp-secure
    type: HTPasswd
  templates:
    login:
      name: login-template
  tokenConfig:
    accessTokenMaxAgeSeconds: 0
[mahsan@r9 ~]$ oc replace -f /tmp/oauth.yaml
oauth.config.openshift.io/cluster replaced
[mahsan@r9 ~]$ oc get pod -n openshift-authentication
NAME                              READY   STATUS    RESTARTS   AGE
oauth-openshift-b468b8d84-nwchh   1/1     Running   1          56d
[mahsan@r9 ~]$ oc get pod -n openshift-authentication -w
NAME                              READY   STATUS    RESTARTS   AGE
oauth-openshift-b468b8d84-nwchh   1/1     Running   1          56d
oauth-openshift-b468b8d84-nwchh   1/1     Terminating   1          56d
oauth-openshift-c5c9bc8c-rflt8    0/1     Pending       0          0s
oauth-openshift-c5c9bc8c-rflt8    0/1     Pending       0          0s
oauth-openshift-b468b8d84-nwchh   0/1     Terminating   1          56d
oauth-openshift-c5c9bc8c-rflt8    0/1     Pending       0          26s
oauth-openshift-c5c9bc8c-rflt8    0/1     Pending       0          26s
oauth-openshift-c5c9bc8c-rflt8    0/1     ContainerCreating   0          26s
oauth-openshift-b468b8d84-nwchh   0/1     Terminating         1          56d
oauth-openshift-b468b8d84-nwchh   0/1     Terminating         1          56d
oauth-openshift-c5c9bc8c-rflt8    0/1     ContainerCreating   0          26s
oauth-openshift-c5c9bc8c-rflt8    0/1     Running             0          27s
oauth-openshift-c5c9bc8c-rflt8    1/1     Running             0          27s
[mahsan@r9 ~]$ cat /tmp/htpasswd
mahsan:$2y$05$4qDFagCrC6MlEsJ1OJmcDubGhYyIvBBQXZsSH0gwUW.FYq0gqIM9i
bob:$2y$05$ggPvRVQCcfEZ3QDE7BWzQu3m5GJzsX6im.CIWJxkRIvy/AsCMQ4KK
qwerty:$2y$05$1NYMMNT.0LDR8tewBFh69OVzzu/RPnl0jeKLi2HEL/SkZ9M/vJ8hy
john:$2y$05$ckPNjY30ksMAfl82ZxlMueDjY3W04vyT8wwlZvC6kCipuYHBOgplW
armstrong:$2y$05$N3OUSzLrgMFjYIyUw5gW7.0RajTPRwXH8nU/vuWIn2gfubC9mKgf6
natasha:$2y$05$NieDguw4LFvgQbaoPjCsDuc6wUKoxqLY8bNPn1wCPFp3DMstxclmi
harry:$2y$05$OPoTIC3Em9uneiSD1GmYRuenXJDQBDsL6FLbOqec7lOKZaeTYpFlW
susan:$2y$05$0kRXanFwWXJ7Qw9S92yA3uDBLw5Iiut.TRR/wqK8GffjzXytcibnO
new_admin:$2y$05$RQBzrVhPgSLwOs1BjOhswOdGfklnSGQenMCLGNqazGD2h.zw5Q5Y6
new_developer:$2y$05$jtan/XVXjDLqBTmUQ2xRzeQ9ltZpsC/J4PObdymblOfZWDKUYBR2O
[mahsan@r9 ~]$ oc login -u mahsan -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u bob  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u qwerty  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u john  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u armstrong  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u natasha  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ cat /tmp/htpasswd
mahsan:$2y$05$4qDFagCrC6MlEsJ1OJmcDubGhYyIvBBQXZsSH0gwUW.FYq0gqIM9i
bob:$2y$05$ggPvRVQCcfEZ3QDE7BWzQu3m5GJzsX6im.CIWJxkRIvy/AsCMQ4KK
qwerty:$2y$05$1NYMMNT.0LDR8tewBFh69OVzzu/RPnl0jeKLi2HEL/SkZ9M/vJ8hy
john:$2y$05$ckPNjY30ksMAfl82ZxlMueDjY3W04vyT8wwlZvC6kCipuYHBOgplW
armstrong:$2y$05$N3OUSzLrgMFjYIyUw5gW7.0RajTPRwXH8nU/vuWIn2gfubC9mKgf6
natasha:$2y$05$NieDguw4LFvgQbaoPjCsDuc6wUKoxqLY8bNPn1wCPFp3DMstxclmi
harry:$2y$05$OPoTIC3Em9uneiSD1GmYRuenXJDQBDsL6FLbOqec7lOKZaeTYpFlW
susan:$2y$05$0kRXanFwWXJ7Qw9S92yA3uDBLw5Iiut.TRR/wqK8GffjzXytcibnO
new_admin:$2y$05$RQBzrVhPgSLwOs1BjOhswOdGfklnSGQenMCLGNqazGD2h.zw5Q5Y6
new_developer:$2y$05$jtan/XVXjDLqBTmUQ2xRzeQ9ltZpsC/J4PObdymblOfZWDKUYBR2O
[mahsan@r9 ~]$ oc login -u harry  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u susan  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u new_admin  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u new_developer  -p redhat
Login successful.

You don't have any projects. You can try to create a new project, by running

    oc new-project <projectname>

[mahsan@r9 ~]$ oc login -u kubeadmin
Logged into "https://api.crc.testing:6443" as "kubeadmin" using existing credentials.

You have access to 66 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
[mahsan@r9 ~]$ oc get users
NAME            UID                                    FULL NAME   IDENTITIES
armstrong       71c914d2-f25c-46cb-8ca5-b35792353411               ex280-idp-secure:armstrong
bob             8a9842e4-1b73-4a59-a991-2e86ae380189               ex280-idp-secure:bob
developer       6e16cbbe-41aa-49cd-8158-5aab2967cadf               developer:developer
harry           15eb6988-1de2-4e92-93a5-f2929ce0dcf9               ex280-idp-secure:harry
john            119fbf62-780f-4d77-8faf-0468defb6a4d               ex280-idp-secure:john
kubeadmin       42c8dcb9-09ea-4b49-898c-4d90aad72acd               developer:kubeadmin
mahsan          37a1fd07-2244-4468-b8af-42ea13ddec8b               ex280-idp-secure:mahsan
natasha         85f3d054-e9e5-42fb-9cfd-ae865fb87ce6               ex280-idp-secure:natasha
new_admin       1e70342c-9fdd-4798-bb67-5a69c4a3839c               ex280-idp-secure:new_admin
new_developer   b990e9c8-da40-4c31-8362-6c8669b789c3               ex280-idp-secure:new_developer
qwerty          aa077eff-987c-4889-a9d9-f3318ab413c2               ex280-idp-secure:qwerty
susan           fd0c5eea-653d-48d4-bffd-7a4c49faad20               ex280-idp-secure:susan
[mahsan@r9 ~]$ oc adm policy add-cluster-role-to-user cluster-admin new_admin
clusterrole.rbac.authorization.k8s.io/cluster-admin added: "new_admin"
[mahsan@r9 ~]$ oc adm policy add-cluster-role-to-user cluster-admin mahsan
clusterrole.rbac.authorization.k8s.io/cluster-admin added: "mahsan"
[mahsan@r9 ~]$
exit



</pre>
