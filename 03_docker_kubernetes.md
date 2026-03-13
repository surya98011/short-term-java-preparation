# 🐳 Docker & ☸️ Kubernetes — Complete Interview Guide

> **For**: Senior Backend Developer (7+ yrs)  
> **Coverage**: Concepts, Commands, Architecture, Real-World Scenarios

---

# PART 1: DOCKER

---

## 📌 Section 1: Docker Fundamentals

### Q1. What is Docker? How is it different from a Virtual Machine?

**Docker** is a platform for packaging, distributing, and running applications inside lightweight, isolated containers.

```
┌──────────────────────────────┐    ┌──────────────────────────────┐
│     Virtual Machine          │    │        Docker Container       │
│ ┌────────┐ ┌────────┐       │    │ ┌────────┐ ┌────────┐       │
│ │ App A  │ │ App B  │       │    │ │ App A  │ │ App B  │       │
│ ├────────┤ ├────────┤       │    │ ├────────┤ ├────────┤       │
│ │ Libs   │ │ Libs   │       │    │ │ Libs   │ │ Libs   │       │
│ ├────────┤ ├────────┤       │    │ └────────┘ └────────┘       │
│ │Guest OS│ │Guest OS│       │    │        Docker Engine          │
│ └────────┘ └────────┘       │    ├──────────────────────────────┤
│      Hypervisor              │    │         Host OS               │
├──────────────────────────────┤    ├──────────────────────────────┤
│      Host OS                 │    │        Hardware               │
├──────────────────────────────┤    └──────────────────────────────┘
│      Hardware                │
└──────────────────────────────┘
         ~GB, minutes                    ~MB, seconds
```

| Aspect | VM | Docker Container |
|---|---|---|
| Size | GBs | MBs |
| Boot time | Minutes | Seconds |
| OS | Full Guest OS | Shares Host kernel |
| Isolation | Hardware-level | Process-level |
| Performance | Overhead | Near-native |

---

### Q2. What is a Docker Image vs Container?

- **Image**: A read-only template with the application and its dependencies (like a class in Java)
- **Container**: A running instance of an image (like an object created from that class)

```java
// Analogy
DockerImage image = DockerImage.build("Dockerfile"); // immutable blueprint
Container c1 = image.run();  // instance 1
Container c2 = image.run();  // instance 2
```

---

### Q3. What is a Dockerfile? Explain each instruction.

```dockerfile
# 1. Base image — starting point
FROM eclipse-temurin:21-jre-alpine

# 2. Set working directory inside container
WORKDIR /app

# 3. Copy dependency file first (for layer caching)
COPY target/myapp.jar app.jar

# 4. Expose port (documentation only — doesn't actually publish)
EXPOSE 8080

# 5. Environment variable
ENV SPRING_PROFILES_ACTIVE=prod

# 6. Health check
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

# 7. Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Key Instructions Explained:**

| Instruction | Purpose |
|---|---|
| `FROM` | Base image to build from |
| `WORKDIR` | Set working directory |
| `COPY` / `ADD` | Copy files into image |
| `RUN` | Execute command during BUILD |
| `CMD` | Default command when container starts (can be overridden) |
| `ENTRYPOINT` | Fixed command when container starts (cannot be overridden easily) |
| `ENV` | Set environment variable |
| `EXPOSE` | Document which port the app uses |
| `ARG` | Build-time variable |
| `VOLUME` | Create mount point for persistent data |

---

### Q4. What is Docker layer caching? How to optimize it?

Each Dockerfile instruction creates a **layer**. Docker caches layers and only rebuilds from the first changed layer.

```dockerfile
# ❌ BAD — any code change invalidates dependency cache
COPY . /app
RUN mvn package

# ✅ GOOD — dependencies cached separately
COPY pom.xml /app/
RUN mvn dependency:go-offline    # cached unless pom.xml changes
COPY src /app/src
RUN mvn package -DskipTests     # only this rebuilds on code change
```

---

### Q5. Multi-stage builds — reduce image size

```dockerfile
# Stage 1: BUILD
FROM eclipse-temurin:21-jdk AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: RUN (only JRE, no build tools)
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Result**: Image goes from ~600MB (with JDK + Maven) to ~150MB (JRE-alpine only).

---

### Q6. Essential Docker Commands

```bash
# Build
docker build -t myapp:1.0 .
docker build -t myapp:1.0 --no-cache .     # skip cache

# Run
docker run -d -p 8080:8080 --name my-api myapp:1.0
docker run -d -p 8080:8080 -e DB_URL=jdbc:... myapp:1.0   # with env var
docker run -d -v /host/data:/container/data myapp:1.0      # with volume

# Inspect
docker ps                    # running containers
docker ps -a                 # all containers (including stopped)
docker logs my-api           # view logs
docker logs -f my-api        # follow logs (tail)
docker exec -it my-api bash  # shell into container
docker inspect my-api        # detailed JSON info

# Manage
docker stop my-api
docker start my-api
docker restart my-api
docker rm my-api             # remove container
docker rmi myapp:1.0         # remove image

# Cleanup
docker system prune -a       # remove ALL unused resources
docker volume prune           # remove unused volumes
```

---

### Q7. Docker Compose — multi-container applications

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/inventory
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=secret
      - SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092
    depends_on:
      db:
        condition: service_healthy
      kafka:
        condition: service_started
    networks:
      - backend

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: inventory
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    depends_on:
      - zookeeper
    networks:
      - backend

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
    driver: bridge
```

```bash
docker compose up -d          # start all services
docker compose down            # stop and remove
docker compose logs -f app     # follow app logs
docker compose ps              # list services
docker compose exec app bash   # shell into app
```

---

### Q8. Docker Networking — how do containers talk to each other?

```
┌─────────────────── Bridge Network ───────────────────┐
│                                                       │
│  ┌──────────┐    ┌──────────┐    ┌──────────────┐   │
│  │   App    │───▶│    DB    │    │    Kafka     │   │
│  │ :8080    │    │ :5432    │    │    :9092     │   │
│  └──────────┘    └──────────┘    └──────────────┘   │
│                                                       │
│  Containers can reach each other by SERVICE NAME     │
│  e.g., app connects to "db:5432"                     │
└───────────────────────────────────────────────────────┘
```

| Network Type | Purpose |
|---|---|
| `bridge` | Default. Containers on same bridge can communicate |
| `host` | Container shares host's network (no port mapping needed) |
| `none` | No networking |
| `overlay` | Multi-host networking (Docker Swarm / Kubernetes) |

---

### Q9-Q10. Docker Volumes & Security Best Practices

**Volumes** — persist data beyond container lifecycle:
```bash
docker volume create mydata
docker run -v mydata:/app/data myapp   # named volume
docker run -v /host/path:/app/data myapp  # bind mount
```

**Security Best Practices:**
```dockerfile
# 1. Don't run as root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# 2. Use specific image versions, not :latest
FROM eclipse-temurin:21.0.2_13-jre-alpine   # pinned version

# 3. Scan for vulnerabilities
# docker scout cves myapp:1.0

# 4. Use .dockerignore
# .dockerignore contents:
# .git
# target/
# *.md
# .env
```

---

# PART 2: KUBERNETES (K8s)

---

## 📌 Section 2: Kubernetes Architecture

### Q11. What is Kubernetes? Why do we need it?

**Kubernetes** is a container orchestration platform. Docker runs containers; Kubernetes manages containers at scale.

**Problems K8s solves:**
- ❌ What if a container crashes? → ✅ K8s **auto-restarts** it
- ❌ How to scale to 100 instances? → ✅ K8s **auto-scales** (HPA)
- ❌ How to deploy without downtime? → ✅ K8s **rolling updates**
- ❌ How to load-balance traffic? → ✅ K8s **Service** does it
- ❌ How to manage configs/secrets? → ✅ K8s **ConfigMap/Secret**

---

### Q12. Kubernetes Architecture Diagram

```
┌───────────────────── Kubernetes Cluster ─────────────────────┐
│                                                               │
│  ┌─────────────── Control Plane (Master) ──────────────────┐ │
│  │                                                          │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │ │
│  │  │  API Server   │  │  Scheduler   │  │  Controller  │  │ │
│  │  │ (kube-apiserver│  │              │  │  Manager     │  │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │ │
│  │  ┌──────────────┐  ┌──────────────┐                     │ │
│  │  │     etcd      │  │  Cloud       │                     │ │
│  │  │ (key-value DB)│  │  Controller  │                     │ │
│  │  └──────────────┘  └──────────────┘                     │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌──────────── Worker Node 1 ─────────┐  ┌── Worker Node 2 ─┐│
│  │  ┌──────────┐  ┌──────────┐        │  │  ┌──────────┐    ││
│  │  │  Pod     │  │  Pod     │        │  │  │  Pod     │    ││
│  │  │┌────────┐│  │┌────────┐│        │  │  │┌────────┐│    ││
│  │  ││Container││  ││Container││       │  │  ││Container││   ││
│  │  │└────────┘│  │└────────┘│        │  │  │└────────┘│    ││
│  │  └──────────┘  └──────────┘        │  │  └──────────┘    ││
│  │  ┌──────────┐  ┌──────────┐        │  │  ┌──────────┐    ││
│  │  │ kubelet  │  │kube-proxy│        │  │  │ kubelet  │    ││
│  │  └──────────┘  └──────────┘        │  │  └──────────┘    ││
│  └────────────────────────────────────┘  └───────────────────┘│
└───────────────────────────────────────────────────────────────┘
```

**Control Plane Components:**
| Component | Role |
|---|---|
| **API Server** | Front door — all communication goes through it |
| **etcd** | Distributed key-value store — stores cluster state |
| **Scheduler** | Decides which node a new pod runs on |
| **Controller Manager** | Ensures desired state == actual state |

**Worker Node Components:**
| Component | Role |
|---|---|
| **kubelet** | Agent on each node — manages pods |
| **kube-proxy** | Network proxy — handles Service routing |
| **Container Runtime** | Actually runs containers (containerd, CRI-O) |

---

### Q13. What is a Pod?

A **Pod** is the smallest deployable unit in K8s. It wraps one or more containers that share networking and storage.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payment-api
  labels:
    app: payment
spec:
  containers:
    - name: api
      image: payment-api:1.0
      ports:
        - containerPort: 8080
      resources:
        requests:
          memory: "256Mi"
          cpu: "250m"
        limits:
          memory: "512Mi"
          cpu: "500m"
```

---

### Q14. Deployment — managing replicas and updates

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inventory-api
  labels:
    app: inventory
spec:
  replicas: 3                    # run 3 instances
  strategy:
    type: RollingUpdate          # zero-downtime deployment
    rollingUpdate:
      maxUnavailable: 1          # max 1 pod can be down during update
      maxSurge: 1                # max 1 extra pod during update
  selector:
    matchLabels:
      app: inventory
  template:
    metadata:
      labels:
        app: inventory
    spec:
      containers:
        - name: api
          image: inventory-api:2.0
          ports:
            - containerPort: 8080
          readinessProbe:        # is the pod ready to receive traffic?
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
          livenessProbe:         # is the pod alive?
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 15
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
```

**Rolling Update Flow:**
```
v1 v1 v1  (3 replicas running)
v1 v1 v2  (1 new pod created, 1 old replaced)
v1 v2 v2  (another old pod replaced)
v2 v2 v2  (all updated — zero downtime!)
```

---

### Q15. Service — exposing pods

```yaml
apiVersion: v1
kind: Service
metadata:
  name: inventory-service
spec:
  type: ClusterIP              # internal only (default)
  selector:
    app: inventory             # routes to pods with this label
  ports:
    - port: 80                 # service port
      targetPort: 8080         # pod port
```

**Service Types:**
```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ClusterIP    → Internal only (pod-to-pod within cluster)  │
│  NodePort     → Exposes on each node's IP:port (30000-32767)│
│  LoadBalancer → Cloud provider's load balancer (AWS ALB)   │
│  ExternalName → DNS alias to external service              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### Q16. ConfigMap and Secret

```yaml
# ConfigMap — non-sensitive configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  SPRING_PROFILES_ACTIVE: "prod"
  KAFKA_TOPIC: "payment-events"
  MAX_RETRY_COUNT: "3"

---
# Secret — sensitive data (base64 encoded)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: YWRtaW4=           # base64 of "admin"
  password: cGFzc3dvcmQxMjM=   # base64 of "password123"
```

**Using in Deployment:**
```yaml
spec:
  containers:
    - name: api
      envFrom:
        - configMapRef:
            name: app-config        # all keys as env vars
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

---

### Q17. Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: inventory-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: inventory-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # scale up if CPU > 70%
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

```
CPU: 30%  → 2 pods
CPU: 75%  → 4 pods (scaled up!)  
CPU: 90%  → 8 pods (scaled up more!)
CPU: 40%  → 3 pods (scaled down)
```

---

### Q18. Ingress — routing external traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: api.mycompany.com
      http:
        paths:
          - path: /inventory
            pathType: Prefix
            backend:
              service:
                name: inventory-service
                port:
                  number: 80
          - path: /payments
            pathType: Prefix
            backend:
              service:
                name: payment-service
                port:
                  number: 80
```

```
                    Internet
                       │
                  ┌────▼────┐
                  │ Ingress  │  (nginx / AWS ALB)
                  │Controller│
                  └────┬────┘
            ┌──────────┼──────────┐
            ▼          ▼          ▼
      /inventory   /payments   /orders
          │            │          │
    ┌─────▼──┐   ┌────▼───┐  ┌──▼─────┐
    │Inventory│   │Payment │  │ Order  │
    │Service  │   │Service │  │Service │
    └────────┘   └────────┘  └────────┘
```

---

### Q19-Q20. Essential kubectl Commands

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes

# Pods
kubectl get pods                        # list pods
kubectl get pods -o wide                # with node and IP
kubectl describe pod <pod-name>         # detailed info
kubectl logs <pod-name>                 # view logs
kubectl logs -f <pod-name>             # tail logs
kubectl exec -it <pod-name> -- bash    # shell into pod

# Deployments
kubectl get deployments
kubectl apply -f deployment.yaml       # create/update
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp   # rollback!
kubectl scale deployment/myapp --replicas=5

# Services
kubectl get services
kubectl describe service <name>

# ConfigMaps & Secrets
kubectl get configmaps
kubectl get secrets
kubectl create secret generic db-creds \
    --from-literal=password=myp@ss

# Debugging
kubectl get events --sort-by='.lastTimestamp'
kubectl top pods                        # CPU/memory usage
kubectl top nodes
```

---

### Q21-Q25. Advanced K8s Concepts

**Namespace** — virtual cluster isolation:
```bash
kubectl create namespace staging
kubectl get pods -n staging
```

**PersistentVolumeClaim** — persistent storage for pods:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
```

**Network Policy** — firewall rules between pods:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-only-api
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: inventory-api
      ports:
        - port: 5432
```

**Resource Quotas** — limit namespace resources:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: staging-quota
  namespace: staging
spec:
  hard:
    pods: "20"
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
```

**Pod Disruption Budget** — ensure availability during maintenance:
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: payment-api
```

---

### Q26-Q30. Real-World Scenarios

**Q26**: How would you deploy a Spring Boot + Kafka + PostgreSQL app on K8s?
- PostgreSQL: StatefulSet with PersistentVolumeClaim
- Kafka: Use Strimzi operator or managed Kafka (AWS MSK)
- Spring Boot: Deployment with HPA, ConfigMap, Secrets
- All connected via ClusterIP Services

**Q27**: How do you do zero-downtime deployments?
- RollingUpdate strategy
- Readiness probes (K8s won't send traffic until pod is ready)
- PodDisruptionBudget (ensure min pods during node drain)

**Q28**: How do you debug a CrashLoopBackOff?
```bash
kubectl describe pod <pod-name>        # check events
kubectl logs <pod-name> --previous     # logs from crashed container
kubectl get events --field-selector involvedObject.name=<pod-name>
```

**Q29**: How to handle database migrations in K8s?
- Use Init Containers or Job resources
- Flyway/Liquibase runs as an init container before the app starts

**Q30**: Blue-Green vs Canary deployment?
```
Blue-Green:
  100% traffic → v1 (blue)
  Switch entirely → v2 (green)

Canary:
  90% traffic → v1
  10% traffic → v2     ← test with real traffic
  Gradually shift to 100% → v2
```

---

> **💡 Pro Tip**: For a senior backend developer interview, focus on:
> 1. Writing Dockerfiles with multi-stage builds
> 2. Docker Compose for local dev
> 3. K8s Deployment + Service + ConfigMap YAML (know them by heart)
> 4. HPA and rolling updates
> 5. Debugging commands (`kubectl logs`, `describe`, `events`)
