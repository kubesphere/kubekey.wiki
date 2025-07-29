# kubeadm init 的 Phase 概览
通过 kubeadm init phase 命令可以看到所有的执行阶段，主要包括：

```
preflight                    运行初始化前的检查
certs                        证书生成
kubeconfig                   生成 kubeconfig 文件
kubelet-start                配置并启动 kubelet
control-plane                部署控制平面组件
etcd                         部署 etcd 集群
upload-config                上传 kubeadm 和 kubelet 配置到 ConfigMap
upload-certs                 上传证书到 kubeadm-certs Secret
mark-control-plane           为控制平面节点添加标签和污点
bootstrap-token              生成用于节点加入的 bootstrap tokens
kubelet-finalize             更新 kubelet 相关配置
addon                        安装必要的插件（如 CoreDNS 和 kube-proxy）
show-join-command            显示节点加入命令
```
# 各 Phase 的详细流程
## 1. Preflight（预检查阶段）
这是 kubeadm init 的第一步，用于确保系统满足安装要求：

系统检查：验证操作系统是否为支持的 Linux 发行版，检查系统架构（amd64、arm64 等）是否支持。

权限检查：确认当前用户具有 root 权限或适当的 sudo 权限。

端口检查：验证必需的端口是否可用，包括 API Server（6443）、etcd（2379-2380）、kubelet（10250）等端口。

依赖检查：确认必要的二进制文件存在，如 kubelet、kubectl、crictl 等。检查容器运行时是否已安装并正在运行（Docker、containerd 或 CRI-O）。

系统配置检查：验证 swap 是否已关闭，检查必要的内核模块是否加载（如 br_netfilter、overlay），确认系统参数设置正确（如 net.bridge.bridge-nf-call-iptables）。

版本兼容性检查：验证 kubeadm、kubelet 和 kubectl 的版本是否兼容。

## 2. Certs（证书生成阶段）
这个阶段负责生成集群所需的所有 PKI 证书：

CA 证书创建：生成集群根 CA（kubernetes-ca），用于签发其他组件证书。生成 etcd CA，专门用于 etcd 集群的证书签发。生成 front-proxy CA，用于 API 聚合层的证书。

组件证书生成：

API Server 证书：包含多个 SAN（Subject Alternative Names），如集群 IP、主机名、localhost 等
API Server 与 kubelet 通信的客户端证书
API Server 与 etcd 通信的客户端证书
Controller Manager 和 Scheduler 的客户端证书
etcd 服务器证书和 peer 证书
Service Account 签名密钥对
证书存储：所有证书默认存储在 /etc/kubernetes/pki 目录下，按照用途分类存放。

## 3. Kubeconfig（配置文件生成阶段）
生成各组件访问 API Server 所需的 kubeconfig 文件：

admin.conf：具有集群管理员权限的配置文件，包含 cluster-admin 角色的凭证。

kubelet.conf：kubelet 用于与 API Server 通信的配置，使用 kubelet 客户端证书进行认证。

controller-manager.conf：Controller Manager 访问 API Server 的配置。

scheduler.conf：Scheduler 访问 API Server 的配置。

每个 kubeconfig 文件都包含集群信息（API Server 地址、CA 证书）、用户凭证（客户端证书和密钥）以及上下文配置。

## 4. Kubelet-start（Kubelet 启动阶段）
配置并启动 kubelet 服务：

配置生成：创建 kubelet 的配置文件 /var/lib/kubelet/config.yaml，设置关键参数如 clusterDNS、clusterDomain、authentication 和 authorization 模式。

启动参数设置：生成 /var/lib/kubelet/kubeadm-flags.env，包含容器运行时端点、cgroup 驱动等参数。

服务启动：通过 systemd 启动 kubelet 服务，并设置为开机自启动。

## 5. Control-plane（控制平面部署阶段）
部署 Kubernetes 核心控制组件：

静态 Pod 清单生成：在 /etc/kubernetes/manifests 目录下创建静态 Pod 的 YAML 文件：

kube-apiserver.yaml：配置 API Server 的各项参数，如认证、授权、审计等
kube-controller-manager.yaml：配置控制器管理器，包括各控制器的参数
kube-scheduler.yaml：配置调度器的算法和参数
等待组件就绪：kubelet 检测到静态 Pod 清单后自动拉取镜像并启动容器。kubeadm 会等待所有组件的健康检查通过，确保 API Server 能够正常响应请求。

## 6. Etcd（etcd 部署阶段）
部署 etcd 数据存储：

本地 etcd 模式：生成 etcd 的静态 Pod 清单 /etc/kubernetes/manifests/etcd.yaml。配置数据目录、监听地址、集群初始化参数等。如果是高可用部署，配置 etcd 集群成员信息。

外部 etcd 模式：如果使用外部 etcd，则跳过部署，仅验证连接性。

## 7. Upload-config（配置上传阶段）
将集群配置信息存储到 Kubernetes 中：

kubeadm-config ConfigMap：上传 ClusterConfiguration 到 kube-system 命名空间，保存集群的初始化配置，便于后续升级或添加节点时使用。

kubelet-config ConfigMap：上传 kubelet 的配置到 ConfigMap，使所有节点能够获取一致的 kubelet 配置。

## 8. Upload-certs（证书上传阶段）
用于高可用集群的证书共享：

将控制平面证书加密后上传到 kubeadm-certs Secret，设置 2 小时的过期时间，允许其他控制平面节点在加入时自动获取证书。

## 9. Mark-control-plane（标记控制平面阶段）
标识和配置控制平面节点：

添加标签：为节点添加 node-role.kubernetes.io/control-plane 标签。

添加污点：默认添加 node-role.kubernetes.io/control-plane:NoSchedule 污点，防止普通工作负载调度到控制平面节点。

## 10. Bootstrap-token（令牌生成阶段）
创建用于节点加入的认证令牌：

生成格式为 abcdef.0123456789abcdef 的 bootstrap token，创建对应的 Secret 存储 token 信息，设置 24 小时的默认有效期，配置 token 的使用权限和认证方式。

## 11. Kubelet-finalize（Kubelet 完成阶段）
更新 kubelet 的最终配置：

更新 /etc/kubernetes/kubelet.conf，使其指向正确的 API Server 地址。如果启用了动态 kubelet 配置，确保 kubelet 能够从 ConfigMap 获取配置。重启 kubelet 以应用新配置。

## 12. Addon（插件安装阶段）
安装核心集群插件：

CoreDNS 部署：创建 CoreDNS 的 Deployment 和 Service，配置上游 DNS 服务器和集群域名，设置适当的资源限制和反亲和性规则。

kube-proxy 部署：创建 kube-proxy 的 DaemonSet，配置 iptables 或 ipvs 模式，设置集群 CIDR 和服务 IP 范围。

## 13. Show-join-command（显示加入命令阶段）
生成并显示其他节点加入集群的命令：

显示包含 token 和 CA 证书哈希的完整 join 命令，提供控制平面节点和工作节点的不同加入方式，说明 token 的有效期和如何生成新 token。

Phase 执行的关键特性
原子性：每个 phase 都设计为原子操作，要么完全成功，要么完全失败，确保集群状态的一致性。

幂等性：大多数 phase 支持重复执行，如果某个步骤已完成，重新执行不会造成问题。

可选执行：可以通过 --skip-phases 跳过某些阶段，或使用 kubeadm init phase 单独执行特定阶段。

错误处理：每个 phase 都有详细的错误检查和提示，帮助用户快速定位和解决问题。

通过理解这些 phase 的具体流程，您可以更好地理解 Kubernetes 集群的初始化过程，在遇到问题时也能更准确地定位和解决。