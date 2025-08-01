## kubeadm upgrade 执行过程详解

kubeadm upgrade 是 Kubernetes 集群升级的核心工具，它通过一系列精心设计的步骤，确保集群能够安全、平滑地升级到新版本，同时最大限度地减少对运行中工作负载的影响。

## kubeadm upgrade 的命令体系

```
kubeadm upgrade plan                检查可用升级版本并生成升级计划
kubeadm upgrade apply               在第一个控制平面节点执行升级
kubeadm upgrade node                升级其他控制平面节点和工作节点
kubeadm upgrade diff                显示升级后的配置变化
```
## kubeadm upgrade plan - 升级规划阶段
这是升级的第一步，提供详细的升级信息和建议：

### 集群状态检查

#### 版本信息收集：

- 检查当前 kubeadm 版本
- 获取集群当前运行的 Kubernetes 版本
- 检查各组件（API Server、Controller Manager、Scheduler）的版本
- 验证 kubelet 版本信息

#### 配置验证：

- 从 kubeadm-config ConfigMap 读取集群配置
- 验证配置格式是否正确
- 检查是否有废弃的 API 或配置项

### 升级路径分析

#### 版本兼容性检查：

- 确定可以升级到的版本列表
- 验证版本跳跃是否在允许范围内（通常不能跨越多个次要版本）
- 检查 kubeadm 版本是否支持目标版本

#### 组件依赖分析：

- 分析 etcd 版本兼容性
- 检查 CoreDNS 版本要求
- 验证其他插件的兼容性

### 升级影响评估
#### API 变更检查：

- 列出将被废弃的 API 版本
- 检查集群中是否有使用这些 API 的资源
- 提供迁移建议

#### 配置变更提示：

- 显示需要更新的配置项
- 提醒可能影响集群行为的变更

## kubeadm upgrade apply - 控制平面升级执行
这是在第一个控制平面节点上执行的核心升级过程：

### Preflight（预检查阶段）
#### 系统环境验证：

- 确认在控制平面节点上执行
- 验证 root 权限
- 检查磁盘空间是否充足

#### 集群健康检查：

- 验证 API Server 可访问性
- 检查所有控制平面组件运行状态
- 确认 etcd 集群健康

#### 版本验证：

- 确认目标版本有效性
- 验证升级路径合法性
- 检查二进制文件版本

### Control Plane Upgrade（控制平面升级阶段）
#### 配置备份：

```
备份位置：/etc/kubernetes/tmp/kubeadm-backup-*
备份内容：
- 所有静态 Pod 清单
- kubeadm 配置
- 证书文件（如果需要）
```

#### kubeadm 配置更新：

- 读取当前 ClusterConfiguration
- 应用版本特定的默认值更新
- 合并用户指定的配置覆盖
- 验证最终配置的有效性

#### 静态 Pod 清单升级：

##### API Server 升级：

- 生成新版本的 kube-apiserver.yaml
- 更新镜像版本到目标版本
- 添加或修改版本特定的参数
- 移动旧清单到备份目录
- 放置新清单，触发 kubelet 重启 Pod

##### Controller Manager 升级：

- 更新 kube-controller-manager.yaml
- 调整特性门控（feature gates）
- 更新资源限制和请求

##### Scheduler 升级：

- 更新 kube-scheduler.yaml
- 应用新的调度策略配置
- 更新性能相关参数

#### 组件重启监控：

- 等待每个组件使用新镜像重启
- 执行健康检查确保组件正常运行
- 验证组件版本已更新

### etcd 升级（如果需要）
#### etcd 版本检查：

- 确定当前 etcd 版本
- 判断是否需要升级 etcd

#### etcd 升级过程：

- 更新 etcd 静态 Pod 清单
- 监控 etcd 成员状态
- 确保数据完整性

### Upload Configuration（配置上传阶段）
#### kubeadm-config 更新：

- 将更新后的 ClusterConfiguration 上传
- 更新 kubeadm 版本信息
- 记录升级时间戳

#### kubelet-config 更新：

- 如果有 kubelet 配置变更，更新 ConfigMap
- 确保新加入的节点获得正确配置

### Mark Control Plane（标记控制平面阶段）
#### 版本注解更新：

- 更新节点的 kubeadm 版本注解
- 记录升级操作信息

### Bootstrap Token 更新
#### Token 刷新：

- 如果需要，更新 bootstrap token 的配置
- 确保 token 控制器正常工作

### Addon 升级
#### CoreDNS 升级：

- 检查当前 CoreDNS 版本
- 如果需要，升级到兼容版本
- 迁移 ConfigMap 配置
- 执行滚动更新

#### kube-proxy 升级：

- 更新 kube-proxy DaemonSet
- 更新配置 ConfigMap
- 触发所有节点的 kube-proxy 更新

### Post-upgrade 验证
组件状态验证：

- 确认所有控制平面组件运行正常
- 验证 API 可用性
- 检查集群基本功能

## kubeadm upgrade node - 其他节点升级
用于升级其他控制平面节点和工作节点：

控制平面节点升级流程
### 预检查

- 验证节点角色
- 检查 kubeadm 版本
- 确认集群连接

### 控制平面组件更新

- 从集群下载新配置
- 更新静态 Pod 清单
- 等待组件重启

### etcd 成员更新（如果是 etcd 成员）

- 更新 etcd 静态 Pod
- 验证集群成员状态

### 工作节点升级流程
#### 配置下载

- 从集群获取最新 kubelet 配置
- 下载必要的集群信息

#### kubelet 配置更新

- 更新 kubelet 配置文件
- 应用新的特性门控

> 注意：工作节点的 kubelet 和容器运行时需要手动升级

## 升级过程的关键机制
### 版本偏差策略（Version Skew Policy）
#### 支持的版本偏差：

- kubelet 可以比 API Server 低最多 2 个次要版本
- API Server 可以比 kubelet 高最多 1 个次要版本
- 控制平面组件必须版本一致

#### 升级顺序要求：

- 先升级 kubeadm
- 升级第一个控制平面节点
- 升级其他控制平面节点
- 升级工作节点

### 高可用集群的升级策略
#### 控制平面升级：

- 逐个升级控制平面节点
- 确保至少有一个 API Server 可用
- etcd 保持多数派可用

#### 负载均衡考虑：

- 升级期间从负载均衡器摘除节点
- 升级完成后重新加入

### 配置迁移机制
#### 自动配置迁移：

- 废弃字段自动转换
- 新增必需字段填充默认值
- 保留用户自定义配置

#### API 版本转换：

- 自动将旧 API 版本转换为新版本
- 提示手动处理的情况

## 常见升级场景处理
### 小版本升级（例如 1.28.1 → 1.28.2）
#### 通常只包含 bug 修复：

- 组件镜像版本更新
- 不涉及 API 或配置变更
- 升级过程快速简单
### 次要版本升级（例如 1.28.x → 1.29.x）
#### 可能包含新特性和 API 变更：

- 需要仔细检查 API 兼容性
- 可能需要更新应用配置
- 建议先在测试环境验证
### 跨版本升级
#### 必须逐个次要版本升级：

- 1.27 → 1.28 → 1.29（不能直接 1.27 → 1.29）
- 每步都要完全完成
- 注意累积的配置变更