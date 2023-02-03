# 1.Install kubernetes CLI plugin in jenkins and install kubectl also in jenkins

reference https://plugins.jenkins.io/kubernetes-cli/
------------------------------
# 2.create service account
kubectl create serviceaccount jenkins-robot
-----------------------------------------
# 3.Create cluster role binding for binding the service account created now and the cluster role cluster-admin
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jenkins-robot-binding
subjects:
- kind: ServiceAccount
  name: jenkins-robot # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io

-------------------
# 4.create secret for the service account
apiVersion: v1
kind: Secret
metadata:
  name: jenkins-robot-secret
  annotations:
    kubernetes.io/service-account.name: jenkins-robot
type: kubernetes.io/service-account-token
---------------------
# 5.Get the token of the secret create above
kubectl describe secrets jenkins-robot-secret
----------
# 6.Copy the token content like this which you get

eyJhbGciOiJSUzI1NiIsImtpZCI6Ik81Yl8tSjIwOG5GOElrQWt6eXhyYndhaEpDTHNjSFllQ0RjcllwZlo2RjQifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImplbmtpbnMtcm9ib3Qtc2VjcmV0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImplbmtpbnMtcm9ib3QiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiIyODI2NTM3ZS04NzgzLTRkNzMtYTg1NS1jOTk1MTFhMzBkOWUiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6ZGVmYXVsdDpqZW5raW5zLXJvYm90In0.OwmYAse1xC81PEhAULDAs2SIg5QbaCLDW8gxYTBgOqMQkQLhBy39WAqdle3dQPizGwvmHEOnMiv_lCIpp71N0-My5pTXkTRHBzP87TOcEMP6-Gwb6NAzfz0Hhbpp2Dl9AuJpYc_PkjMX_WuN6f2QbiueheWSm43twWUrzSCq96S_wZdiiBT5_IUXWGZl_8FLElLTIrea4PSE8bTMsZzEO8E54EM_8Iu0JPIDQoiNB_4zFBSx4jIN26YSuqRqdWRXuJlNIQFhj-nWjkEUwyoVGuvX-ygvtRp2dDPmNHNTEAwDxNKjHtTcl0GMfKU1P62KhzTyEe-GWnMl2pj9Q0wF-A
---------------
# 7.On Jenkins, navigate to manage jenkins-->manage credentials-->system-->global credentials-->add credentials and choose secret text. Finally, paste your token into a Secret . The ID is the credentialsId
--------
# 8.in the kubernetes master navigate to .kube and run cat config, you will get the kubeconfig details in that copy the server url like https://10.160.0.16:6443 and check name is kubernetes
-----------
# 9.click on any pipeline in jenkins-->click pipeline syntex then in snippet generator choose with kubeconfig. Then in the credential ID choose the credentialsId and enter the ip url in the server url and enter kubernetes in the cluster name and click generate you will get like this and use this in your pipeline for kubernetes integration with jenkins
withKubeConfig(caCertificate: '', clusterName: 'kubernetes', contextName: '', credentialsId: 'credentialsId', namespace: '', restrictKubeConfigAccess: false, serverUrl: 'https://10.160.0.16:6443') {
    // some block
}
