# NewMind AI Kubernetes 快速部署

交付文件建议包含：

```text
newmind-ai/                         # 源码目录，内含 kubernetes-deploy.yaml
kubeconfig-62.238.3.54.yaml         # Kubernetes 连接配置
newmind-images-latest.tar.gz        # 可选：离线镜像包
KUBERNETES_DEPLOYMENT_GUIDE.md      # 当前说明
```

默认账号和地址：

```text
管理员账号：admin@test.com
管理员密码：password123
主应用：http://服务器IP/app/
管理后台：http://服务器IP/console/
健康检查：http://服务器IP/api/health
```

## 1. 验证 Kubernetes 连接

```bash
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml get nodes
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml get ns
```

能看到节点 `k8888s Ready` 即可继续。

## 2. 准备镜像

优先使用离线镜像包，适合客户环境不能联网或不能访问镜像仓库的情况。

```bash
docker load -i newmind-images-latest.tar.gz
docker images | grep newmind
```

如果是单机 k3s，还需要导入到 k3s：

```bash
docker save newmind/hub:latest | sudo k3s ctr images import -
docker save newmind/mcp-host:latest | sudo k3s ctr images import -
sudo k3s ctr images ls | grep newmind
```

如果没有离线包，也可以在源码目录构建：

```bash
cd newmind-ai
docker build -t newmind/hub:latest -f oaphub/Dockerfile .
docker build -t newmind/mcp-host:latest mcp-host
```

## 3. 部署

在源码上一级目录执行：

```bash
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml apply -f newmind-ai/kubernetes-deploy.yaml
```

等待启动：

```bash
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml rollout status statefulset/postgres -n newmind --timeout=180s
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml rollout status deployment/mcp-host -n newmind --timeout=240s
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml rollout status deployment/newmindhub-backend -n newmind --timeout=300s
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml rollout status deployment/nginx-gateway -n newmind --timeout=180s
```

## 4. 验证

```bash
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml get pods -n newmind -o wide
```

正常应看到：

```text
postgres-0                  Running
mcp-host-xxxxx              Running
newmindhub-backend-xxxxx    Running
nginx-gateway-xxxxx         Running
```

浏览器访问：

```text
http://服务器IP/app/
http://服务器IP/console/
http://服务器IP/api/health
```

健康检查正常会返回 `db: ok`。

## 常见问题

查看日志：

```bash
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml logs -n newmind deployment/newmindhub-backend --tail=200
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml logs -n newmind deployment/mcp-host --tail=200
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml logs -n newmind deployment/nginx-gateway --tail=200
```

如果 PVC 一直 `Pending`，把 `kubernetes-deploy.yaml` 里的 `storageClassName: local-path` 改成客户集群实际的 StorageClass。

如果 Hub 日志出现 `Error: P3005`，说明旧数据库已有表但没有 Prisma migration 记录。新数据库一般不会遇到；遇到时可以清空旧数据库后重新部署。

## 清空部署

```bash
kubectl --kubeconfig kubeconfig-62.238.3.54.yaml delete namespace newmind
```

这会删除数据库和持久化数据，确认不要数据后再执行。
