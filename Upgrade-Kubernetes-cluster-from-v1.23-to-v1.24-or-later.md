# Prepare
1. Modify configmap `kubeadm-config`
```
kubectl -n kube-system edit cm kubeadm-config

## Delete the removed featuregate: TTLAfterFinished=true
## There are three places for feature-gates in this configmap.
```
![image](https://github.com/kubesphere/kubekey/assets/22290449/51be14ab-caaf-44c0-96c3-5a0735ddbe14)


2. Modify configmap `kubelet-config-1.23`
```
kubectl -n kube-system edit cm kubelet-config-1.23 

## Delete the removed featuregate: TTLAfterFinished=true
```
![image](https://github.com/kubesphere/kubekey/assets/22290449/5ea4a0a0-b6a7-49de-bd6f-4fe00eaace61)

# Upgrade

1. Download latest kubekey 
```
curl -sSL https://get-kk.kubesphere.io | sh -
```
2. Start upgrade
```
./kk upgrade -f config-sample.yaml --with-kubernetes v1.26.5 --skip-dependency-check
```