[English](README.md) | 简体中文

# Kubernetes 调试 Pod

各类调试镜像的创建命令。每个版本有两种用法，二选一：
- **方式一**：临时进入，退出 shell 后 Pod 自动删除。
- **方式二**：Pod 保留（1 小时后 `sleep` 结束），可以反复 `kubectl exec` 进入。用完记得 `kubectl delete pod <名字>`。

**命名说明：** `kubectl run` 的名字会同时用作 Pod 名和容器名，容器名不能包含 `.`，所以名字里的版本号要把 `.` 换成 `-`（例如 `mysql-8-0`）。镜像名不受影响，仍然保留 `.`（例如 `mysql-8.0`）。


## Network

### network

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run network --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/network:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run network \
  --image=ghcr.io/c-gerke/k8s-debug-pods/network:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it network -- /bin/bash
```

## MySQL

### mysql-8.0

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mysql-8-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-8.0:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mysql-8-0 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-8.0:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mysql-8-0 -- /bin/bash
```

### mysql-8.4

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mysql-8-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-8.4:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mysql-8-4 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-8.4:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mysql-8-4 -- /bin/bash
```

### mysql-9.7

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mysql-9-7 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-9.7:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mysql-9-7 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-9.7:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mysql-9-7 -- /bin/bash
```

### mysql-percona-8.0

外部 Percona 镜像（不是本仓库构建的）。

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mysql-percona-8-0 --rm -it \
  --image=percona:8.0.36-28@sha256:1128d56e64711ed65cb0c57041048967ee5875a2167d708d327885fd1f995fa0 \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mysql-percona-8-0 \
  --image=percona:8.0.36-28@sha256:1128d56e64711ed65cb0c57041048967ee5875a2167d708d327885fd1f995fa0 \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mysql-percona-8-0 -- /bin/bash
```

## PostgreSQL

### postgresql-13

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run postgresql-13 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-13:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run postgresql-13 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-13:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it postgresql-13 -- /bin/bash
```

### postgresql-14

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run postgresql-14 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-14:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run postgresql-14 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-14:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it postgresql-14 -- /bin/bash
```

### postgresql-15

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run postgresql-15 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-15:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run postgresql-15 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-15:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it postgresql-15 -- /bin/bash
```

### postgresql-percona-13

外部 Percona 镜像（不是本仓库构建的）。

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run postgresql-percona-13 --rm -it \
  --image=percona/percona-postgresql-operator:2.5.0-ppg13-postgres \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run postgresql-percona-13 \
  --image=percona/percona-postgresql-operator:2.5.0-ppg13-postgres \
  --restart=Never \
  -- sleep 3600
kubectl exec -it postgresql-percona-13 -- /bin/bash
```

## Python

### python-3.11

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run python-3-11 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.11:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run python-3-11 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.11:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it python-3-11 -- /bin/bash
```

### python-3.12

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run python-3-12 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.12:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run python-3-12 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.12:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it python-3-12 -- /bin/bash
```

### python-3.13

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run python-3-13 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.13:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run python-3-13 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.13:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it python-3-13 -- /bin/bash
```

### python-3.14

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run python-3-14 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.14:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run python-3-14 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.14:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it python-3-14 -- /bin/bash
```

### python-3.15

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run python-3-15 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.15:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run python-3-15 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.15:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it python-3-15 -- /bin/bash
```

## Redis

### redis-6.2

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run redis-6-2 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-6.2:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run redis-6-2 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-6.2:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it redis-6-2 -- /bin/bash
```

### redis-7.4

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run redis-7-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-7.4:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run redis-7-4 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-7.4:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it redis-7-4 -- /bin/bash
```

### redis-8.4

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run redis-8-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-8.4:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run redis-8-4 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-8.4:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it redis-8-4 -- /bin/bash
```

## Ruby

### ruby-3.3

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run ruby-3-3 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-3.3:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run ruby-3-3 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-3.3:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it ruby-3-3 -- /bin/bash
```

### ruby-3.4

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run ruby-3-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-3.4:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run ruby-3-4 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-3.4:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it ruby-3-4 -- /bin/bash
```

### ruby-4.0

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run ruby-4-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-4.0:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run ruby-4-0 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-4.0:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it ruby-4-0 -- /bin/bash
```
