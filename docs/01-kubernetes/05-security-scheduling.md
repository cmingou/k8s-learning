# 05 - 安全與排程 (Security & Scheduling)

> 目標:控制「誰能對叢集做什麼」(身分與授權)、「Pod 該被放到哪台節點」(排程)、以及「資源怎麼配給與自動擴縮」。讀完你要能設定 RBAC、調控資源、配置探針與 HPA、用排程機制把 Pod 放到對的地方。

---

## 第一部分:身分與授權 (Identity & Authorization)

## 1. Namespace:邏輯隔離的分區

第 1 章提過 Namespace 是「叢集內的邏輯分區」。它的價值:

- **資源分組**:把 `dev`、`staging`、`prod`,或不同團隊的資源隔開。
- **名稱作用域**:同一個 Namespace 內名字不能重複,不同 Namespace 可同名。
- **權限與配額的邊界**:RBAC 與資源配額 (ResourceQuota) 常以 Namespace 為單位套用。

```bash
kubectl create namespace dev
kubectl get ns
kubectl get pods -n dev               # -n 指定命名空間
kubectl config set-context --current --namespace=dev   # 設定預設命名空間,省得每次打 -n
```

> 注意:Namespace 是**邏輯**隔離,不是網路或安全的硬牆。預設 Pod 仍可跨 Namespace 互連([沒有 NetworkPolicy 時,Pod 對 ingress/egress 都是「非隔離」狀態,允許所有連線](https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation))——要真的隔離網路得用 NetworkPolicy(第 3 章)。

---

## 2. 認證 vs 授權:兩個不同的問題

回到第 1 章:API Server 處理每個請求時會問兩個問題:

1. **認證 (Authentication):你是誰?** — 驗證身分(憑證、token)。
2. **授權 (Authorization):你能做這件事嗎?** — 由 RBAC 決定。

K8s 有兩種「身分」:

| 身分類型 | 給誰用 | 怎麼認證 |
|---------|--------|----------|
| **使用者 (User)** | 真人 / 外部系統 | 憑證、OIDC 等(K8s 本身不存使用者) |
| **ServiceAccount (SA)** | 跑在 Pod 裡的程式 | 自動掛載的 token |

> 關鍵差異:**User 由叢集外部管理**(K8s 沒有「使用者」這個物件);**ServiceAccount 是 K8s 物件**,專給叢集內的工作負載用。

---

## 3. ServiceAccount:給 Pod 的身分

每個 Pod 都會有一個 ServiceAccount(沒指定就用該 Namespace 的 `default`)。它的 token 會被自動掛進 Pod,讓 Pod 內的程式能呼叫 API Server——例如一個需要列出 Pod 的控制器程式。

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: dev
---
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  serviceAccountName: app-sa          # 指定這個 Pod 用哪個 SA
  containers:
    - name: app
      image: my-app:1.0
```

> 安全建議:**不要讓應用 Pod 用 default SA 並給它過大權限。** 為需要呼叫 API 的應用建專屬 SA,只授予剛好夠用的權限(最小權限原則)。不需要呼叫 API 的 Pod,可關掉自動掛 token(`automountServiceAccountToken: false`)——這是[官方 RBAC Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#hardening)明確建議的加固手法。

---

## 4. RBAC:基於角色的存取控制 (Role-Based Access Control)

RBAC 用四種物件,核心是兩兩配對的「角色 + 綁定」:

| 物件 | 作用範圍 | 定義什麼 |
|------|---------|----------|
| **Role** | 單一 Namespace | 一組「可對哪些資源做哪些動作」的權限 |
| **ClusterRole** | 整個叢集 | 同上,但跨 Namespace / 含叢集級資源 |
| **RoleBinding** | 單一 Namespace | 把 Role(或 ClusterRole)綁給某身分 |
| **ClusterRoleBinding** | 整個叢集 | 把 ClusterRole 綁給某身分,全叢集生效 |

心法:**Role 定義「能做什麼」,Binding 定義「誰能做」。** 兩者分開,讓同一組權限可以重複綁給不同身分。

```mermaid
flowchart LR
    SUBJ["主體 Subject<br/>(User / ServiceAccount / Group)"]
    RB[RoleBinding]
    R["Role<br/>(權限規則)"]
    SUBJ -->|被綁定| RB
    RB -->|引用| R
    R -->|授予| ACT["對 pods 可 get/list/watch"]
```

### 4.1 範例:讓某 SA 只能讀 dev 命名空間的 Pod

```yaml
# Role:定義「能做什麼」——只能讀 pods
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
  - apiGroups: [""]                  # "" 代表核心 API 群組(Pod 在這裡)
    resources: ["pods"]
    verbs: ["get", "list", "watch"]  # 只允許讀,不能 create/delete
---
# RoleBinding:定義「誰能做」——把上面的 Role 綁給 app-sa
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: dev
  name: read-pods
subjects:
  - kind: ServiceAccount
    name: app-sa
    namespace: dev
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
# 用 auth can-i 驗證權限(超實用,CKA 必會)
kubectl auth can-i list pods --as=system:serviceaccount:dev:app-sa -n dev   # yes
kubectl auth can-i delete pods --as=system:serviceaccount:dev:app-sa -n dev # no
```

> **Role vs ClusterRole 怎麼選?** 權限只在單一 Namespace → Role。需要跨 Namespace、或操作叢集級資源(nodes、persistentvolumes、namespaces 本身)→ ClusterRole。常見技巧:用 ClusterRole 定義「可重用的權限集」,再用 RoleBinding 把它限縮綁到特定 Namespace。

> **安全公告(2026-09-23):CVE-2026-2270 — 只給了 Namespace 內權限,結果能建到別的 Namespace 去**。這是一個很好的「RBAC 授權範圍 ≠ 實際影響範圍」教材案例:`kube-controller-manager` 的 StatefulSet controller 在依 `ControllerRevision` 復原(rollback)Pod 樣板時,曾經把整個 `ControllerRevision.Data` 內容(而不是只取 `spec` 欄位)拿去重建 Pod——如果攻擊者只在自己的 Namespace 裡對 `StatefulSet` 與 `ControllerRevision` 有寫入權限(這在多租戶叢集是常見的、看似很「小」的授權),就能精心構造 `ControllerRevision` 的內容,讓 controller 依此建立一個**指定到其他 Namespace**、且中繼資料 (metadata) 與 Pod spec 都由攻擊者控制的 Pod,形成一次典型的**混淆代理人攻擊 (confused deputy attack)**——濫用了 `kube-controller-manager` 這個高權限元件替它「代勞」建立本來建不到的資源。CVSS 5.9(Medium,`AV:N/AC:H/PR:H/UI:N/S:U/C:H/I:H/A:N`);影響 `kube-controller-manager` ≤ v1.34.11 / ≤ v1.35.8 / ≤ v1.36.4 / = v1.37.0,已於 **v1.34.12、v1.35.9、v1.36.5、v1.37.1** 修補,修法是把 ControllerRevision 復原動作限縮成**只還原 `spec` 欄位**。實務上跨 Namespace 建立的 Pod 預設會被垃圾回收機制立刻清掉,除非攻擊者能進一步偽造一個指向受害 Namespace 內**現有** StatefulSet UID 的 `OwnerReference`,所以真實可利用性仍需搭配額外條件,但這正是為什麼**最小權限原則**要延伸到「這個資源的寫入權限,會不會被某個控制器用來間接影響別的 Namespace」這種二階效應,而不是只看資源本身的 Namespace 範圍。詳見 [Kubernetes 官方 CVE Feed](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/)(逐日更新的官方清單)與 [kubernetes/kubernetes#142097](https://github.com/kubernetes/kubernetes/issues/142097)(已由 K8s Security Response Committee 成員 Maciej Szulik、Filip Křepinský 等人公開協調揭露的追蹤 issue,含完整版本與修補資訊)。

---

## 第二部分:資源管理與健康 (Resources & Health)

## 5. 資源 requests 與 limits

每個容器可以宣告對 CPU 與記憶體的需求,這是叢集調度與穩定性的基礎。

```yaml
resources:
  requests:                 # 「至少要保留給我」——Scheduler 依此找有空位的節點
    cpu: "250m"             # 250 millicores = 0.25 顆 CPU
    memory: "256Mi"
  limits:                   # 「最多用到這」——超過會被限制
    cpu: "500m"
    memory: "512Mi"
```

兩者的角色完全不同:

- **requests** 影響**排程**:Scheduler 把 requests 加總,確保節點剩餘容量裝得下,才把 Pod 放上去。它是「保證會保留的量」。
- **limits** 影響**執行限制**:
  - **CPU 超過 limit → 被節流 (throttled)**,變慢但不會死。
  - **記憶體超過 limit → 被 OOMKilled**(直接殺掉容器),因為記憶體不可壓縮。

> 這就是為什麼記憶體沒設好很容易看到 `OOMKilled`,而 CPU 不足只是變慢。CKA / 線上除錯常見題。

### 5.1 服務品質等級 (QoS Classes)

K8s 依 requests/limits 設定把 Pod 分成三級,**節點記憶體不足要驅逐 Pod 時,先犧牲低等級的**:

| QoS 等級 | 條件 | 被驅逐優先序 |
|---------|------|-------------|
| **Guaranteed** | 每個容器 requests == limits(CPU 與記憶體都設且相等) | 最後才動(最穩) |
| **Burstable** | 有設 requests,但不滿足 Guaranteed | 中間 |
| **BestEffort** | 完全沒設 requests/limits | 最先被驅逐(最不穩) |

> 重要服務想要最穩,就把 requests 設成等於 limits,進入 Guaranteed 等級。三個等級的判定條件與驅逐順序見[官方文件 Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)。
>
> **版本補充:Memory QoS 晉升 Beta(v1.37,預設啟用)**。上面的 QoS Classes 只決定「節點記憶體真的見底、要驅逐哪個 Pod」的**驅逐順序**,是相對粗略、發生在很後面的保護機制。**[Memory QoS](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/2570-memory-qos/README.md)**(KEP-2570)在此之前先加一層更細緻的防線:kubelet 依 requests/limits 直接幫容器設定 cgroup v2 的 `memory.high`(軟上限,超過只節流回收、不像 `memory.max` 會 OOM Kill),讓容器在真的觸發 OOM Kill 之前先被溫和地施壓回收記憶體,爭取時間讓應用自己釋放、避免整個容器被殺。`memory.high` 的計算公式是 `floor[(requests.memory + memoryThrottlingFactor × (limits.memory 或節點可配置記憶體 − requests.memory)) / pageSize] × pageSize`,`memoryThrottlingFactor` 決定「距離 limit 還有多少緩衝時開始節流」。此功能自 **v1.22 Alpha** 起歷經多次調整(v1.28 一度計畫晉升 Beta 但因 livelock 問題取消,v1.36 以 Alpha v3 形式重啟並新增 `memoryReservationPolicy` 欄位),終於在 **Kubernetes v1.37 晉升 Beta、功能閘門 `MemoryQoS` 預設啟用**。**升級注意**:`memoryThrottlingFactor` 的預設值同時從 v1.36 Alpha 的 `0.9` 改成 v1.37 Beta 的 `nil`(未設定)——`nil` 時 kubelet **不會**幫任何容器設定 `memory.high`,行為等同功能關閉,因此升級到 v1.37 對既有工作負載不會有行為改變;要啟用這層節流保護,需在 kubelet 設定中明確把 `memoryThrottlingFactor` 設成 `(0, 1.0]` 之間的值(例如沿用舊預設 `0.9`)。此機制**只在 cgroup v2** 上運作(需核心 5.9+),與 `00-prerequisites` cgroup 章節提到的 `memory.high` 軟上限是同一個核心機制,這裡是 K8s 如何自動幫你算出並套用這個值。詳見官方部落格〈[Kubernetes v1.37: Memory QoS Graduates to Beta](https://kubernetes.io/blog/2026/09/14/kubernetes-v1-37-memory-qos-graduates-to-beta/)〉、〈[Kubernetes v1.36: Tiered Memory Protection with Memory QoS](https://kubernetes.io/blog/2026/04/29/kubernetes-v1-36-memory-qos-tiered-protection/)〉與 [KEP-2570 原始文件](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/2570-memory-qos/README.md)。

### 5.2 用配額管住整個 Namespace

```yaml
# ResourceQuota:限制整個 dev 命名空間的資源總量上限
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    pods: "20"
---
# LimitRange:為沒寫 requests/limits 的容器自動補上預設值
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: dev
spec:
  limits:
    - default:               # 預設 limit
        cpu: "500m"
        memory: 256Mi
      defaultRequest:        # 預設 request
        cpu: "100m"
        memory: 128Mi
      type: Container
```

---

## 6. 探針 (Probes):讓 K8s 知道容器的死活與就緒

容器「在跑」不代表「健康」或「能接客」。探針讓 kubelet 主動探測:

| 探針 | 問什麼 | 失敗時 | 用途 |
|------|--------|--------|------|
| **livenessProbe**(存活) | 還活著嗎? | **重啟容器** | 偵測死鎖/卡死,救回卡住的程式 |
| **readinessProbe**(就緒) | 能接流量了嗎? | **從 Service Endpoints 移除**(不殺) | 暫時不可用時先停止導流(回想第 3 章) |
| **startupProbe**(啟動) | 啟動完成了嗎? | 重啟容器 | 給慢啟動的程式緩衝,期間不跑 liveness |

> 三種探針的語意與失敗行為見[官方文件 Container Probes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes)。

```yaml
spec:
  containers:
    - name: app
      image: my-app:1.0
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        initialDelaySeconds: 10     # 啟動後等 10 秒才開始探
        periodSeconds: 10           # 每 10 秒探一次
        failureThreshold: 3          # 連續失敗 3 次才判定不健康
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        periodSeconds: 5
      startupProbe:                  # 慢啟動程式:最多給 30*10=300 秒啟動
        httpGet:
          path: /healthz
          port: 8080
        failureThreshold: 30
        periodSeconds: 10
```

> **liveness vs readiness 最關鍵的區別**:liveness 失敗會**重啟**容器(以為它壞了);readiness 失敗只是**暫時不導流量**(它沒壞,只是還沒準備好,例如正在載入快取)。把兩者搞反——例如把「暫時忙碌」當成 liveness 失敗——會導致容器被無謂地一直重啟。
>
> 探針類型除了 `httpGet`,還有 `tcpSocket`(能不能建立 TCP 連線)與 `exec`(執行指令看回傳碼)。

---

## 7. HPA:水平自動擴縮 (Horizontal Pod Autoscaler)

HPA 依據指標(最常見是 CPU 使用率)**自動增減 Deployment 的副本數**。流量高就多開 Pod,流量低就收。

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:               # 要自動擴縮哪個工作負載
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2                # 至少維持 2 個
  maxReplicas: 10               # 最多開到 10 個
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # 目標:平均 CPU 維持在 requests 的 70%
```

```bash
# HPA 需要 metrics-server 提供指標(minikube 用 addon 啟用)
minikube addons enable metrics-server
kubectl top pods                 # 確認能看到 CPU/記憶體用量(代表 metrics 通了)
kubectl get hpa -w               # 觀察副本數隨負載變化
```

> **前提**:HPA 的 CPU 百分比是相對於 **requests** 算的,所以**容器一定要設 requests**,否則該 Pod 的 CPU 使用率「未定義」,HPA 不會針對這個指標採取任何擴縮動作(見[官方文件](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#algorithm-details))。這把第 5 節與這節串起來了。
>
> 補充:HPA 改「Pod 數量」(水平);VPA 改「單一 Pod 的 requests/limits」(垂直);Cluster Autoscaler 改「節點數量」。三者解決不同層級。
>
> **版本補充:HPA Scale to Zero(v1.37 Beta,預設啟用)**。過去 HPA 的 `spec.minReplicas` 至少要是 1,想「沒流量時整組砍到 0 個 Pod」得靠 KEDA 之類的外部方案。[KEP-2021](https://github.com/kubernetes/enhancements/blob/master/keps/sig-autoscaling/2021-scale-from-zero/README.md) 讓這件事原生內建進 HPA:只要指標來源是**自訂 (object) 或外部 (external) 指標**(用 CPU/記憶體這類「resource metrics」不行,因為沒有活著的 Pod 就量不到用量),就能把 `minReplicas` 設成 `0`——沒負載時整組縮到 0,指標顯示需要至少一個副本時再拉起來;縮到 0 時 HPA 會帶上狀態條件 `ScaledToZero: True`。此功能已於 **Kubernetes v1.37** 晉升 **Beta 且預設開啟**,詳見官方部落格〈[Scale Workloads to Zero with HorizontalPodAutoscaler](https://kubernetes.io/blog/2026/09/02/kubernetes-v1-37-hpa-scale-to-zero-beta/)〉與〈[HorizontalPodAutoscaler 官方文件](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)〉。EKS 上要用到這個版本,仍需等 EKS 正式上架支援 1.37(見 [02-eks 章節](../02-eks/README.md)的版本上架時程說明)。

---

## 7.1 In-Place Pod Resize:不重啟容器修改資源(K8s 1.33+ Beta,1.35 Stable)

傳統上改一個容器的 `requests` / `limits` 只有一條路:**刪掉 Pod 再重建**——這對資料庫等有狀態服務極為痛苦。**In-Place Pod Resize** 讓你在不重啟容器的情況下就地調整 CPU / 記憶體配額。

> **版本時間軸**:Alpha(1.27)→ Beta 且預設啟用(1.33)→ **Stable GA(1.35)**。詳見 [Resize CPU and Memory Resources assigned to Containers](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/)、[Kubernetes v1.33: In-Place Pod Resize (Beta)](https://kubernetes.io/blog/2025/05/16/kubernetes-v1-33-in-place-pod-resize-beta/) 與 [Kubernetes 1.35: In-Place Pod Resize Graduates to Stable](https://kubernetes.io/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/)。

```bash
# 就地修改 running Pod 的資源配額(不重啟容器,K8s 1.33+)
kubectl patch pod my-pod --subresource=resize --type=merge \
  -p '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"500m","memory":"512Mi"},"limits":{"cpu":"1","memory":"1Gi"}}}]}}'

# 觀察 resize 的狀態:Beta(1.33)後改用 Pod conditions,不再是舊的 status.resize 欄位
kubectl describe pod my-pod | grep -A2 PodResize
# 關注兩個 condition:PodResizePending(reason: Deferred / Infeasible)、PodResizeInProgress
```

**控制哪些資源需要重啟**(`resizePolicy`):

```yaml
spec:
  containers:
    - name: app
      image: my-app:1.0
      resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired     # CPU 改動直接套用,不重啟(預設)
        - resourceName: memory
          restartPolicy: RestartContainer  # 記憶體改動需要重啟容器(因記憶體不可壓縮)
```

> **與 VPA 的結合**:VPA (Vertical Pod Autoscaler) 分析歷史使用量並建議資源值。傳統 VPA 需要刪 Pod 才能套用建議;In-Place Resize 讓 VPA 可以就地調整,不中斷服務——這是 VPA 真正「無縫」的使用方式。
>
> **與 HPA 的配合**:HPA 控制 Pod **數量**,In-Place Resize 控制每個 Pod 的**資源大小**。兩者都是橫向擴充能力的一部分,但解決不同層次的問題。

```bash
# 驗證:觀察 resize 成功後,容器 CPU 配額是否已改變
kubectl describe pod my-pod | grep -A5 "Requests:"
```

📖 **官方文件**:[Resize CPU and Memory Resources assigned to Containers](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/)

> **版本補充:v1.37 把 In-Place Resize 擴大到原生 sidecar(restartable init container)**。1.35 GA 的範圍只涵蓋一般主容器;**`InPlacePodVerticalScalingInitContainers` 已於 v1.37 GA**,現在 `restartPolicy: Always` 的原生 sidecar(見 `06-pod-lifecycle.md` 第 7 節)也能就地調整資源——但 **ephemeral container 仍然不支援**resize;非 restartable 的一般 init 容器則**可以**在執行中被 resize,只是其 `resizePolicy` 不能設為 `RestartContainer`——官方文件現行版本明確寫著「Ephemeral containers cannot be resized. Sidecar containers can be resized. Non-restartable init containers can be resized while they are running; their `resizePolicy` cannot be set to `RestartContainer`.」(先前版本筆記誤把「不支援」同時套用到非 restartable init 容器上,已更正)。v1.37 同時新增 **`InPlacePodVerticalScalingSchedulerPreemption`(Alpha)** 功能閘門:過去節點資源不夠時,resize 請求只能卡在 `PodResizePending`(`reason: Deferred`);這個新閘門讓排程器能主動搶佔低優先權的 Pod 去騰出空間,讓高優先權工作負載的 resize 請求可以成功套用。詳見 [Resize CPU and Memory Resources assigned to Containers](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/) 與 [Kubernetes v1.37: Garhwal](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)。

### 7.1.1 進階:Pod 層級資源的就地垂直擴縮(K8s v1.38 Stable/GA)

上面談的 In-Place Resize,改的都是**單一容器**的 `resources`。K8s 另外還有一條平行的演進路線,管的是**整個 Pod**的資源:

> **版本時間軸**:Pod-Level Resources(在 `spec.resources` 這個 **Pod 層級**聚合欄位,設一個 Pod 整體共用的 CPU/記憶體預算,[KEP-2837](https://www.kubernetes.dev/resources/keps/2837/))於 v1.32 Alpha、**v1.34 進入 Beta**;容器層級的 In-Place Resize 於 **v1.35 GA**(就是上面 7.1 講的內容)。v1.36 把兩條線接起來,推出 **In-Place Vertical Scaling for Pod-Level Resources**([KEP-5419](https://www.kubernetes.dev/resources/keps/5419/)),讓這個 Pod 層級的聚合資源預算也能**就地調整**,本身晉升至 Beta(feature gate `InPlacePodLevelResourcesVerticalScaling`,預設啟用)。**兩者已於 v1.38 雙雙畢業成 Stable/GA,且在 Linux 節點上預設啟用**:官方部落格明確寫著「Both Pod-level resources and in-place Pod-level resize graduate to Stable in Kubernetes v1.38 and are enabled by default on Linux nodes.」詳見 [Kubernetes v1.36: In-Place Vertical Scaling for Pod-Level Resources (Beta)](https://kubernetes.io/blog/2026/04/30/kubernetes-v1-36-inplace-pod-level-resources-beta/) 與 [Kubernetes v1.38: The Lotus of the Heart](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)。
>
> ⚠️ **升級前注意(v1.38 release note 原文提醒)**:若工作負載依賴 swap(cgroup v2 節點、`swapBehavior: LimitedSwap`),當 Pod 層級的記憶體 request 等於 limit 時,該 Pod 現在**不會再配置 swap**——升級前請先盤點相關工作負載。

**跟 7.1 的差異**:7.1 的 `resizePolicy` / `--subresource=resize` 都是**對著單一容器**的 `spec.containers[].resources` 修改;這裡改的是寫在 **Pod 層級**的 `spec.resources`——多個容器(尤其是有 sidecar 的 Pod)共用同一份**聚合資源預算**,而不是各自宣告一份。沒有另外設定自己 `resources` 的容器,會依這個 Pod 層級預算自動算出有效上限。要不要重啟容器套用變更,一樣是看**各容器自己的** `resizePolicy`。

```yaml
spec:
  resources:                       # Pod 層級的聚合資源預算(v1.34 Beta 引入,v1.38 GA)
    limits:
      cpu: "2"
      memory: "4Gi"
  containers:
    - name: main-app
      image: my-app:v1
      resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired   # CPU 改動不重啟這個容器
    - name: sidecar
      image: logger:v1
      resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired
```

```bash
# 就地調整 Pod 層級的聚合資源預算(v1.36 Beta、v1.38 GA,走同一個 resize subresource)
kubectl patch pod shared-pool-app --subresource resize --patch \
  '{"spec":{"resources":{"limits":{"cpu":"4"}}}}'
```

> ✅ **已於 v1.38 晉升為 Stable/GA**:跟 7.1 的容器層級 In-Place Resize 一樣,Pod 層級這條路線現在也已 GA、在 Linux 節點上預設啟用,API 與行為不再屬於實驗階段(但仍適用上方「swap 相關行為變動」的升級前提醒)。

📖 **官方文件**:[Kubernetes v1.36: In-Place Vertical Scaling for Pod-Level Resources (Beta)](https://kubernetes.io/blog/2026/04/30/kubernetes-v1-36-inplace-pod-level-resources-beta/)、[Kubernetes v1.38: The Lotus of the Heart](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)

> **另一條相關但不同的演進路線:Pod-Level Resource Managers(v1.36 Alpha → v1.37 Beta)**。這跟上面「就地調整 Pod 層級聚合資源預算」是兩件事——上面講的是**改資源數值**(resize);這裡講的是 **kubelet 的資源管理器(Topology / CPU / Memory Manager)在節點內做放置決策時,要不要改看 Pod 層級的聚合 `spec.resources`,而非只看每個容器各自的 `resources`**。啟用後(feature gate `PodLevelResourceManagers`,**v1.37 仍預設關閉**,需叢集管理員在相關元件上手動開啟),主容器可以拿到 NUMA 對齊的獨占核心,sidecar 則共用同一個 Pod 專屬的核心池,不必再各自向 CPU/Memory Manager 要求獨立配額;PodResources gRPC API 也新增了 Pod 層級欄位(如聚合的 `cpu_ids`、`memory`),讓監控工具不會重複計算容器配額。此功能僅支援 Linux 節點,且要求 CPU Manager 設為 `static` 政策、Memory Manager 設為 `Static` 政策,不支援 BestEffort 的 Memory Manager 行為。詳見官方文件〈[Pod-level resource managers](https://kubernetes.io/docs/reference/node/pod-level-resource-managers/)〉與部落格〈[Kubernetes v1.37: Pod-Level Resource Managers graduated to Beta](https://kubernetes.io/blog/2026/09/15/kubernetes-v1-37-pod-level-resource-managers-beta/)〉。

---

## 7.2 PodDisruptionBudget(PDB):主動中斷保護

> 官方文件:[Disruptions | Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

HPA 管「要開幾個 Pod」;**PDB 管「升級/縮容時至少要保留幾個 Pod 不被打斷」**。兩者互補,共同構成高可用防線。

#### 主動中斷 vs 非主動中斷

Kubernetes 把節點下線事件分成兩類:

| 類型 | 範例 | PDB 能保護嗎? |
|------|------|--------------|
| **非主動中斷 (Involuntary Disruption)** | 硬體故障、OOM kill、節點被意外刪除 | **無法**保護(硬體壞了 PDB 擋不住) |
| **主動中斷 (Voluntary Disruption)** | `kubectl drain`、節點升級、Cluster Autoscaler / Karpenter 縮容 | **能保護**:執行者會尊重 PDB 再決定是否繼續 |

PDB 守住的是**主動中斷**那條線——在維護、升級、自動縮容時,確保存活的 Pod 數不低於你設的門檻。

#### 建立 PDB

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  selector:
    matchLabels:
      app: web              # 對應到 Deployment 的 Pod label
  minAvailable: 2           # 無論如何,至少要有 2 個 Pod 在健康狀態
  # 也可以用:
  # maxUnavailable: 1       # 一次最多允許 1 個 Pod 中斷(與 minAvailable 二選一)
```

兩個參數的選擇:

| 參數 | 語意 | 適合場景 |
|------|------|----------|
| `minAvailable: 2` | 存活 Pod 不能少於 2 個 | 有絕對最低服務人數的場景 |
| `minAvailable: "50%"` | 存活 Pod 不能少於當前副本數的 50% | 副本數隨 HPA 變動,百分比更彈性 |
| `maxUnavailable: 1` | 一次最多允許 1 個 Pod 同時不可用 | 想直接控制中斷速度 |

#### 邊角案例:不健康的 Pod 會擋住 drain 嗎?(`unhealthyPodEvictionPolicy`)

預設策略 `IfHealthyBudget` 對「不健康(Running 但尚未 Ready)」的 Pod 一樣保守:只有在**驅逐後存活的健康 Pod 數仍 ≥ 門檻**時才准驅逐。這會導致一個常見痛點——如果整組副本都卡在 `CrashLoopBackOff` 之類的不健康狀態,`kubectl drain` 會被這些「本來就不健康」的 Pod 卡住,節點遲遲清不空。

`spec.unhealthyPodEvictionPolicy` 提供第二種策略可解這個問題:

| 值 | 行為 |
|----|------|
| `IfHealthyBudget`(預設) | 不健康 Pod 也要等「驅逐後仍不違反 minAvailable」才准驅逐 |
| `AlwaysAllow` | 不健康 Pod **一律**可驅逐,不受 PDB 門檻限制(最佳努力可用性) |

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  selector:
    matchLabels:
      app: web
  minAvailable: 2
  unhealthyPodEvictionPolicy: AlwaysAllow   # 讓不健康 Pod 不擋節點維護/drain
```

> 官方文件建議:為了讓節點 drain 時能順利驅逐行為異常的應用,建議設定 `AlwaysAllow`([PodDisruptionBudget 官方文件 — Unhealthy Pod Eviction Policy](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy))。這個欄位 **v1.26 alpha、v1.27 beta(預設開啟)、v1.31 起 GA**([Kubernetes 1.26 官方部落格公告](https://kubernetes.io/blog/2023/01/06/unhealthy-pod-eviction-policy-for-pdbs/)介紹 alpha 引入;GA 狀態見 configure-pdb 文件的 feature-state 標示與 [Kubernetes 1.31 CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.31.md))。

#### kubectl drain 如何與 PDB 互動

```bash
# 節點維護前:標記不可排程並驅逐所有 Pod
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
```

```mermaid
flowchart LR
    DRAIN["kubectl drain<br/>worker-1"] --> CHECK{"PDB<br/>允許驅逐?"}
    CHECK -->|"允許:驅逐後存活副本仍 ≥ minAvailable"| EVICT["驅逐 Pod<br/>(Kubernetes 發 Eviction API)"]
    CHECK -->|"不允許:副本數已到底線"| WAIT["暫停等待...<br/>直到其他副本 Ready"]
    WAIT --> CHECK
    EVICT --> DONE["節點清空完成"]
```

```bash
# 查看 PDB 狀態
kubectl get pdb
# NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# web-pdb   2               N/A               1                     5m

# ALLOWED DISRUPTIONS = 目前健康 Pod 數 − minAvailable
# 為 0 時,drain / 縮容會卡住等待
```

#### PDB 與 HPA 的組合技與注意事項

```yaml
# 正確組合範例:
# HPA:  minReplicas: 3, maxReplicas: 10
# PDB:  minAvailable: 2  (或 maxUnavailable: 1)
# 效果:流量低時 HPA 最少維持 3 個,縮容/維護時 PDB 保底 2 個不被同時打斷
```

> 注意:`minAvailable` 的值**必須小於 HPA 的 `minReplicas`**(若設成等於或大於,`ALLOWED DISRUPTIONS` 會是 0),否則 Cluster Autoscaler 或 Karpenter 縮容時永遠無法驅逐 Pod,導致節點無法清空的死鎖——叢集升級會卡住。

---

## 第三部分:排程 (Scheduling)

## 8. 排程基礎:Pod 怎麼被放到節點上

回想第 1 章:Scheduler 經過「過濾 → 評分」幫每個 Pod 選節點。下面這些機制讓**你**能介入這個決定。

```mermaid
flowchart TB
    NEW["新 Pod (未排程)"] --> FILTER["過濾:刷掉不符合的節點<br/>(資源不足、taint 擋住、nodeSelector 不符)"]
    FILTER --> SCORE["評分:對剩下節點打分"]
    SCORE --> BIND["綁定到最高分節點"]
```

## 9. 主動「吸引」:nodeSelector 與 Affinity

這類機制是 **Pod 主動表達「我想去哪種節點」**。

### 9.1 nodeSelector:最簡單的硬性指定

```bash
kubectl label nodes worker-1 disktype=ssd     # 先給節點貼標籤
```

```yaml
spec:
  nodeSelector:
    disktype: ssd            # 只排到帶 disktype=ssd 標籤的節點
```

### 9.2 nodeAffinity:更有彈性的節點偏好

nodeSelector 只能「硬性、全等」。Affinity 支援「硬性必須 (required)」與「軟性偏好 (preferred)」、以及更豐富的運算子。

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:   # 硬性:不滿足就排不上去
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values: ["ssd", "nvme"]
      preferredDuringSchedulingIgnoredDuringExecution:  # 軟性:盡量,但不行也接受
        - weight: 50
          preference:
            matchExpressions:
              - key: zone
                operator: In
                values: ["zone-a"]
```

### 9.3 podAffinity / podAntiAffinity:依「其他 Pod」決定位置

- **podAffinity**:想跟某些 Pod 放近一點(例如跟快取放同節點降延遲)。
- **podAntiAffinity**:想跟某些 Pod 分開(例如同一個服務的副本分散到不同節點,避免單點故障)。

```yaml
spec:
  affinity:
    podAntiAffinity:          # 讓同 app 的副本盡量分散到不同節點(高可用)
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: web
            topologyKey: kubernetes.io/hostname   # 以「節點」為分散單位
```

---

## 10. 主動「排斥」:汙點與容忍 (Taints & Tolerations)

Affinity 是 Pod 挑節點;**Taint 則是節點挑 Pod**——反過來的方向。

- **汙點 (Taint)** 打在**節點**上,意思是「**預設排斥所有 Pod**,除非該 Pod 明確容忍我」。
- **容忍 (Toleration)** 寫在**Pod**上,意思是「我能忍受帶這個汙點的節點」。

> 直覺:Taint 是節點門口貼的「閒人勿入」告示;Toleration 是 Pod 手上的「通行證」。**有通行證不代表一定會進去**(那是 affinity 的事),只代表「不會被這個告示擋住」。

```bash
# 給節點打汙點:effect 有三種
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
#   NoSchedule        — 不容忍的 Pod 不准排上來(已在上面的不動)
#   PreferNoSchedule  — 盡量別排上來(軟性)
#   NoExecute         — 不容忍的 Pod 連已經在跑的也會被驅逐

# 移除汙點(最後加減號)
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule-
```

```yaml
# Pod 上的容忍:有了這張通行證,才可能被排到帶該汙點的節點
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
```

**經典用途**:

- **專用節點**:給 GPU 節點打汙點,只有需要 GPU 且帶對應容忍的 Pod 能上去,一般 Pod 不會浪費這些昂貴節點。
- **控制平面節點**:`kubeadm` 建立的 control-plane 節點預設帶汙點 `node-role.kubernetes.io/control-plane:NoSchedule`,所以你的應用 Pod 不會被排到大腦上(見[官方文件 Creating a cluster with kubeadm — Control plane node isolation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#control-plane-node-isolation))。DaemonSet(第 2 章)若要連 control-plane 也跑,就得加容忍。

> **版本補充:GPU 這類特殊硬體,新專案該用 Dynamic Resource Allocation (DRA) 而非只靠 Taint**。上面的汙點/容忍只解決「哪些 Pod 能上這台節點」的粗粒度問題;它不知道節點上究竟有幾張 GPU、型號是什麼、能不能被多個 Pod 分時共用。**DRA** 是 K8s 原生設計來處理這類「結構化裝置請求」的機制,核心 API(`resource.k8s.io/v1`,含 `DeviceClass`、`ResourceClaim`、`ResourceClaimTemplate`、`ResourceSlice` 等物件)已於 **v1.34 GA、v1.35 起功能閘門鎖定為預設開啟(無法關閉)**:硬體廠商的 DRA driver 在每個節點發布可用裝置清單(`ResourceSlice`),Pod 透過 `ResourceClaim` 描述「我要什麼樣的裝置」,由 kube-scheduler 內建的 DynamicResources 外掛去比對、指派實際裝置——概念上更接近「這顆 GPU 有沒有支援某種特性、能否切片分享」的細緻宣告,而不是 Taint 那種「有或沒有通行證」的二分法。**Kubernetes v1.37** 進一步讓 **DRA Extended Resource support 晉升 GA**:DRA driver 現在可以直接滿足傳統 Extended Resource API(像 Pod spec 裡的 `example.com/gpu`)發出的請求,不必額外部署一支 device plugin 銜接兩套機制。這是一個平行於 Taint/Toleration 的**進階**主題,大型 GPU/AI 訓練叢集才會用到,這裡先建立概念連結,細節超出本節範圍。詳見官方部落格〈[Kubernetes v1.34: DRA has graduated to GA](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)〉與〈[Kubernetes v1.37: DRA Updates](https://kubernetes.io/blog/2026/09/03/kubernetes-v1-37-dra-updates/)〉。

> **版本補充:多 Pod 協同訓練還需要「要嘛全排、要嘛不排」——Gang Scheduling 於 v1.37 進入 Beta**。DRA 解決的是「單一 Pod 該分配到哪些裝置」,但分散式 AI/ML 訓練(例如多 Pod 協同的訓練任務)常有另一種排程需求:這一整組 Pod 必須**同時**被排上,否則只排上一部分、其餘卡著等資源,會讓已佔用的裝置閒置浪費,甚至讓多個訓練任務互相卡死。**Gang Scheduling**([KEP-4671](https://github.com/kubernetes/enhancements/blob/master/keps/sig-scheduling/4671-gang-scheduling/README.md))透過新的 `Workload` 與 `PodGroup` 物件(API group `scheduling.k8s.io`,**v1.37 起晉升為 `v1beta1`**)把一群 Pod 標記為同一組,並用 `minCount` 定義最少要湊齊幾個 Pod 才放行——排程器會讓整組 Pod 一起卡在排程/綁定流程的同一階段,湊不齊時整組**釋放**已保留的資源還給叢集,而不是佔著卡死。v1.37 同時讓搶佔 (Preemption) 邏輯改以整個 PodGroup 為單位評估(Workload-Aware Preemption),兩者共用同一個功能閘門 **`GenericWorkload`**。**注意**:v1.35 alpha 期間的 `v1alpha2` API 於 v1.37 已不再支援,升級前需先刪除舊版 manifest。此功能仍是 Beta,與上面的 DRA 一樣屬於大型 GPU/AI 訓練叢集才會碰到的進階主題。詳見官方部落格〈[Kubernetes v1.37: Advancing Workload-Aware Scheduling](https://kubernetes.io/blog/2026/09/08/kubernetes-v1-37-advancing-workload-aware-scheduling/)〉與 [KEP-4671 原始文件](https://github.com/kubernetes/enhancements/blob/master/keps/sig-scheduling/4671-gang-scheduling/README.md)。
>
> 同一篇部落格還同時帶出一個 API 續作——**[KEP-6012:CompositePodGroup](https://github.com/kubernetes/enhancements/tree/master/keps/sig-scheduling/6012-composite-podgroup-api)**(功能閘門 `CompositePodGroup`,v1.37 Alpha、**v1.38 已晉升為 Beta**,仍屬 opt-in)。上面的 `PodGroup` 只能表達「一整群 Pod」這種**扁平**結構,但像 JobSet、LeaderWorkerSet 這類複雜工作負載,常有 driver 群組 + 多個 worker 群組、且各群組有各自的拓撲/排程需求,同時又要整體協調的**階層式**需求。`CompositePodGroup` 讓你把工作負載描述成一棵樹:根節點與中繼節點是 `CompositePodGroup`(可設 `minGroupCount` 這種群組層級的最少湊齊數),葉節點才是既有的 `PodGroup`(裝實際的 Pod);kube-scheduler 由上而下遞迴套用這些巢狀的 gang scheduling / workload-aware preemption / 拓撲限制條件。依官方部落格〈[Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/)〉,v1.38 同批連同拓撲感知排程、可重用的排程 API、Job 整合也一起晉升 Beta,但 Alpha 階段排程器**不支援回溯 (backtracking)** 的限制是否已在 Beta 解除,仍以 KEP 原始文件與當下 release note 為準。

### Affinity 與 Taint/Toleration 對照

| 機制 | 誰主動 | 語意 | 沒滿足時 |
|------|--------|------|----------|
| nodeSelector / nodeAffinity | Pod 挑節點 | 我「想要」這種節點 | required 排不上;preferred 換別的 |
| Taint / Toleration | 節點拒 Pod | 我「排斥」沒通行證的 Pod | 被擋下 / 被驅逐 |

> 兩者常**搭配使用**:用 Taint 把節點圈起來「保留」,再用 nodeAffinity 把目標 Pod「吸引」過去。只有容忍是不夠的(那只是允許,不保證會去)。

### 其他排程手段(知道即可)

- `nodeName`:直接寫死 Pod 跑哪台,跳過 Scheduler(除錯用,不建議常用)。
- **Topology Spread Constraints**:更精細地控制 Pod 跨可用區/節點的均勻分布。
- **Pod Priority & Preemption**:高優先序 Pod 可在資源不足時擠掉低優先序 Pod。

---

## 動手練習

1. 建 `dev` 命名空間與一個 ServiceAccount,寫 Role + RoleBinding 讓它只能 list pods,用 `kubectl auth can-i ... --as=...` 驗證能讀不能刪。
2. 給一個 Pod 設定 requests==limits 進入 Guaranteed,另一個完全不設進入 BestEffort,用 `kubectl describe pod` 看 QoS Class 欄位。
3. 故意把容器記憶體 limit 設很小並讓它吃記憶體,觀察 `OOMKilled`。
4. 為一個服務設 liveness(指向不存在的路徑)觀察它一直重啟,再修好;設 readiness 觀察未就緒時不被列入 Endpoints。
5. 啟用 metrics-server,對一個 Deployment 設 HPA,用壓力工具灌 CPU,`kubectl get hpa -w` 看副本自動增加再回落。
6. (多節點)給一個節點貼標籤,用 nodeSelector 把 Pod 指過去;再給節點打 `NoSchedule` 汙點,觀察沒容忍的 Pod 變 `Pending`,加上容忍後排上去。

---

## 本章檢核點 (Checklist)

- [ ] 能說明 Namespace 是邏輯隔離,並用它分組資源與設定預設命名空間
- [ ] 能區分認證與授權,以及 User 與 ServiceAccount 的差異
- [ ] 能為應用建專屬 ServiceAccount 並理解最小權限原則
- [ ] 能寫 Role + RoleBinding 限制權限,並用 `kubectl auth can-i` 驗證
- [ ] 能說明 Role 與 ClusterRole / RoleBinding 與 ClusterRoleBinding 的選用時機
- [ ] 能解釋 requests 影響排程、limits 影響執行限制,以及記憶體超限會 OOMKilled
- [ ] 能說出 Guaranteed / Burstable / BestEffort 三種 QoS 與驅逐優先序
- [ ] 能正確配置 liveness / readiness / startup 三種探針並說明失敗後行為差異
- [ ] 能設定 HPA 並理解它依賴 metrics-server 與容器的 requests
- [ ] 能建立 PodDisruptionBudget(PDB),說明 minAvailable / maxUnavailable 的差異,以及它如何讓 kubectl drain 不中斷服務
- [ ] 能用 nodeSelector / nodeAffinity / podAntiAffinity 控制 Pod 落點
- [ ] 能解釋汙點與容忍的方向(節點排斥 Pod),三種 effect 的差異,以及與 affinity 的搭配
- [ ] 理解「容忍只是允許、不保證會去」,需搭配 affinity 才能真正吸引 Pod

> 你已完成 Kubernetes 的核心主線(1–5 章)。接下來三章是緊接其後的深化,建議一併讀完再進入 EKS:
> - 下一章:[06-pod-lifecycle.md](./06-pod-lifecycle.md) — Pod 從生到死的完整生命週期與優雅關閉(接續本章的探針與 OOMKilled)。
> - [07-security-context.md](./07-security-context.md) — 容器安全與加固(本章管「誰能操作叢集」,第 7 章管「容器以什麼身分、能做什麼」)。
> - [08-helm-debug-observability.md](./08-helm-debug-observability.md) — Helm/Kustomize、進階除錯與可觀測性。
>
> 全部走完後,回到 [README.md](./README.md) 對照整體檢核點,就可以挑戰 CKA 或前進 EKS 階段。
