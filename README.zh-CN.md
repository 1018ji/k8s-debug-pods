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

## Java

### java-8

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run java-8 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-8:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run java-8 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-8:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it java-8 -- /bin/bash
```

### java-11

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run java-11 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-11:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run java-11 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-11:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it java-11 -- /bin/bash
```

### java-17

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run java-17 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-17:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run java-17 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-17:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it java-17 -- /bin/bash
```

### java-21

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run java-21 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-21:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run java-21 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-21:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it java-21 -- /bin/bash
```

### java-25

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run java-25 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-25:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run java-25 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-25:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it java-25 -- /bin/bash
```

## Kafka

### kafka-3.9

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run kafka-3-9 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-3.9:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run kafka-3-9 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-3.9:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it kafka-3-9 -- /bin/bash
```

### kafka-4.1

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run kafka-4-1 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-4.1:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run kafka-4-1 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-4.1:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it kafka-4-1 -- /bin/bash
```

### kafka-4.4

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run kafka-4-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-4.4:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run kafka-4-4 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-4.4:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it kafka-4-4 -- /bin/bash
```

## MongoDB

### mongodb-7.0

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mongodb-7-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-7.0:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mongodb-7-0 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-7.0:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mongodb-7-0 -- /bin/bash
```

### mongodb-8.0

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mongodb-8-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-8.0:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mongodb-8-0 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-8.0:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mongodb-8-0 -- /bin/bash
```

### mongodb-9.0

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run mongodb-9-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-9.0:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run mongodb-9-0 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-9.0:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it mongodb-9-0 -- /bin/bash
```

## Node.js

### node-22

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run node-22 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-22:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run node-22 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-22:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it node-22 -- /bin/bash
```

### node-24

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run node-24 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-24:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run node-24 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-24:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it node-24 -- /bin/bash
```

### node-26

```bash
# 方式一：临时进入，退出后 Pod 自动删除
kubectl run node-26 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-26:latest \
  --restart=Never \
  -- /bin/bash

# 方式二：保留 Pod，再用 exec 进入
kubectl run node-26 \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-26:latest \
  --restart=Never \
  -- sleep 3600
kubectl exec -it node-26 -- /bin/bash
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
