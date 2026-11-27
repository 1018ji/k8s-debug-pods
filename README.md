English | [简体中文](README.zh-CN.md)

# Kubernetes debugging pods

A collection of purpose-built container images and Kubernetes manifests for debugging and troubleshooting applications running in Kubernetes clusters.

## Available Images

| Category | Versions | Image |
|---|---|---|
| Network | - | `network` |
| Java (JDK) | 8, 11, 17, 21, 25 | `java-<version>` |
| Kafka | 3.9, 4.1, 4.4 | `kafka-<version>` |
| MongoDB | 7.0, 8.0, 9.0 | `mongodb-<version>` |
| MySQL | 8.0, 8.4, 9.7 (+ Percona 8.0) | `mysql-<version>` |
| Node.js | 22, 24, 26 | `node-<version>` |
| PostgreSQL | 13, 14, 15 (+ Percona 13) | `postgresql-<version>` |
| Python | 3.11, 3.12, 3.13, 3.14, 3.15 | `python-<version>` |
| Redis | 6.2, 7.4, 8.4 | `redis-<version>` |
| Ruby | 3.3, 3.4, 4.0 | `ruby-<version>` |

Images are published to `ghcr.io/<owner>/k8s-debug-pods/<image>:latest` for `linux/amd64` and `linux/arm64`. The pod name used with `kubectl run` replaces the `.` in the version with `-` (e.g. `mysql-8-0`), because the name is also used as the container name.

## Repository Structure

```
k8s-debug-pods/
├── images/                     # Container image definitions
│   ├── java/                   # Java (JDK) tools
│   │   ├── 8/
│   │   │   └── Dockerfile
│   │   ├── 11/
│   │   │   └── Dockerfile
│   │   ├── 17/
│   │   │   └── Dockerfile
│   │   ├── 21/
│   │   │   └── Dockerfile
│   │   └── 25/
│   │       └── Dockerfile
│   ├── kafka/                  # Kafka client tools
│   │   ├── 3.9/
│   │   │   └── Dockerfile
│   │   ├── 4.1/
│   │   │   └── Dockerfile
│   │   └── 4.4/
│   │       └── Dockerfile
│   ├── mongodb/                # MongoDB client tools
│   │   ├── 7.0/
│   │   │   └── Dockerfile
│   │   ├── 8.0/
│   │   │   └── Dockerfile
│   │   └── 9.0/
│   │       └── Dockerfile
│   ├── mysql/                  # MySQL client tools
│   │   ├── 8.0/
│   │   │   └── Dockerfile
│   │   ├── 8.4/
│   │   │   └── Dockerfile
│   │   └── 9.7/
│   │       └── Dockerfile
│   ├── network/                # Network debugging tools
│   │   └── Dockerfile
│   ├── node/                   # Node.js development tools
│   │   ├── 22/
│   │   │   └── Dockerfile
│   │   ├── 24/
│   │   │   └── Dockerfile
│   │   └── 26/
│   │       └── Dockerfile
│   ├── postgresql/             # PostgreSQL client tools
│   │   ├── 13/
│   │   │   └── Dockerfile
│   │   ├── 14/
│   │   │   └── Dockerfile
│   │   └── 15/
│   │       └── Dockerfile
│   ├── python/                 # Python development tools
│   │   ├── 3.11/
│   │   │   └── Dockerfile
│   │   ├── 3.12/
│   │   │   └── Dockerfile
│   │   ├── 3.13/
│   │   │   └── Dockerfile
│   │   ├── 3.14/
│   │   │   └── Dockerfile
│   │   └── 3.15/
│   │       └── Dockerfile
│   ├── redis/                  # Redis client tools (redis-cli)
│   │   ├── 6.2/
│   │   │   └── Dockerfile
│   │   ├── 7.4/
│   │   │   └── Dockerfile
│   │   └── 8.4/
│   │       └── Dockerfile
│   └── ruby/                   # Ruby development tools
│       ├── 3.3/
│       │   └── Dockerfile
│       ├── 3.4/
│       │   └── Dockerfile
│       └── 4.0/
│           └── Dockerfile
├── pods/                       # Kubernetes pod manifests
│   ├── java/
│   │   ├── 8.yml
│   │   ├── 11.yml
│   │   ├── 17.yml
│   │   ├── 21.yml
│   │   └── 25.yml
│   ├── kafka/
│   │   ├── 3.9.yml
│   │   ├── 4.1.yml
│   │   └── 4.4.yml
│   ├── mongodb/
│   │   ├── 7.0.yml
│   │   ├── 8.0.yml
│   │   └── 9.0.yml
│   ├── mysql/
│   │   ├── 8.0.yml
│   │   ├── 8.4.yml
│   │   ├── 9.7.yml
│   │   └── percona-8.0.yml
│   ├── network.yml
│   ├── node/
│   │   ├── 22.yml
│   │   ├── 24.yml
│   │   └── 26.yml
│   ├── postgresql/
│   │   ├── 13.yml
│   │   ├── 14.yml
│   │   ├── 15.yml
│   │   └── percona-13.yml
│   ├── python/
│   │   ├── 3.11.yml
│   │   ├── 3.12.yml
│   │   ├── 3.13.yml
│   │   ├── 3.14.yml
│   │   └── 3.15.yml
│   ├── redis/
│   │   ├── 6.2.yml
│   │   ├── 7.4.yml
│   │   └── 8.4.yml
│   └── ruby/
│       ├── 3.3.yml
│       ├── 3.4.yml
│       └── 4.0.yml
├── bin/                        # Deployment helper scripts
│   ├── deploy-debug-pod
│   └── cleanup-debug-pods
├── .github/
│   └── workflows/              # CI/CD automation
└── renovate.json               # Automated dependency updates
```

## Available Images

### Network Debug

Network troubleshooting tools for diagnosing connectivity issues.

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/network:latest`

**Source:** `images/network/Dockerfile`

**Installed Tools:**
- `curl` - HTTP client
- `wget` - File downloader
- `dig` / `nslookup` - DNS lookup utilities
- `ping` - ICMP connectivity testing
- `netstat` / `ss` - Network statistics
- `ip` / `ifconfig` - Network interface configuration
- `telnet` - TCP connection testing
- `netcat` - Network utility
- `openssl` - TLS/certificate inspection (`openssl s_client`)
- `jq` - JSON processor
- `traceroute` - Network path tracing
- `socat` - Multipurpose socket relay (TCP/UDP testing, port forwarding)
- `lsof` - List open files and ports

**Usage:**
```bash
kubectl run network --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/network:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/network.yml
kubectl exec -it network-debug-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto network
```

### MySQL Debug

MySQL database client tools for debugging and troubleshooting MySQL databases. These images use the official MySQL client tools matching specific MySQL server versions.

**Note:** These images are based on official MySQL Docker images and provide the exact MySQL client version specified.

#### MySQL 8.0

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/mysql-8.0:latest`

**Source:** `images/mysql/8.0/Dockerfile`

**Client:** MySQL 8.0.46

**Installed Tools:**
- `mysql` - MySQL client (8.0.46)
- `mysqldump` - Database backup utility
- `mysqladmin` - Server administration utility
- `curl` - HTTP client
- `wget` - File downloader

**Usage:**
```bash
kubectl run mysql-8-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-8.0:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/mysql/8.0.yml
kubectl exec -it mysql-debug-8.0-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mysql/8.0
```

Example connection to a MySQL database:
```bash
# Inside the debug pod
mysql -h mysql-service.default.svc.cluster.local -u root -p

# Dump a database
mysqldump -h mysql-service.default.svc.cluster.local -u root -p mydb > backup.sql
```

#### MySQL 8.4

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/mysql-8.4:latest`

**Source:** `images/mysql/8.4/Dockerfile`

**Client:** MySQL 8.4.13

**Installed Tools:**
- `mysql` - MySQL client (8.4.13)
- `mysqldump` - Database backup utility
- `mysqladmin` - Server administration utility
- `curl` - HTTP client
- `wget` - File downloader

**Note:** MySQL 8.4 no longer includes `mysqlshow` as it has been deprecated.

**Usage:**
```bash
kubectl run mysql-8-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-8.4:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/mysql/8.4.yml
kubectl exec -it mysql-debug-8.4-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mysql/8.4
```

#### MySQL 9.7

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/mysql-9.7:latest`

**Source:** `images/mysql/9.7/Dockerfile`

**Client:** MySQL 9.7.4

**Installed Tools:**
- `mysql` - MySQL client (9.7.4)
- `mysqldump` - Database backup utility
- `mysqladmin` - Server administration utility
- `curl` - HTTP client
- `wget` - File downloader

**Usage:**
```bash
kubectl run mysql-9-7 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mysql-9.7:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/mysql/9.7.yml
kubectl exec -it mysql-debug-9.7-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mysql/9.7
```

Example connection to a MySQL database:
```bash
# Inside the debug pod
mysql -h mysql-service.default.svc.cluster.local -u root -p

# Dump a database
mysqldump -h mysql-service.default.svc.cluster.local -u root -p mydb > backup.sql
```

#### MySQL Percona 8.0

**Image:** `percona:8.0.36-28@sha256:1128d56e64711ed65cb0c57041048967ee5875a2167d708d327885fd1f995fa0`

**Source:** External Percona image (not built by this repository)

**Client:** Percona Server 8.0.36-28

**Installed Tools:**
- `mysql` - Percona MySQL client (8.0.36-28)
- `mysqldump` - Database backup utility
- `mysqladmin` - Server administration utility
- `curl` - HTTP client
- `mysqlsh` - MySQL Shell
- `mysqlbinlog` - Binary log utility
- `mysqlcheck` - Table maintenance utility
- Additional Percona-specific tools and utilities

**Usage:**
```bash
kubectl apply -f pods/mysql/percona-8.0.yml
kubectl exec -it mysql-percona-debug-8.0-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mysql/percona-8.0
```

Example connection to a MySQL database:
```bash
# Inside the debug pod
mysql -h mysql-service.default.svc.cluster.local -u root -p

# Dump a database
mysqldump -h mysql-service.default.svc.cluster.local -u root -p mydb > backup.sql
```

**Note:** This pod uses the official Percona Server image with SHA pinning for reproducibility, matching production infrastructure.

### PostgreSQL Debug

PostgreSQL database debugging and development tools for database administration and troubleshooting. Available in multiple PostgreSQL versions.

#### postgresql-13

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/postgresql-13:latest`

**PostgreSQL Version:** 13 (latest patch version)

**Installed Tools:**
- `psql` - PostgreSQL interactive terminal (13.x)
- `pg_dump` - PostgreSQL database backup utility
- `pg_restore` - PostgreSQL database restoration utility
- `pg_isready` - Check PostgreSQL server availability
- `createdb` - Create a PostgreSQL database
- `dropdb` - Remove a PostgreSQL database
- `curl` - HTTP client
- `wget` - File downloader

**Usage:**
```bash
kubectl run postgresql-13 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-13:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/postgresql/13.yml
kubectl exec -it postgresql-debug-13-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto postgresql/13
```

Example connection to a PostgreSQL database:
```bash
# Inside the debug pod
psql -h postgres-service.default.svc.cluster.local -U myuser -d mydb

# Check if PostgreSQL is ready
pg_isready -h postgres-service.default.svc.cluster.local -p 5432

# Dump a database
pg_dump -h postgres-service.default.svc.cluster.local -U myuser mydb > backup.sql

# Restore a database
pg_restore -h postgres-service.default.svc.cluster.local -U myuser -d mydb backup.sql
```

#### postgresql-14

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/postgresql-14:latest`

**PostgreSQL Version:** 14 (latest patch version)

**Installed Tools:**
- `psql` - PostgreSQL interactive terminal (14.x)
- `pg_dump` - PostgreSQL database backup utility
- `pg_restore` - PostgreSQL database restoration utility
- `pg_isready` - Check PostgreSQL server availability
- `createdb` - Create a PostgreSQL database
- `dropdb` - Remove a PostgreSQL database
- `curl` - HTTP client
- `wget` - File downloader

**Usage:**
```bash
kubectl run postgresql-14 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-14:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/postgresql/14.yml
kubectl exec -it postgresql-debug-14-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto postgresql/14
```

#### postgresql-15

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/postgresql-15:latest`

**PostgreSQL Version:** 15 (latest patch version)

**Installed Tools:**
- `psql` - PostgreSQL interactive terminal (15.x)
- `pg_dump` - PostgreSQL database backup utility
- `pg_restore` - PostgreSQL database restoration utility
- `pg_isready` - Check PostgreSQL server availability
- `createdb` - Create a PostgreSQL database
- `dropdb` - Remove a PostgreSQL database
- `curl` - HTTP client
- `wget` - File downloader

**Usage:**
```bash
kubectl run postgresql-15 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/postgresql-15:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/postgresql/15.yml
kubectl exec -it postgresql-debug-15-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto postgresql/15
```

#### PostgreSQL Percona 13

**Image:** `percona/percona-postgresql-operator:2.5.0-ppg13-postgres`

**Source:** External Percona PostgreSQL Operator image (not built by this repository)

**PostgreSQL Version:** 13 (Percona PostgreSQL)

**Installed Tools:**
- `psql` - PostgreSQL interactive terminal (13.16 - Percona Distribution)
- `pg_dump` - PostgreSQL database backup utility
- `pg_restore` - PostgreSQL database restoration utility
- `pg_isready` - Check PostgreSQL server availability
- `createdb` - Create a PostgreSQL database
- `dropdb` - Remove a PostgreSQL database
- `curl` - HTTP client
- `pgbackrest` - Backup and restore utility
- `pg_repack` - Remove bloat from tables and indexes
- `pg_basebackup` - Base backup utility
- Additional Percona-specific PostgreSQL tools and utilities

**Usage:**
```bash
kubectl apply -f pods/postgresql/percona-13.yml
kubectl exec -it postgresql-percona-debug-13-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto postgresql/percona-13
```

Example connection to a PostgreSQL database:
```bash
# Inside the debug pod
psql -h postgres-service.default.svc.cluster.local -U myuser -d mydb

# Check if PostgreSQL is ready
pg_isready -h postgres-service.default.svc.cluster.local -p 5432

# Dump a database
pg_dump -h postgres-service.default.svc.cluster.local -U myuser mydb > backup.sql

# Restore a database
pg_restore -h postgres-service.default.svc.cluster.local -U myuser -d mydb backup.sql
```

**Note:** This pod uses the Percona PostgreSQL Operator image, matching production infrastructure for Percona PostgreSQL deployments.

### Java Debug

Java (JDK) tools for debugging JVM applications, including thread and heap diagnostics. Available in all LTS versions still in common use (8, 11, 17, 21, 25). Based on the official Eclipse Temurin images.

#### java-8

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/java-8:latest`

**Source:** `images/java/8/Dockerfile` (based on the official `eclipse-temurin:8-jdk` image)

**Java Version:** 8.x

**Installed Tools:**
- `java` / `javac` - Java runtime and compiler (JDK 8)
- `jcmd`, `jstack`, `jmap` - JVM diagnostics (thread dumps, heap dumps)
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor

**Usage:**
```bash
kubectl run java-8 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-8:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/java/8.yml
kubectl exec -it java-debug-8-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto java/8
```

#### java-11

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/java-11:latest`

**Source:** `images/java/11/Dockerfile` (based on the official `eclipse-temurin:11-jdk` image)

**Java Version:** 11.x

**Installed Tools:**
- `java` / `javac` - Java runtime and compiler (JDK 11)
- `jcmd`, `jstack`, `jmap` - JVM diagnostics (thread dumps, heap dumps)
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor

**Usage:**
```bash
kubectl run java-11 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-11:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/java/11.yml
kubectl exec -it java-debug-11-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto java/11
```

#### java-17

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/java-17:latest`

**Source:** `images/java/17/Dockerfile` (based on the official `eclipse-temurin:17-jdk` image)

**Java Version:** 17.x

**Installed Tools:**
- `java` / `javac` - Java runtime and compiler (JDK 17)
- `jcmd`, `jstack`, `jmap` - JVM diagnostics (thread dumps, heap dumps)
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor

**Usage:**
```bash
kubectl run java-17 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-17:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/java/17.yml
kubectl exec -it java-debug-17-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto java/17
```

#### java-21

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/java-21:latest`

**Source:** `images/java/21/Dockerfile` (based on the official `eclipse-temurin:21-jdk` image)

**Java Version:** 21.x

**Installed Tools:**
- `java` / `javac` - Java runtime and compiler (JDK 21)
- `jcmd`, `jstack`, `jmap` - JVM diagnostics (thread dumps, heap dumps)
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor

**Usage:**
```bash
kubectl run java-21 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-21:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/java/21.yml
kubectl exec -it java-debug-21-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto java/21
```

#### java-25

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/java-25:latest`

**Source:** `images/java/25/Dockerfile` (based on the official `eclipse-temurin:25-jdk` image)

**Java Version:** 25.x

**Installed Tools:**
- `java` / `javac` - Java runtime and compiler (JDK 25)
- `jcmd`, `jstack`, `jmap` - JVM diagnostics (thread dumps, heap dumps)
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor

**Usage:**
```bash
kubectl run java-25 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/java-25:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/java/25.yml
kubectl exec -it java-debug-25-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto java/25
```

### Kafka Debug

Kafka client tools for inspecting topics, consumer groups and lag. Based on the official `apache/kafka` images (Alpine) with the server entrypoint removed; no broker is started. The Kafka CLI scripts are on `PATH`.

#### kafka-3.9

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/kafka-3.9:latest`

**Source:** `images/kafka/3.9/Dockerfile` (based on the official `apache/kafka` image)

**Kafka Version:** 3.9.x

**Installed Tools:**
- `kafka-topics.sh`, `kafka-console-consumer.sh`, `kafka-console-producer.sh`, `kafka-consumer-groups.sh`, ... - Official Kafka CLI scripts (on `PATH`)
- `kcat` - Lightweight Kafka producer/consumer
- `bash`, `curl` / `wget`

**Usage:**
```bash
kubectl run kafka-3-9 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-3.9:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/kafka/3.9.yml
kubectl exec -it kafka-debug-3.9-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto kafka/3.9
```

#### kafka-4.1

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/kafka-4.1:latest`

**Source:** `images/kafka/4.1/Dockerfile` (based on the official `apache/kafka` image)

**Kafka Version:** 4.1.x

**Installed Tools:**
- `kafka-topics.sh`, `kafka-console-consumer.sh`, `kafka-console-producer.sh`, `kafka-consumer-groups.sh`, ... - Official Kafka CLI scripts (on `PATH`)
- `kcat` - Lightweight Kafka producer/consumer
- `bash`, `curl` / `wget`

**Usage:**
```bash
kubectl run kafka-4-1 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-4.1:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/kafka/4.1.yml
kubectl exec -it kafka-debug-4.1-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto kafka/4.1
```

#### kafka-4.4

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/kafka-4.4:latest`

**Source:** `images/kafka/4.4/Dockerfile` (based on the official `apache/kafka` image)

**Kafka Version:** 4.4.x

**Installed Tools:**
- `kafka-topics.sh`, `kafka-console-consumer.sh`, `kafka-console-producer.sh`, `kafka-consumer-groups.sh`, ... - Official Kafka CLI scripts (on `PATH`)
- `kcat` - Lightweight Kafka producer/consumer
- `bash`, `curl` / `wget`

**Usage:**
```bash
kubectl run kafka-4-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/kafka-4.4:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/kafka/4.4.yml
kubectl exec -it kafka-debug-4.4-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto kafka/4.4
```

### MongoDB Debug

MongoDB client tools. Based on the official `mongo` images with the `mongod` entrypoint removed; no server is started.

#### mongodb-7.0

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/mongodb-7.0:latest`

**Source:** `images/mongodb/7.0/Dockerfile` (based on the official `mongo:7.0` image)

**MongoDB Version:** 7.0.x

**Installed Tools:**
- `mongosh` - MongoDB Shell
- `mongodump` / `mongorestore` - Backup and restore utilities
- `curl` / `wget` - HTTP clients

**Usage:**
```bash
kubectl run mongodb-7-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-7.0:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/mongodb/7.0.yml
kubectl exec -it mongodb-debug-7.0-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mongodb/7.0
```

#### mongodb-8.0

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/mongodb-8.0:latest`

**Source:** `images/mongodb/8.0/Dockerfile` (based on the official `mongo:8.0` image)

**MongoDB Version:** 8.0.x

**Installed Tools:**
- `mongosh` - MongoDB Shell
- `mongodump` / `mongorestore` - Backup and restore utilities
- `curl` / `wget` - HTTP clients

**Usage:**
```bash
kubectl run mongodb-8-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-8.0:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/mongodb/8.0.yml
kubectl exec -it mongodb-debug-8.0-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mongodb/8.0
```

#### mongodb-9.0

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/mongodb-9.0:latest`

**Source:** `images/mongodb/9.0/Dockerfile` (based on the official `mongo:9.0` image)

**MongoDB Version:** 9.0.x

**Installed Tools:**
- `mongosh` - MongoDB Shell
- `mongodump` / `mongorestore` - Backup and restore utilities
- `curl` / `wget` - HTTP clients

**Usage:**
```bash
kubectl run mongodb-9-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/mongodb-9.0:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/mongodb/9.0.yml
kubectl exec -it mongodb-debug-9.0-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto mongodb/9.0
```

### Node.js Debug

Node.js development and debugging tools. Available in the currently supported LTS versions.

#### node-22

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/node-22:latest`

**Source:** `images/node/22/Dockerfile` (based on the official `node:22-slim` image)

**Node.js Version:** 22.x

**Installed Tools:**
- `node` - Node.js runtime (22.x)
- `npm` - Package manager
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential`, `python3` - Build tools (for native addons / node-gyp)

**Usage:**
```bash
kubectl run node-22 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-22:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/node/22.yml
kubectl exec -it node-debug-22-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto node/22
```

#### node-24

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/node-24:latest`

**Source:** `images/node/24/Dockerfile` (based on the official `node:24-slim` image)

**Node.js Version:** 24.x

**Installed Tools:**
- `node` - Node.js runtime (24.x)
- `npm` - Package manager
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential`, `python3` - Build tools (for native addons / node-gyp)

**Usage:**
```bash
kubectl run node-24 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-24:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/node/24.yml
kubectl exec -it node-debug-24-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto node/24
```

#### node-26

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/node-26:latest`

**Source:** `images/node/26/Dockerfile` (based on the official `node:26-slim` image)

**Node.js Version:** 26.x

**Installed Tools:**
- `node` - Node.js runtime (26.x)
- `npm` - Package manager
- `git` - Version control
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential`, `python3` - Build tools (for native addons / node-gyp)

**Usage:**
```bash
kubectl run node-26 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/node-26:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/node/26.yml
kubectl exec -it node-debug-26-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto node/26
```

### Python Debug

Python development and debugging tools for working with Python applications. Available in all currently supported Python versions (3.10 reached end of life on 2026-10-01 and is not provided).

#### python-3.11

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/python-3.11:latest`

**Source:** `images/python/3.11/Dockerfile` (based on the official `python:3.11-slim` image)

**Python Version:** 3.11.x

**Installed Tools:**
- `python` - Python interpreter (3.11.x)
- `pip` - Python package manager
- `venv` - Virtual environments (`python -m venv`)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native package builds)
- Development libraries: `libssl-dev`, `libffi-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run python-3-11 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.11:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/python/3.11.yml
kubectl exec -it python-debug-3.11-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto python/3.11
```

#### python-3.12

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/python-3.12:latest`

**Source:** `images/python/3.12/Dockerfile` (based on the official `python:3.12-slim` image)

**Python Version:** 3.12.x

**Installed Tools:**
- `python` - Python interpreter (3.12.x)
- `pip` - Python package manager
- `venv` - Virtual environments (`python -m venv`)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native package builds)
- Development libraries: `libssl-dev`, `libffi-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run python-3-12 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.12:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/python/3.12.yml
kubectl exec -it python-debug-3.12-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto python/3.12
```

#### python-3.13

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/python-3.13:latest`

**Source:** `images/python/3.13/Dockerfile` (based on the official `python:3.13-slim` image)

**Python Version:** 3.13.x

**Installed Tools:**
- `python` - Python interpreter (3.13.x)
- `pip` - Python package manager
- `venv` - Virtual environments (`python -m venv`)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native package builds)
- Development libraries: `libssl-dev`, `libffi-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run python-3-13 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.13:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/python/3.13.yml
kubectl exec -it python-debug-3.13-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto python/3.13
```

#### python-3.14

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/python-3.14:latest`

**Source:** `images/python/3.14/Dockerfile` (based on the official `python:3.14-slim` image)

**Python Version:** 3.14.x

**Installed Tools:**
- `python` - Python interpreter (3.14.x)
- `pip` - Python package manager
- `venv` - Virtual environments (`python -m venv`)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native package builds)
- Development libraries: `libssl-dev`, `libffi-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run python-3-14 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.14:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/python/3.14.yml
kubectl exec -it python-debug-3.14-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto python/3.14
```

#### python-3.15

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/python-3.15:latest`

**Source:** `images/python/3.15/Dockerfile` (based on the official `python:3.15-slim` image)

**Python Version:** 3.15.x

**Installed Tools:**
- `python` - Python interpreter (3.15.x)
- `pip` - Python package manager
- `venv` - Virtual environments (`python -m venv`)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native package builds)
- Development libraries: `libssl-dev`, `libffi-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run python-3-15 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/python-3.15:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/python/3.15.yml
kubectl exec -it python-debug-3.15-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto python/3.15
```

### Redis Debug

Redis client tools for debugging and troubleshooting Redis instances. These images are based on the official Redis images (so `redis-cli` matches the chosen version exactly) with the `redis-server` entrypoint removed. They contain client tools only; no Redis server is started.

**Tip:** `redis-cli` is backward compatible, so pick the version closest to your server (or the newest one) if there is no exact match.

#### redis-6.2

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/redis-6.2:latest`

**Source:** `images/redis/6.2/Dockerfile` (based on the official `redis:6.2-bookworm` image)

**Client:** Redis 6.2.x

**Installed Tools:**
- `redis-cli` - Redis command line client (6.2.x)
- `redis-benchmark` - Redis benchmarking utility
- `curl` / `wget` - HTTP clients

**Usage:**
```bash
kubectl run redis-6-2 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-6.2:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/redis/6.2.yml
kubectl exec -it redis-debug-6.2-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto redis/6.2
```

#### redis-7.4

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/redis-7.4:latest`

**Source:** `images/redis/7.4/Dockerfile` (based on the official `redis:7.4-bookworm` image)

**Client:** Redis 7.4.x

**Installed Tools:**
- `redis-cli` - Redis command line client (7.4.x)
- `redis-benchmark` - Redis benchmarking utility
- `curl` / `wget` - HTTP clients

**Usage:**
```bash
kubectl run redis-7-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-7.4:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/redis/7.4.yml
kubectl exec -it redis-debug-7.4-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto redis/7.4
```

#### redis-8.4

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/redis-8.4:latest`

**Source:** `images/redis/8.4/Dockerfile` (based on the official `redis:8.4-bookworm` image)

**Client:** Redis 8.4.x

**Installed Tools:**
- `redis-cli` - Redis command line client (8.4.x)
- `redis-benchmark` - Redis benchmarking utility
- `curl` / `wget` - HTTP clients

**Usage:**
```bash
kubectl run redis-8-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/redis-8.4:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/redis/8.4.yml
kubectl exec -it redis-debug-8.4-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto redis/8.4
```

Example connection to a Redis instance:
```bash
# Inside the debug pod
redis-cli -h redis-service.default.svc.cluster.local -p 6379

# With password / TLS
redis-cli -h redis-service.default.svc.cluster.local -a "$REDIS_PASSWORD"
redis-cli -h redis-service.default.svc.cluster.local --tls

# Quick checks
redis-cli -h redis-service.default.svc.cluster.local ping
redis-cli -h redis-service.default.svc.cluster.local info memory
redis-cli -h redis-service.default.svc.cluster.local --bigkeys
```

### Ruby Debug

Ruby development and debugging tools for working with Ruby applications. Available in multiple Ruby versions.

#### ruby-3.3

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/ruby-3.3:latest`

**Ruby Version:** 3.3.x

**Installed Tools:**
- `ruby` - Ruby interpreter (3.3.x)
- `irb` - Interactive Ruby shell (1.13.1)
- `gem` - Ruby package manager (3.5.22)
- `bundler` - Ruby dependency manager (2.5.22)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native gem extensions)
- Development libraries: `libssl-dev`, `libreadline-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run ruby-3-3 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-3.3:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/ruby/3.3.yml
kubectl exec -it ruby-debug-3.3-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto ruby/3.3
```

#### ruby-3.4

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/ruby-3.4:latest`

**Ruby Version:** 3.4.x

**Installed Tools:**
- `ruby` - Ruby interpreter (3.4.x)
- `irb` - Interactive Ruby shell (1.14.3)
- `gem` - Ruby package manager (3.6.9)
- `bundler` - Ruby dependency manager (2.6.9)
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native gem extensions)
- Development libraries: `libssl-dev`, `libreadline-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run ruby-3-4 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-3.4:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/ruby/3.4.yml
kubectl exec -it ruby-debug-3.4-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto ruby/3.4
```

#### ruby-4.0

**Image:** `ghcr.io/c-gerke/k8s-debug-pods/ruby-4.0:latest`

**Ruby Version:** 4.0.x

**Installed Tools:**
- `ruby` - Ruby interpreter (4.0.x)
- `irb` - Interactive Ruby shell
- `gem` - Ruby package manager
- `bundler` - Ruby dependency manager
- `git` - Version control (for fetching dependencies)
- `curl` / `wget` - HTTP clients
- `vim` - Text editor
- `build-essential` - C compiler and build tools (for native gem extensions)
- Development libraries: `libssl-dev`, `libreadline-dev`, `zlib1g-dev`

**Usage:**
```bash
kubectl run ruby-4-0 --rm -it \
  --image=ghcr.io/c-gerke/k8s-debug-pods/ruby-4.0:latest \
  --restart=Never \
  -- /bin/bash
```

Or apply the pod manifest directly:
```bash
kubectl apply -f pods/ruby/4.0.yml
kubectl exec -it ruby-debug-4.0-pod -- /bin/bash
```

Or using the deployment script:
```bash
./bin/deploy-debug-pod --auto ruby/4.0
```

### Deployment Scripts

For easier deployment with intelligent resource allocation, use the provided scripts:

```bash
# Deploy to specific context and namespace
./bin/deploy-debug-pod -c my-context -n my-namespace network

# Deploy and automatically exec into the pod
./bin/deploy-debug-pod --auto postgresql/15

# Override resources (useful for constrained environments)
./bin/deploy-debug-pod -m 256Mi -e 256Mi mysql/8.0

# List all debug pods in a namespace
./bin/cleanup-debug-pods -n my-namespace

# Clean up all debug pods
./bin/cleanup-debug-pods -n my-namespace --all
```

The deployment script:
- Automatically calculates appropriate resource allocations based on namespace quotas
- Uses pod manifests as templates (maintains volumes, commands, etc.)
- Steps up in 64Mi increments from 128Mi default
- Leaves 20% buffer for other pods in the namespace
- Caps at 1Gi maximum regardless of quota
- Supports manual resource overrides
- Safe by default: Won't recreate existing pods (use --force to recreate)

See [bin/README.md](bin/README.md) for detailed usage and examples.

## Adding New Debug Images

### Building Custom Images

1. Create a new directory under `images/` organized by category and version:
   ```bash
   mkdir -p images/category/version
   # Example: images/redis/7.0
   ```

2. Add a `Dockerfile` in that directory:
   ```bash
   touch images/category/version/Dockerfile
   # Example: images/redis/7.0/Dockerfile
   ```

3. Build your Dockerfile following these guidelines:
   - Use `debian:bookworm-slim` as base for consistency
   - Install only necessary tools
   - Clean up apt cache to minimize image size
   - Set appropriate CMD or ENTRYPOINT

4. Create a corresponding pod manifest in `pods/`:
   ```bash
   mkdir -p pods/category
   touch pods/category/version.yml
   # Example: pods/redis/7.0.yml
   ```

5. Update the manifest to reference the correct image:
   ```yaml
   image: ghcr.io/c-gerke/k8s-debug-pods/category-version:latest
   imagePullPolicy: Always
   # Example: ghcr.io/c-gerke/k8s-debug-pods/redis-7.0:latest
   ```

6. Add tests to `.github/workflows/build-images.yml` for the new image

7. Commit and push the changes:
   ```bash
   git add images/category/ pods/category/
   git commit -m "Add category/version debug image"
   git push
   ```

8. GitHub Actions will automatically build and push the image to:
   ```
   ghcr.io/c-gerke/k8s-debug-pods/category-version:latest
   ```

### Using External Images

You can also create pod manifests that use external images directly (e.g., Percona, Redis official images) without building custom images:

1. Create a pod manifest in `pods/`:
   ```bash
   mkdir -p pods/category
   touch pods/category/external-version.yml
   # Example: pods/mysql/percona-8.0.yml
   ```

2. Reference the external image directly:
   ```yaml
   image: percona:8.0.36-28@sha256:1128d56e64711ed65cb0c57041048967ee5875a2167d708d327885fd1f995fa0
   imagePullPolicy: Always
   # Use SHA pinning for production images
   ```

3. Update documentation with the external image details

4. Commit and push:
   ```bash
   git add pods/category/
   git commit -m "Add category/external-version pod using external image"
   git push
   ```

This approach is useful when you want to match production infrastructure exactly (e.g., using Percona images that match your database servers).

## CI/CD Pipeline

### Automated Image Builds

When a Dockerfile is modified in the `images/` directory:
1. GitHub Actions detects the change
2. Builds the affected image(s) using Docker Buildx
3. **Runs comprehensive tests** to verify all tools work correctly
4. Tags with multiple formats (latest, branch name, full git commit hash)
5. Pushes to GitHub Container Registry (ghcr.io) only if tests pass
6. Pushes multi-arch images (linux/amd64 + linux/arm64)

### Automated Testing

Every image is tested before being pushed to ensure quality:

- **Common tests:** Verify bash and basic functionality
- **Tool-specific tests:** Validate all documented tools work correctly
- **Version verification:** Ensure correct versions are installed (e.g., PostgreSQL 15.x, Ruby 3.4.x, MySQL 8.0.x)
- **Fail-fast:** Build fails immediately if any test fails

Example tests for postgresql-15:
- PostgreSQL 15.x version verification
- psql, pg_dump, pg_restore, pg_isready functionality
- curl and wget availability

Example tests for mysql/8.0:
- MySQL 8.0.x version verification
- mysql, mysqldump, mysqladmin functionality
- curl and wget availability

Example tests for java/21:
- Java 21 version verification
- java, javac, jcmd, jstack, jmap availability
- git, curl, wget and vim availability

Example tests for kafka/4.4:
- Kafka 4.4.x version verification
- Kafka CLI scripts and kcat functionality
- kafka-server entrypoint is overridden (bash starts)

Example tests for python/3.13:
- Python 3.13.x version verification
- python, pip, venv, git, gcc functionality
- curl, wget and vim availability

Example tests for redis/7.4:
- redis-cli 7.4.x version verification
- redis-cli, redis-benchmark functionality
- curl and wget availability
- redis-server entrypoint is overridden (bash starts)

This testing framework enables safe auto-merging of dependency updates. See [.github/TESTING.md](.github/TESTING.md) for details.

### Dependency Updates

Renovate automatically:
- Monitors base images in all Dockerfiles
- Creates PRs for updates
- **Auto-merges minor and patch version updates** (after tests pass)
- Requires manual approval for major version updates
- Tests ensure no breaking changes reach production

## Requirements

### For Using Images
- Kubernetes cluster with appropriate RBAC permissions
- Access to pull from GitHub Container Registry (public by default)

### For Deployment Scripts
- `kubectl` configured with cluster access
- `yq` YAML processor (install with `brew install yq` on macOS)

## Local Development

To build and test images locally:

```bash
cd images/network
docker build -t network:local .
docker run --rm -it network:local
```

## Contributing

When adding new images:
- Keep images focused on specific debugging tasks
- Document installed tools in this README
- Follow Debian bookworm-slim base image convention
- Optimize for size by cleaning up package manager caches
