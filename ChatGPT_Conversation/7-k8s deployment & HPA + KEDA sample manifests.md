下面是 **可直接使用的 Kubernetes 清单示例**（YAML manifests），包含：

* 基本命名空间与示例 Secret/ConfigMap
* Deployments + Services：`auth`、`user`、`analysis`、`worker`、`rabbitmq`、`postgres`（带 PVC）与 `redis`
* 基本 HorizontalPodAutoscaler（基于 CPU 的 HPA）
* **KEDA ScaledObject**：基于 RabbitMQ 队列长度自动扩缩 `worker`（按队列长度伸缩）
* 说明与调整建议

> 说明：这些示例是**起点**，用于本地/小规模 k8s 集群（例如 k3s / microk8s / GKE）。生产环境需按安全最佳实践（Secrets 管理、资源配额、PodDisruptionBudget、PodSecurityPolicy/PSA、NetworkPolicy）进一步强化。
> 在使用 KEDA 之前请先在集群安装 KEDA（官方 Helm）并确保 metrics-server 可用以支持 HPA。

---

# 0. 先决条件（简短）

1. 已安装 Kubernetes 集群（k3s / microk8s / minikube / GKE 等）。
2. 已安装 `metrics-server`（用于 HPA CPU 指标）。
3. 已安装 KEDA（用于基于队列长度的伸缩）。
4. 可选：Ingress 控制器或 Traefik（此示例未包含 Ingress）。

---

# 1. Namespace 与 Secrets / ConfigMap

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: stock-app
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: stock-app
type: Opaque
stringData:
  POSTGRES_PASSWORD: "change-me"
  POSTGRES_USER: "appuser"
  RABBITMQ_DEFAULT_USER: "guest"
  RABBITMQ_DEFAULT_PASS: "guest"
  REDIS_PASSWORD: ""
  JWT_SECRET: "replace-with-secure-secret"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: stock-app
data:
  DATABASE_NAME: "appdb"
  RABBITMQ_HOST: "rabbitmq"
  REDIS_HOST: "redis"
```

---

# 2. Postgres (Stateful deployment via PVC) — 简化版

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: stock-app
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: stock-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: DATABASE_NAME
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_PASSWORD
          volumeMounts:
            - mountPath: /var/lib/postgresql/data
              name: pgdata
      volumes:
        - name: pgdata
          persistentVolumeClaim:
            claimName: postgres-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: stock-app
spec:
  ports:
    - port: 5432
      targetPort: 5432
  selector:
    app: postgres
  clusterIP: None
```

---

# 3. RabbitMQ（包含 management UI）

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: stock-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
    spec:
      containers:
        - name: rabbitmq
          image: rabbitmq:3.11-management
          ports:
            - containerPort: 5672   # AMQP
            - containerPort: 15672  # Management UI
          env:
            - name: RABBITMQ_DEFAULT_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: RABBITMQ_DEFAULT_USER
            - name: RABBITMQ_DEFAULT_PASS
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: RABBITMQ_DEFAULT_PASS
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: stock-app
spec:
  ports:
    - port: 5672
      targetPort: 5672
    - port: 15672
      targetPort: 15672
  selector:
    app: rabbitmq
```

---

# 4. Redis（用于 cache / celery backend，可选）

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: stock-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7
          args: ["redis-server", "--save", "60", "1"]
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: stock-app
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
```

---

# 5. Deployments for services（auth / user / analysis）

> 下面示例假设容器镜像已构建并推送（如 `your-registry/auth:latest`）。若本地开发使用 image: build 机制，请替换为本地工具（kaniko / buildkit / kind）。

```yaml
# --- Auth Service ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth
  namespace: stock-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: auth
  template:
    metadata:
      labels:
        app: auth
    spec:
      containers:
        - name: auth
          image: your-registry/auth:latest
          ports:
            - containerPort: 8001
          env:
            - name: DATABASE_URL
              value: "postgresql://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@postgres:5432/$(DATABASE_NAME)"
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: JWT_SECRET
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: auth
  namespace: stock-app
spec:
  selector:
    app: auth
  ports:
    - port: 8001
      targetPort: 8001

# --- User Service ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user
  namespace: stock-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: user
  template:
    metadata:
      labels:
        app: user
    spec:
      containers:
        - name: user
          image: your-registry/user:latest
          ports:
            - containerPort: 8002
          env:
            - name: DATABASE_URL
              value: "postgresql://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@postgres:5432/$(DATABASE_NAME)"
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: user
  namespace: stock-app
spec:
  selector:
    app: user
  ports:
    - port: 8002
      targetPort: 8002

# --- Analysis Service ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: analysis
  namespace: stock-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: analysis
  template:
    metadata:
      labels:
        app: analysis
    spec:
      containers:
        - name: analysis
          image: your-registry/analysis:latest
          ports:
            - containerPort: 8003
          env:
            - name: DATABASE_URL
              value: "postgresql://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@postgres:5432/$(DATABASE_NAME)"
            - name: RABBITMQ_URL
              value: "amqp://$(RABBITMQ_DEFAULT_USER):$(RABBITMQ_DEFAULT_PASS)@rabbitmq:5672/"
            - name: REDIS_URL
              value: "redis://redis:6379/0"
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: analysis
  namespace: stock-app
spec:
  selector:
    app: analysis
  ports:
    - port: 8003
      targetPort: 8003
```

---

# 6. Worker Deployment (Celery worker) — 需要 KEDA 来伸缩

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker
  namespace: stock-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: worker
  template:
    metadata:
      labels:
        app: worker
    spec:
      containers:
        - name: worker
          image: your-registry/analysis-worker:latest
          env:
            - name: RABBITMQ_URL
              value: "amqp://$(RABBITMQ_DEFAULT_USER):$(RABBITMQ_DEFAULT_PASS)@rabbitmq:5672//"
            - name: REDIS_URL
              value: "redis://redis:6379/0"
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "2"
              memory: "4Gi"
```

---

# 7. HPA（基于 CPU）示例 — 适用于 auth / user / analysis

> HPA 需要集群中的 metrics-server 可用。

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: analysis-hpa
  namespace: stock-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: analysis
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: auth-hpa
  namespace: stock-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: auth
  minReplicas: 1
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

---

# 8. KEDA ScaledObject（基于 RabbitMQ 队列长度伸缩 worker）

> 下面示例使用 KEDA 的 RabbitMQ scaler。确保 KEDA 已安装，且存在 secret `rabbitmq-secret`（存放 connection string）或我们使用上面创建的 `app-secrets`。

```yaml
# KEDA Trigger Authentication (use secret with connection string)
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: rabbitmq-trigger-auth
  namespace: stock-app
spec:
  secretTargetRef:
    - parameter: host
      name: app-secrets
      key: RABBITMQ_URL   # optional if you store full URL; otherwise use user/pass and host in metadata

---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-scaledobject
  namespace: stock-app
spec:
  scaleTargetRef:
    name: worker
  pollingInterval: 30           # check every 30 seconds
  cooldownPeriod: 300           # scale down cooldown
  minReplicaCount: 0
  maxReplicaCount: 20
  triggers:
    - type: rabbitmq
      metadata:
        queueName: "celery"              # your Celery queue name
        host: "amqp://guest:guest@rabbitmq:5672/"  # or use secret + TriggerAuthentication
        queueLength: "50"                # target queue length to trigger scale
```

**说明与调整建议：**

* `minReplicaCount: 0`：当队列空时 worker 可缩减到 0（节省成本）。若需要常驻 worker，请设为 1。
* `queueLength`：依据任务大小调整；若每个任务耗时长，可把阈值设置低一些（比如 5–10），反之增大。
* `maxReplicaCount`：视集群资源与预算指定。

如果你希望把连接信息放进 Secret，并用 KEDA TriggerAuthentication，请将 `host` metadata 改为使用 `secretRef` pattern（KEDA 文档示例）。

---

# 9. Notes：如何在 Celery 配置队列名为 `celery`？

确保你在 Celery app 与任务中使用相同 broker URL 与默认队列名，或在任务调用时指定 `queue='celery'`，例如：

```python
celery_app.send_task('tasks.run_pipeline', args=[...], queue='celery')
```

---

# 10. 安全与生产准备建议（快速清单）

* 把 `app-secrets` 秘密迁移到更安全的 SecretManager（Vault / cloud secret）。
* PodSecurity/NetworkPolicy：限制服务之间访问。
* 使用 Readiness / Liveness probes。
* 为 Postgres 使用 StatefulSet + backup operator（或 Managed RDS）。
* 为 RabbitMQ 使用 StatefulSet & PV。
* 监控：安装 Prometheus + Grafana + Alertmanager。
* 日志：集中化（Loki / EFK）。
* 流量入口：Ingress + TLS（cert-manager）。

---

# 11. 如何应用这些 manifests

```bash
kubectl apply -f namespace-secrets-configmap.yaml
kubectl apply -f postgres-rabbitmq-redis.yaml
kubectl apply -f services-deployments.yaml
kubectl apply -f hpa.yaml
kubectl apply -f keda-scaledobject.yaml
```

（上面我把内容分段给出，实操时把对应段落保存为文件再 `kubectl apply`。）

---

# 12. 我可以进一步为你做（可选）

* 把上述全部 YAML 打包成可直接 `kubectl apply -f all.yaml` 的单文件（或一个 GitHub repo）
* 提供 **Helm chart 模板**（values 可配置：image、replicas、resources、queue name）
* 提供更完整的 **production-ready** manifest（StatefulSets、PV、PodDisruptionBudget、NetworkPolicy）
* 提供 **KEDA TriggerAuthentication** 使用 Secret 的具体示例（安全做法）
* 提供 **示例 CI/CD**（GitHub Actions）用于构建镜像与自动 deploy 到 k8s

---

如果你想，我现在可以立刻把上面的 YAML 合并成一个 `k8s/stock-app-all.yaml` 文件并贴出，或者把 Helm chart scaffold（模板）一并生成。你想接下来拿哪一个？
