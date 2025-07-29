# 简介
kubeadm 是 Kubernetes 官方提供的集群部署工具，旨在简化 Kubernetes 集群的创建和管理过程。

## kubeadm 的核心功能
kubeadm 主要提供以下核心功能：

集群初始化：通过 kubeadm init 命令，可以在主节点上初始化一个 Kubernetes 控制平面。这个过程包括生成必要的证书、配置 etcd 数据库、部署核心组件如 kube-apiserver、kube-controller-manager 和 kube-scheduler。

节点加入：使用 kubeadm join 命令，可以将工作节点加入到已存在的集群中。这个命令会自动配置 kubelet，并与控制平面建立安全连接。

集群升级：kubeadm 提供了平滑的集群升级路径，通过 kubeadm upgrade 命令可以安全地将集群升级到新版本，同时保持应用的正常运行。

证书管理：kubeadm 自动处理集群所需的各种证书的创建和分发，包括 CA 证书、API 服务器证书等，确保集群内部通信的安全性。


