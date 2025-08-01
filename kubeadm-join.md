# kubeadm join 执行过程详解
kubeadm join 用于将节点加入到已存在的 Kubernetes 集群中。它支持添加工作节点和控制平面节点，通过一系列精心设计的步骤确保节点能够安全、正确地加入集群。

# kubeadm join 的 Phase 概览
通过 kubeadm join phase 命令可以看到所有的执行阶段：

```
preflight                    运行加入前的检查
control-plane-prepare        准备作为控制平面节点加入的机器
  download-certs             从 kubeadm-certs Secret 下载证书
  certs                      生成控制平面节点所需的证书
  kubeconfig                 生成控制平面节点的 kubeconfig 文件
  control-plane              生成控制平面组件的静态 Pod 清单
kubelet-start                配置并启动 kubelet
control-plane-join           将节点加入为控制平面实例
  etcd                       将节点添加为 etcd 成员
  update-status              更新 etcd 本地成员的状态
  mark-control-plane         标记节点为控制平面节点
```
# 工作节点加入流程
当执行普通的 kubeadm join 命令（不带 --control-plane 标志）时，会执行以下步骤：

## 1. Preflight（预检查阶段）
这个阶段验证节点是否满足加入集群的条件：

系统基础检查：

验证操作系统版本和架构兼容性
确认具有 root 权限或适当的 sudo 权限
检查 CPU 架构是否与集群兼容
网络连通性检查：

验证能否连接到指定的 API Server 地址（通常是 6443 端口）
测试 DNS 解析是否正常工作
检查必要的端口是否可用（如 10250 用于 kubelet）
依赖和配置检查：

确认 kubelet、kubeadm 版本与集群兼容
验证容器运行时已安装并运行
检查 swap 是否已关闭
验证必要的内核模块和系统参数
Token 验证：

验证提供的 bootstrap token 格式是否正确
如果提供了 discovery-token-ca-cert-hash，验证其格式
## 2. Discovery（发现阶段）
这个阶段负责安全地发现和验证集群信息：

Token 发现机制：

使用 bootstrap token 向 API Server 发起请求
获取集群 CA 证书和集群基本信息
验证 CA 证书的哈希值与命令行提供的值匹配
File 发现机制（可选）：

如果使用 --discovery-file，从本地文件读取集群信息
验证文件中的集群配置有效性
TLS Bootstrap：

建立与 API Server 的安全连接
验证服务器证书的有效性
## 3. TLS Bootstrap（TLS 引导阶段）
建立节点与集群的安全通信：

Bootstrap 认证：

使用 bootstrap token 创建临时的 kubeconfig
向 API Server 发送证书签名请求（CSR）
CSR 包含节点的标识信息（主机名、IP 地址等）
证书获取：

Controller Manager 的 csrapproving controller 自动批准符合条件的 CSR
获取签发的 kubelet 客户端证书
保存证书到本地文件系统
## 4. Kubelet-start（Kubelet 启动阶段）
配置并启动 kubelet 服务：

配置下载：

从集群的 ConfigMap 下载 kubelet 配置
配置包含 clusterDNS、clusterDomain 等集群特定参数
本地配置生成：

创建 /var/lib/kubelet/kubeconfig，包含节点的认证信息
生成 /var/lib/kubelet/config.yaml，包含 kubelet 运行参数
创建 /var/lib/kubelet/kubeadm-flags.env，设置容器运行时等参数
服务启动：

通过 systemd 启动 kubelet 服务
设置 kubelet 开机自启动
等待 kubelet 成功启动并建立与 API Server 的连接
# 控制平面节点加入流程
当使用 --control-plane 标志时，会执行额外的步骤将节点配置为控制平面：

## 1. Control-plane-prepare（控制平面准备阶段）
### Download-certs（证书下载子阶段）
证书获取：

使用提供的证书密钥从 kubeadm-certs Secret 下载加密的证书
解密并验证证书的完整性和有效性
将证书保存到 /etc/kubernetes/pki 目录
证书内容：

CA 证书（kubernetes-ca、etcd-ca、front-proxy-ca）
API Server 证书和密钥
Service Account 签名密钥
Certs（证书生成子阶段）
本地证书生成：

生成节点特定的 API Server 证书（包含本节点的 IP 和主机名）
生成 API Server 与 etcd 通信的客户端证书
生成 etcd peer 证书（用于 etcd 节点间通信）
证书签名：

使用下载的 CA 证书签发本地证书
确保证书包含正确的 SAN（Subject Alternative Names）
Kubeconfig（配置文件生成子阶段）
生成控制平面组件的 kubeconfig 文件：

admin.conf：管理员访问配置
controller-manager.conf：Controller Manager 配置
scheduler.conf：Scheduler 配置
Control-plane（控制平面组件子阶段）
静态 Pod 清单生成：

创建 kube-apiserver.yaml，配置本节点的 API Server
创建 kube-controller-manager.yaml
创建 kube-scheduler.yaml
所有清单都配置为连接本地 API Server
等待组件启动：

kubelet 检测到静态 Pod 清单并启动容器
等待所有控制平面组件健康检查通过
## 2. Control-plane-join（控制平面加入阶段）
Etcd（etcd 加入子阶段）
成员添加：

连接到现有 etcd 集群
使用 etcdctl 添加新成员
配置新成员的 peer URL
本地 etcd 启动：

生成 etcd 静态 Pod 清单
配置为加入现有集群而非创建新集群
等待 etcd 完成数据同步
Update-status（状态更新子阶段）
etcd 健康检查：

验证新 etcd 成员已成功加入集群
确认数据同步完成
更新 etcd 集群的成员列表
Mark-control-plane（标记控制平面子阶段）
节点标记：

添加 node-role.kubernetes.io/control-plane 标签
添加 node-role.kubernetes.io/control-plane:NoSchedule 污点
更新节点注解，标记为控制平面节点
关键技术细节
Bootstrap Token 机制
Bootstrap token 是 kubeadm 安全机制的核心：

Token 结构：格式为 abcdef.0123456789abcdef，前缀用于标识，后缀作为认证密钥。

权限限制：token 仅具有最小必要权限，只能创建 CSR 和读取特定的集群信息。

自动清理：token 有有效期限制，过期后自动删除。

证书签名请求（CSR）流程
CSR 创建：

节点生成私钥和 CSR
CSR 包含节点标识信息
通过 bootstrap token 认证提交 CSR
自动批准：

csrapproving controller 检查 CSR 是否符合策略
验证请求者身份和请求内容
自动签发证书
证书轮换：

kubelet 支持证书自动轮换
在证书过期前自动申请新证书