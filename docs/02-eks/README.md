# EKS (Amazon Elastic Kubernetes Service) 完整教材

> 本章定位:你已經掌握 Kubernetes (K8s) 的核心觀念(Pod、Deployment、Service、Namespace、RBAC…)。這一章專注在「K8s 跑在 AWS 上的託管版本」,以及它與各種 AWS 服務的整合點。我們會反覆對照「自建 K8s」與「EKS」的差異,讓你知道哪些事 AWS 幫你扛了、哪些事你還是得自己管。
>
> 全章特別強調 **成本控制 (Cost Control)**:EKS 的 control plane 是「按小時收費」的,節點 (Node) 也要錢,**練習做完一定要刪叢集**。

---

## 目錄

1. [EKS 是什麼](#1-eks-是什麼)
2. [建立第一個叢集](#2-建立第一個叢集)
3. [IAM 與 K8s 的整合(本章最核心)](#3-iam-與-k8s-的整合本章最核心)
4. [網路:VPC CNI 與 Pod 網路](#4-網路vpc-cni-與-pod-網路)
5. [負載平衡與 Ingress](#5-負載平衡與-ingress)
6. [儲存:EBS 與 EFS CSI Driver](#6-儲存ebs-與-efs-csi-driver)
7. [節點管理](#7-節點管理)
8. [可觀測性與維運](#8-可觀測性與維運)
9. [成本與清理(務必精讀)](#9-成本與清理務必精讀)
10. [本章檢核點 (Checklist)](#10-本章檢核點-checklist)

---

## 1. EKS 是什麼

**Amazon EKS (Elastic Kubernetes Service)** 是 AWS 提供的「託管式 Kubernetes」服務。它最關鍵的賣點是:**AWS 幫你管理整個控制平面 (Control Plane)**,你只需要負責工作節點 (Worker Node) 與上面跑的應用。

### 1.1 責任分工:誰管什麼

在自建 K8s(例如用 kubeadm 自己架)時,你要自己負責:API Server、etcd、Scheduler、Controller Manager 的高可用 (HA)、備份、升級、憑證輪替…這些都是「凌晨被 call 起來」的常見來源。EKS 把這一整塊接走了。

| 元件 / 工作 | 自建 K8s (Self-managed) | EKS |
|---|---|---|
| API Server | 你自己架、自己做 HA | **AWS 託管**(跨 3 個可用區) |
| etcd(資料庫) | 你自己架、自己備份 | **AWS 託管**(自動備份、加密) |
| Scheduler / Controller Manager | 你自己跑 | **AWS 託管** |
| Control Plane 升級 | 你自己做、風險自負 | 你按一下,AWS 執行 |
| 工作節點 (Worker Node) | 你自己管 | **你自己管**(但有 Managed Node Group 協助) |
| CNI / Ingress / 儲存外掛 | 你自己裝 | 你自己裝(但 AWS 有官方外掛) |
| 作業系統修補 (OS Patching) | 你自己做 | Node 上你自己做(或用 Bottlerocket/Fargate) |

> 重點觀念:**EKS 不是「全託管」,是「控制平面託管」。** 資料平面 (Data Plane,也就是節點與應用) 大部分還是你的責任。

> **補充:控制平面也能「按容量訂閱」——EKS Provisioned Control Plane**。標準 EKS 控制平面的擴縮是全自動、對使用者不可見的;但對超大規模叢集(數千節點的 AI/ML 訓練、HPC),AWS 另外提供 **Provisioned Control Plane**,讓你**明確選擇**控制平面的容量等級(scaling tier),換取更高、更可預期的 API Server 處理能力與 SLA——例如 2026-03 推出的 **8XL tier**(API Server 請求處理量是次一級 4XL 的兩倍)搭配 **99.99% SLA**(標準控制平面為 99.95%),以及 2026-07 進一步把 HPA 同步併發度提升到預設值的最多 40 倍。此功能需 Kubernetes **1.28 以上**(**2026-12-18 複查修正**:原筆記誤植為 1.29 以上;官方文件 Considerations 一節明確寫明「Provisioned Control Plane works on EKS v1.28 and higher」),屬於「一般用不到,但大規模場景值得知道」的選配加固。詳見 AWS 官方〈[Amazon EKS Provisioned Control Plane](https://docs.aws.amazon.com/eks/latest/userguide/eks-provisioned-control-plane.html)〉與 what's new 公告([SLA/8XL,2026-03](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-eks-announces-sla-8xl-scaling-tier)、[HPA 加速,2026-07](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-provisioned-control/))。2026-11-12 另有一則公告:**4XL / 8XL tier 的 etcd 資料庫容量**已從 16 GB 提升到 **24 GB**(須叢集為 4XL 或 8XL tier、Kubernetes **1.34 以上**;既有符合條件的叢集會自動套用,不需任何操作)。**適用範圍(2026-12 複查已確認)**:此變更最早是在 AWS 中國區 what's new 頁面看到公告,但本次複查已可直接連線 `docs.aws.amazon.com` 核對官方使用者指南的全球版頁面——〈[Amazon EKS Provisioned Control Plane](https://docs.aws.amazon.com/eks/latest/userguide/eks-provisioned-control-plane.html)〉的「Control Plane Scaling Tiers」表格明確列出:**EKS v1.34 及以後版本**,4XL/8XL tier 的 Cluster database size 為 **24 GB**(v1.30~v1.33 則全部 tier 皆為 16 GB);文件並同時聲明「EKS Provisioned Control Plane 已在**所有** AWS commercial、GovCloud 與中國區域提供支援」。因此**全球(commercial)分區與中國分區行為一致**,24 GB 容量上限並非中國區專屬,先前複查留下的疑慮已排除。

> **補充:2026-08 新功能——進階控制平面設定 (Advanced Kubernetes control plane configuration)**。不同於上面 Provisioned Control Plane「調容量等級」,這是讓你**直接調整 API Server / Scheduler / Controller Manager 的行為參數**,例如把排程器的節點資源適配策略 (node resource fit strategy) 設成 **`MostAllocated`**(優先把 Pod 塞進已經較滿的節點以提高密度、減少節點數;預設的 `LeastAllocated` 則是盡量把負載打散、保留每個節點的餘裕)、調整 HPA 對負載變化的反應速度(`horizontalPodAutoscalerSyncPeriod`,例如把預設 15s 縮短為 10s;**但這項參數需搭配上述的 Provisioned Control Plane 才能設定,屬另外計費**)、設定 event 保留時間等。需 **Kubernetes 1.31 以上**,可透過既有的 `CreateCluster`/`UpdateClusterConfig` API 設定(Console/AWS CLI/CloudFormation/CDK/**eksctl** 已於推出時支援,ACK、Terraform 官方表示後續跟進),此功能本身**不額外收費**(但如上所述,`horizontalPodAutoscalerSyncPeriod` 等需要 Provisioned Control Plane 的參數,仍會依該分層按小時計費)。詳見 AWS 官方〈[Advanced Kubernetes control plane configuration](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-configuration.html)〉與 [what's new 公告(2026-08)](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-eks-control-plane-configuration-parameters/)。

> **補充:2026-08 新功能——憑證授權單位輪替 (Certificate Authority Rotation)**。上表把「憑證輪替」列為自建 K8s 才需要煩惱的事,但這其實有個時效性的但書:每個 EKS 叢集都有自己的一組 CA,用來加密 API Server 的連線;2018 年 EKS 剛推出時建立的叢集,CA 有效期是 **10 年**,現在陸續來到該輪替的時間點。AWS 因此推出**具自動化安全機制的 CA 輪替管理**——採**共同責任制**:AWS 負責輪替生命週期本身,並自動讓 AWS 託管元件(如 EKS Auto Mode 節點、Fargate 節點)信任新的後繼 CA (successor CA);但**自管節點需要自己更換、外部用戶端(如你本機的 kubectl/CI 系統)也要自己更新信任鏈**才能在新 CA 啟用後繼續連線。AWS 提供多重安全網:到期前提前通知、你沒動作時自動幫你建立後繼 CA、你沒按時啟用時自動代為啟用,並可在切換過程中**回滾**到舊 CA。此功能**不額外收費**,已在所有商業 AWS 區域可用。詳見 AWS 官方 [what's new 公告(2026-08-20)](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-eks-certificate-authority-ca-rotation-automated-lifecycle-management/)。**補充(2026-12-09 新功能)**:AWS 再推出 **Cluster Insights 的「CA rotation worker node status」洞察項目**,在啟用後繼 CA 前,可直接在 Console/CLI 看到各節點是否已準備好接受新 CA、建議的下一步動作;但這個洞察**只回報 EKS Auto Mode 節點、Fargate,以及使用 Amazon EKS-optimized AMI 的 Managed Node Group**,其他節點型態(例如自管節點、非官方 AMI 的節點群組)**不會**被這個洞察檢查到,仍需自行確認憑證信任鏈已更新。此功能同樣不額外收費、不需任何設定。詳見 AWS 官方 [what's new 公告(2026-12-09)](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-cluster-insights-ca-rotation-status/) 與使用者指南〈[Rotate the EKS cluster certificate authority (CA)](https://docs.aws.amazon.com/eks/latest/userguide/certificate-authority-rotation.html)〉。

### 1.2 與 GKE / AKS 的定位

| 項目 | EKS (AWS) | GKE (Google) | AKS (Azure) |
|---|---|---|---|
| Control Plane 收費 | **按小時收費**([標準支援 (Standard Support) $0.10/hr;過了 14 個月後自動進入延伸支援 (Extended Support),漲到 $0.60/hr](https://aws.amazon.com/eks/pricing/)) | Autopilot/Standard 各有計價,有一個免費叢集額度 | [**Free** 層免費(無 SLA 保證);**Standard** 層 $0.10/hr(內建 Uptime SLA,單一可用區 99.9%、跨可用區 99.95%);**Premium** 層 $0.60/hr(SLA 同 Standard,並含 24 個月長期支援 LTS)](https://learn.microsoft.com/en-us/azure/aks/free-standard-pricing-tiers) |
| 預設體驗 | 偏「組裝」,彈性高、要自己接很多東西 | 偏「開箱即用」,自動化程度公認最高 | 介於兩者之間 |
| 與雲整合 | IAM、VPC、ALB/NLB、EBS/EFS… | IAM、VPC、Cloud LB… | Entra ID、VNet… |

> 簡單記:**GKE 最「自動」,EKS 最「可組裝」也最貼近 AWS 生態。** 如果你的公司重度使用 AWS,EKS 的整合(IAM、VPC、ALB)是最大價值。

### 1.3 架構總覽圖

```mermaid
flowchart TB
    subgraph AWS["AWS 託管(你看不到、也不收 EC2 費用)"]
        API["API Server (HA, 跨 3 AZ)"]
        ETCD["etcd(自動備份/加密)"]
        SCHED["Scheduler / Controller Manager"]
    end

    subgraph YOURS["你的 VPC(你要付 EC2 / 流量費)"]
        subgraph NG["Managed Node Group"]
            N1["Worker Node 1 (EC2)"]
            N2["Worker Node 2 (EC2)"]
        end
        FARGATE["Fargate(無伺服器 Pod)"]
    end

    kubectl["kubectl / CI/CD"] -->|"HTTPS + IAM 認證"| API
    API --- ETCD
    API --- SCHED
    API -->|"排程 Pod"| N1
    API -->|"排程 Pod"| N2
    API -->|"排程 Pod"| FARGATE
```

### 動手練習 1

1. 用一句話向同事解釋:「EKS 幫我管什麼?我還要管什麼?」
2. 列出三件「自建 K8s 要做、但 EKS 幫你做掉」的工作。
3. 思考:你的團隊選 EKS 而非 GKE 的理由會是什麼?(提示:現有 AWS 投資、IAM、VPC)

---

## 2. 建立第一個叢集

建立 EKS 叢集主流有三種方式:**[eksctl](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html)**(最快上手,AWS 官方推薦的 CLI 建立工具)、**Terraform**(IaC、團隊正式環境推薦)、**AWS Console / CLI**(手動,不建議生產用)。本章以 eksctl 入門,並簡述 Terraform。

### 2.1 前置準備

```bash
# 1. 安裝 AWS CLI 並設定憑證(需要有權限的 IAM 使用者/角色)
aws configure
aws sts get-caller-identity   # 確認你是誰、在哪個帳號

# 2. 安裝 eksctl(官方 EKS 建叢集工具)
#    macOS: brew install eksctl
#    Linux: 參考官方 release 下載 binary
eksctl version

# 3. 安裝 kubectl(版本要與叢集 K8s 版本相近)
kubectl version --client
```

> 成本提醒:**從你建立叢集那一刻起,control plane 就開始按小時計費。** 所以「建好 → 練習 → 立刻刪掉」是練習的標準節奏。

### 2.2 eksctl 快速建立叢集

最簡單的一行指令(背後其實做了非常多事:建 VPC、子網路、IAM 角色、Node Group…):

```bash
# 用 eksctl 建立一個叢集(會自動建立一整套 VPC 與節點)
eksctl create cluster \
  --name my-first-eks \           # 叢集名稱
  --region ap-northeast-1 \       # 東京區(離台灣近、延遲低)
  --version 1.37 \                # K8s 版本(請以官方「目前標準支援版本」清單為準,見下方說明)
  --nodegroup-name ng-default \   # 節點群組名稱
  --node-type t3.medium \         # 節點機型(練習用小一點,省錢)
  --nodes 2 \                     # 想要的節點數
  --nodes-min 1 --nodes-max 3 \   # 自動擴縮的上下限
  --managed                       # 使用 Managed Node Group(推薦)
```

> **版本支援政策**:EKS 的每個 Kubernetes 小版本,從發布起有 **14 個月標準支援 (Standard Support)**,期滿後**自動**(到期當天生效,不需另外申請)轉為 **12 個月延伸支援 (Extended Support,需額外付費,費率同步從 $0.10/hr 調整為 $0.60/hr/叢集)**,總計 26 個月生命週期。截至 **2026 年 12 月**,標準支援版本為 `1.35`~`1.37`(**2026-12 複查更正**:EKS 與 EKS Distro 官方公告發布於 **2026-10-02**,而非先前記錄的 10-13——已交叉核對官方〈[Understand the Kubernetes version lifecycle on EKS](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)〉release calendar 表格,**Amazon EKS release 欄位亦明確列為 2026-10-01**,與公告發布日相符,[2026-10-02 公告支援 Kubernetes 1.37](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-eks-distro-kubernetes-version-1-37/);上游 Kubernetes v1.37〔代號 Garhwal〕於 [2026-08-26 GA](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/),EKS 跟進約 5 週,符合過往新版本上架的慣例時程);`1.34` 已依官方 release calendar 排定的到期日 **2026-12-02 準時結束標準支援、進入延伸支援**(費率同步調整為 $0.60/hr/叢集,將持續到 2027-12-02),舊教材或範例裡殘留的 `--version 1.34` 若直接拿來建叢集,會立即落在延伸支援費率上,請留意;`1.33` 已於 **2026-07-29** 結束標準支援、進入延伸支援(將持續到 2027-07-29)。建立新叢集前仍建議先用 `aws eks describe-cluster-versions` 查當下實際的標準支援清單,而不要照抄教材裡的版本號,這個區間會持續往上滾動。詳見官方〈[Understand the Kubernetes version lifecycle on EKS](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)〉。

> 這個指令通常要跑 **15~20 分鐘**(它在背後用 CloudFormation 建一堆資源)。完成後 eksctl 會自動幫你寫好 `~/.kube/config`。

更專業的做法是用 **設定檔 (Config File)**,讓建叢集這件事可以版本控管:

```yaml
# cluster.yaml — 用 eksctl 的宣告式設定檔建立叢集
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: my-first-eks
  region: ap-northeast-1
  version: "1.37"   # 建立前請查當下標準支援版本清單(見上方說明)

# 啟用 OIDC(IRSA 一定需要,後面第 3 章會用到)
iam:
  withOIDC: true

managedNodeGroups:
  - name: ng-default
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 1
    maxSize: 3
    volumeSize: 20            # 每個節點的 EBS 磁碟大小 (GiB)
    privateNetworking: true   # 節點放在私有子網路(較安全)

# 啟用控制平面日誌(送到 CloudWatch,注意:會產生費用)
cloudWatch:
  clusterLogging:
    enableTypes: ["api", "audit", "authenticator"]
```

```bash
# 用設定檔建立
eksctl create cluster -f cluster.yaml

# 驗證
kubectl get nodes              # 應看到節點 Ready
kubectl get pods -A            # 看系統 Pod(coredns、aws-node、kube-proxy)
```

### 2.3 Terraform 方式(簡述)

正式環境通常用 **Terraform** 搭配官方的 `terraform-aws-modules/eks/aws` 模組,這樣叢集設定就是程式碼、可審查、可重複建立。

```hcl
# main.tf — 用官方 EKS module 建立(節錄,實務上還要先建 VPC module)
# 模組 v21(2025-07 起)重新命名了多數變數(去掉 cluster_ 前綴),初版要求
# Terraform >= 1.5.7、AWS provider >= 6.0;但後續 v21.x 小版本已多次調高 AWS
# provider 下限(截至 2026-08 的 versions.tf 已要求 >= 6.59),用 "~> 21.0"
# 前建議直接查當下版本的 versions.tf,不要照抄 6.0 這個數字:
# https://github.com/terraform-aws-modules/terraform-aws-eks/blob/master/versions.tf
# 升版指南另參考:https://github.com/terraform-aws-modules/terraform-aws-eks/blob/master/docs/UPGRADE-21.0.md
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name               = "my-first-eks"
  kubernetes_version = "1.37"   # 建立前請查當下標準支援版本清單

  vpc_id     = module.vpc.vpc_id                 # 來自 vpc module
  subnet_ids = module.vpc.private_subnets

  # 用新的 Access Entries 管理權限(取代 aws-auth,第 3 章說明)
  enable_cluster_creator_admin_permissions = true

  eks_managed_node_groups = {
    default = {
      instance_types = ["t3.medium"]
      min_size       = 1
      max_size       = 3
      desired_size   = 2
    }
  }
}
```

```bash
terraform init
terraform plan      # 先看會建立什麼(很重要,確認不會超預算)
terraform apply
# 練習完務必:terraform destroy
```

> **eksctl vs Terraform 怎麼選?**
> - 學習、快速 demo、想最快看到結果 → **eksctl**
> - 團隊協作、正式環境、要 code review 與狀態管理 → **Terraform**

### 動手練習 2

1. 用 `eksctl create cluster -f cluster.yaml` 建一個叢集。
2. `kubectl get nodes -o wide`,觀察節點的「INTERNAL-IP」是不是 VPC 內的私有 IP。
3. 到 AWS Console 的 CloudFormation,看看 eksctl 幫你建了哪些 Stack(你會嚇一跳它建了多少東西)。
4. **練習結束別忘了刪**(指令見第 9 章),不然會持續扣費。

---

## 3. IAM 與 K8s 的整合(本章最核心)

這一章是 EKS **最容易卡關**、也最重要的部分。原因是:EKS 同時存在「兩套權限系統」,而它們本來互不相識:

- **AWS IAM**:決定「你這個 AWS 身份能不能呼叫 AWS API」(例如能不能 `eks:DescribeCluster`、能不能讀 S3)。
- **Kubernetes RBAC**:決定「你這個 K8s 使用者能不能 `kubectl get pods`」。

EKS 要做的事,就是把這兩套接起來。會分成兩個方向來談:
- **方向一(人 → 叢集)**:我的 IAM 身份,如何對應到 K8s 裡的角色?→ aws-auth / Access Entries
- **方向二(Pod → AWS)**:叢集裡的 Pod,如何安全地取得 AWS 權限去呼叫 AWS API?→ IRSA / Pod Identity

```mermaid
flowchart LR
    subgraph 人["方向一:人 / CI 進入叢集"]
        IAMUser["IAM User / Role"] -->|"aws-auth / Access Entry 對應"| RBAC["K8s RBAC 角色"]
    end
    subgraph Pod["方向二:Pod 取得 AWS 權限"]
        SA["ServiceAccount"] -->|"OIDC 信任 + IRSA/Pod Identity"| IAMRole["IAM Role"]
        IAMRole -->|"AssumeRole 拿臨時憑證"| S3["呼叫 S3 / DynamoDB..."]
    end
```

### 3.1 方向一:人如何進入叢集(aws-auth → Access Entries)

當你執行 `kubectl get pods` 時,kubectl 會用 AWS 的 IAM 身份去向 EKS API Server 認證。EKS 需要知道:「這個 IAM 身份對應到 K8s 裡的哪個使用者 / 群組?」

**舊做法:`aws-auth` ConfigMap**

過去這個對應關係存在 `kube-system` 命名空間的一個叫 `aws-auth` 的 ConfigMap 裡:

```yaml
# aws-auth ConfigMap(舊做法,容易手殘改壞、改錯就全員鎖在外面)
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: arn:aws:iam::111122223333:role/eks-node-role
      username: system:node:{{EC2PrivateDNSName}}
      groups:
        - system:bootstrappers
        - system:nodes
  mapUsers: |
    - userarn: arn:aws:iam::111122223333:user/alice
      username: alice
      groups:
        - system:masters       # 給 alice 等同 cluster-admin
```

> aws-auth 的痛點:它是一個 ConfigMap,**改錯一個字、所有人都進不去叢集**,而且沒有 IAM 層級的稽核。

**新做法(推薦):Access Entries + Access Policies**

AWS 後來推出 **[存取項目 (Access Entries)](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)**,直接用 AWS API / Console 管理「IAM 身份 → K8s 權限」的對應,不再需要手改 ConfigMap。官方文件現已明確將 `aws-auth` ConfigMap 標示為**已棄用 (deprecated)**,新叢集建議直接把驗證模式 (Authentication Mode) 設為 `API`,完全改用 Access Entries:

```bash
# 用 Access Entry 把一個 IAM 角色加入叢集,並賦予叢集管理員權限
aws eks create-access-entry \
  --cluster-name my-first-eks \
  --principal-arn arn:aws:iam::111122223333:role/DevOpsRole

aws eks associate-access-policy \
  --cluster-name my-first-eks \
  --principal-arn arn:aws:iam::111122223333:role/DevOpsRole \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster
```

| 比較 | aws-auth ConfigMap(舊) | Access Entries(新,推薦) |
|---|---|---|
| 管理介面 | 手改 ConfigMap | AWS API / Console / IaC |
| 改錯的後果 | 可能全員鎖在外 | 較安全、可逐項管理 |
| 稽核 | 弱 | 有 IAM/CloudTrail 紀錄 |
| 預設政策 | 無 | 有 ClusterAdmin / Admin / View 等內建政策 |

> **補充:2026-08 新功能——單一叢集可掛多個外部 OIDC 識別提供者(需 Kubernetes 1.32+)**。除了上面 IAM 身份(aws-auth / Access Entries)這條路,EKS 原本就支援用**外部 OIDC 相容識別提供者**(如企業內部的 IdP)做使用者驗證,但過去一個叢集只能掛一個。AWS 現在讓**執行 Kubernetes 1.32 以上**的叢集**最多可關聯 10 個**外部 OIDC 識別提供者,每個各自獨立設定與管理身份對應(identity mapping)——很適合員工、承包商、CI/CD 系統各自用不同 IdP 驗證的情境,不必再把所有人集中到同一個提供者或另外架設身份代理層。設定方式與過去相同,透過 Console 或 `AssociateIdentityProviderConfig` API(AWS CLI/SDK)逐一新增即可,且**既有的 IAM 驗證方式會繼續與所有已設定的 OIDC 提供者並存運作**,此功能不另外收費。詳見 AWS 官方 [what's new 公告(2026-08-24)](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-eks-multiple-oidc-providers/) 與 [Grant users access to Kubernetes with an external OIDC provider](https://docs.aws.amazon.com/eks/latest/userguide/authenticate-oidc-identity-provider.html)。

> **補充:2026-04 新功能——叢集治理用 IAM condition keys**。上面談的是「身份如何進叢集」,這裡是再往前一步的**組織治理**層級:誰有權**建立/改動叢集本身**。AWS 新增 7 個 IAM condition key,可掛在 `CreateCluster`、`UpdateClusterConfig`、`UpdateClusterVersion`、`AssociateEncryptionConfig` 這幾個叢集管理 API 上,搭配 IAM policy 或 AWS Organizations 的 **SCP (Service Control Policy)** 做集中治理,常見用法例如:`eks:endpointPublicAccess` / `eks:endpointPrivateAccess`(強制叢集只能開私有 API endpoint)、`eks:encryptionConfigProviderKeyArns`(強制 secrets 加密必須用指定的客戶自管 KMS key)、`eks:kubernetesVersion`(限制只能建立在組織核准的 K8s 版本上)、`eks:deletionProtection`(強制正式環境叢集開啟刪除保護)、`eks:controlPlaneScalingTier`(限制可用的 Provisioned Control Plane 級別)、`eks:zonalShiftEnabled`。這些 condition key 不另外收費、所有 EKS 可用區域皆已支援。詳見 AWS 官方 [what's new 公告(2026-04)](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-eks-iam-condition-keys/)。

### 3.2 方向二:Pod 如何取得 AWS 權限(IRSA 與 Pod Identity)

這是面試與實戰都超高頻的主題。EKS 目前提供**兩種**官方做法來讓 Pod 取得 AWS 權限:**[IRSA (IAM Roles for Service Accounts)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)** 與較新的 **[EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)**。官方文件目前已明確建議:「**只要可行,優先使用 EKS Pod Identity 來授權 Pod 存取 AWS 資源**」([Granting IAM permissions to workloads](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html#service-accounts-iam-compare))。本節先講共通原理(以 IRSA 為例,因為它的 OIDC 機制最能說明底層邏輯),3.3 節再講 Pod Identity 的差異與目前的選用建議。

**問題情境**:你有個 Pod 要去讀 S3。怎麼給它 AWS 權限?

- ❌ **錯誤做法**:把 AWS Access Key 寫在環境變數 / Secret 裡。金鑰會外洩、不會輪替、權限太大。
- ❌ **次佳做法**:用節點的 IAM 角色 (Instance Profile)。問題是**同一節點上所有 Pod 共用同一組權限**,違反最小權限原則。
- ✅ **正解:讓「每一個 ServiceAccount」對應到「一個 IAM 角色」**,Pod 用這個 SA 就只拿到它該有的權限。傳統做法是 **IRSA**,新做法是 **Pod Identity**(見 3.3)。

**原理:OIDC + ServiceAccount Token**(詳見官方〈[IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)〉)

1. EKS 叢集會有一個 **OIDC 提供者 (OIDC Provider)** 的 URL。(2026 年 7 月起,這個 OIDC discovery / JWKS 端點也支援 **[AWS PrivateLink](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-oidc-endpoint-privatelink/)**:可在 VPC 內建立 `com.amazonaws.<region>.oidc-eks` 介面端點,讓 eksctl / Terraform / 自製 token 驗證器等工具在沒有對外網路的 VPC 中也能私下解析與驗證 IRSA token,這項功能本身不額外收費,但仍會依**標準 AWS PrivateLink 定價**計費(介面端點每小時費用 + 資料處理費用)。)
2. 你在 IAM 建立一個角色,它的「信任政策 (Trust Policy)」寫明:**「我信任這個叢集的 OIDC,而且只信任 `namespace:serviceaccount` 是某某的請求」**。
3. 當 Pod 啟動,K8s 會把一個「**有時效的 OIDC Token**(Projected ServiceAccount Token)」掛載進 Pod。
4. AWS SDK 自動拿這個 Token 去 STS `AssumeRoleWithWebIdentity`,換到一組**臨時、會自動輪替**的 AWS 憑證。

```mermaid
sequenceDiagram
    participant Pod
    participant SA as ServiceAccount Token
    participant STS as AWS STS
    participant IAM as IAM Role
    Pod->>SA: 啟動時掛載 OIDC Token
    Pod->>STS: AssumeRoleWithWebIdentity(帶著 Token)
    STS->>IAM: 驗證 OIDC 信任政策 + namespace/SA 是否相符
    IAM-->>STS: 通過
    STS-->>Pod: 回傳臨時 AWS 憑證(會自動過期/輪替)
    Pod->>Pod: 用臨時憑證呼叫 S3 / DynamoDB
```

**用 eksctl 一鍵設定 IRSA**:

```bash
# 1. 確認叢集已啟用 OIDC(cluster.yaml 裡 withOIDC: true,或手動關聯)
eksctl utils associate-iam-oidc-provider \
  --cluster my-first-eks --approve

# 2. 建一個 ServiceAccount,並綁定一個有 S3 唯讀權限的 IAM 角色
eksctl create iamserviceaccount \
  --cluster my-first-eks \
  --namespace default \
  --name s3-reader \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve
```

上面這個指令會幫你:建好 IAM 角色 + 信任政策、建好 K8s ServiceAccount,並在 SA 上加好註解 (annotation):

```yaml
# 產生出來的 ServiceAccount 長這樣(關鍵是 annotation)
apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-reader
  namespace: default
  annotations:
    # 這行 annotation 就是 IRSA 的核心:把 SA 綁到某個 IAM 角色
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/eksctl-...-s3-reader
```

接著只要讓 Pod 使用這個 SA,它就自動有 S3 唯讀權限:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-s3
spec:
  serviceAccountName: s3-reader   # 用這個 SA → 自動取得對應 IAM 角色權限
  containers:
    - name: app
      image: amazon/aws-cli
      command: ["sleep", "3600"]
```

```bash
# 驗證:進到 Pod 裡執行,應該能成功(因為 SA 綁了 S3 唯讀角色)
kubectl exec -it test-s3 -- aws s3 ls
```

### 3.3 EKS Pod Identity(目前官方建議的預設做法)

AWS 在 2023 年底推出 **[EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)**,目標是把 IRSA 弄得更簡單。差異在於:

- **IRSA**:每個叢集要設一個 OIDC 提供者;IAM 角色信任政策要綁定該叢集專屬的 OIDC issuer URL,**換一個叢集就要重新改一次信任政策**。
- **Pod Identity**:裝一個 **Pod Identity Agent 外掛**(`eks-pod-identity-agent`),用 `CreatePodIdentityAssociation` 把「叢集 + namespace + SA」對應到「IAM 角色」。IAM 角色只需信任統一的服務主體 `pods.eks.amazonaws.com`,**不需要管 OIDC**,同一個角色可以重複用在多個叢集而不必修改信任政策,還原生支援以 session tag 做 ABAC。

```bash
# 1. 安裝 Pod Identity Agent 外掛(EKS Auto Mode 叢集不需要這步,已內建)
eksctl create addon --name eks-pod-identity-agent --cluster my-first-eks

# 2. 建立關聯(把 namespace/SA 綁到一個 IAM 角色)
aws eks create-pod-identity-association \
  --cluster-name my-first-eks \
  --namespace default \
  --service-account s3-reader \
  --role-arn arn:aws:iam::111122223333:role/my-s3-role
```

> eksctl 也提供整合指令 `eksctl create podidentityassociation`,可一次建好 IAM 角色、信任政策與關聯,用法類似 `eksctl create iamserviceaccount`。詳見 [eksctl 官方文件](https://docs.aws.amazon.com/eks/latest/eksctl/pod-identity-associations.html)。

**原理:與 IRSA 的關鍵差異在「誰去跟 AWS 換憑證」**(詳見官方〈[Understand how EKS Pod Identity works](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-how-it-works.html)〉)。IRSA 是 Pod 裡的 AWS SDK 自己拿 OIDC Token 向 STS 呼叫 `AssumeRoleWithWebIdentity`;Pod Identity 則是改由節點上的 **Pod Identity Agent**(以 DaemonSet 執行,每個節點一個)代勞,SDK 只需透過環境變數(`AWS_CONTAINER_CREDENTIALS_FULL_URI`)連到本機的 Agent 端點即可,完全不碰 OIDC:

```mermaid
sequenceDiagram
    participant Pod
    participant Agent as EKS Pod Identity Agent(DaemonSet)
    participant EKSAuth as EKS Auth API
    participant IAM as IAM Role(信任 pods.eks.amazonaws.com)
    Pod->>Agent: AWS SDK 依環境變數連到本機 Agent 端點
    Agent->>EKSAuth: AssumeRoleForPodIdentity(帶叢集 / namespace / SA 身分)
    EKSAuth->>IAM: 核對 Pod Identity Association + IAM 信任政策
    IAM-->>EKSAuth: 通過
    EKSAuth-->>Agent: 回傳臨時 AWS 憑證
    Agent-->>Pod: 透過本機端點回傳給 SDK
    Pod->>Pod: 用臨時憑證呼叫 S3 / DynamoDB
```

| 比較 | IRSA | Pod Identity |
|---|---|---|
| 是否需要 OIDC | 需要(每叢集一個) | 不需要 |
| 信任政策複雜度 | 較複雜(綁 OIDC + SA,且每叢集要改) | 較簡單(統一信任 `pods.eks.amazonaws.com`) |
| 跨叢集重用角色 | 不易(信任政策長度上限;AWS 已於 2026-05 把單一角色信任政策上限從 4,096 字元提高到 8,192 字元,故可容納的信任關係數量約可提高一倍,但仍有實質上限) | 容易,免改信任政策 |
| 支援環境 | **官方文件僅涵蓋 Amazon EKS**(AWS Outposts 上的 local cluster 除外);EKS Anywhere、self-managed K8s on EC2 可自建 OIDC provider 達成類似效果,但屬社群 DIY 做法,非官方文件列出的支援範圍;未見官方文件將 ROSA 列為 IRSA 支援環境 | **僅限 Amazon EKS**(且僅 Linux EC2 節點,Fargate 與 Windows 節點不支援) |
| ABAC(依 tag 控權限) | 不支援 | 支援(內建 session tag:叢集名稱、namespace、SA) |
| 推出時間 | 2019 年,生態成熟 | 2023 年底推出,**官方目前建議優先使用** |

> **補充**:2026-05 AWS 提高了一系列 IAM 配額,包含角色信任政策 (role trust policy) 長度上限從 4,096 字元提高到 8,192 字元、每帳號角色數上限從 5,000 提高到 10,000 等,詳見 [AWS 官方公告(2026-05-05)](https://aws.amazon.com/about-aws/whats-new/2026/05/aws-iam-increased-quotas/)。這讓上表「IRSA 跨叢集重用角色較不易」的限制有所緩解,但信任政策仍有長度上限,大規模多叢集情境下 Pod Identity 依然是官方建議的做法。

> **官方建議**:AWS 官方文件明確指出「[只要可行,建議優先用 EKS Pod Identity 授權 Pod 存取 AWS 資源](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html#service-accounts-iam-compare)」。但要注意 **Fargate 與 Windows 節點目前不支援 Pod Identity**,這些情境仍須使用 IRSA;混用兩者(例如 EC2 節點用 Pod Identity、Fargate 用 IRSA)在同一叢集內是完全支援的做法。新專案建議:EC2 節點優先用 Pod Identity,Fargate 或既有舊叢集才繼續用 IRSA。

> **補充:2026-12 新功能(Preview)——IAM Agent and workload identity**。這是建立在既有 Pod Identity **之上**的加值層,不是另一套取代機制:把一個 Pod Identity association 標記為啟用 Agent and workload identity 後,EKS Pod Identity Agent 原本就會發的憑證,會多帶上從「Region + 叢集 + namespace + ServiceAccount」(預設模板,若自訂路徑可細到每個 Pod)組成的 **SPIFFE 身分識別碼**(格式如 `spiffe://<domain>/<region>/eks/<cluster>/ns/<namespace>/sa/<service-account>`),應用程式不需改程式碼;另外也可透過本機 socket(`/var/run/secrets/pods.eks.amazonaws.com/workloadidentity/agent.sock`,相容 SPIFFE Workload API,同時也服務 Envoy SDS)另外取得 **JWT-SVID**/**X.509-SVID**,供 service mesh(如 Istio sidecar 模式)或其他服務間驗證場景使用。這解決的是「叢集內所有 Pod 共用同一顆 IAM 角色時,CloudTrail 無法區分是哪個 Pod 做的、也無法只撤銷其中一個」的稽核與最小權限盲點,對外部開發此功能的直接動機正是 AI agent workload(模型可能執行任意程式碼、需要逐一歸責與可單獨撤銷)。**前提需求**:`eks-pod-identity-agent` 外掛須為 **v1.5.0-eksbuild.3 以上**(Auto Mode 內建此外掛,但節點需使用 **2026-11-18 以後發布的 Auto Mode AMI** 才支援);需另外建立 IAM Workload Identity Provider 與 Template,並在 `CreatePodIdentityAssociation`/`UpdatePodIdentityAssociation` 的 `workloadIdentityConfig` 參數指定 `templateArn`/`providerArn`,既有角色信任政策不需修改。詳見官方〈[Give each workload its own identity on Amazon EKS](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-eks.html)〉。**狀態提醒**:此功能目前為 **Preview**,官方文件明確標示「可能變動」,正式 GA 前不建議用於生產環境關鍵路徑。

### 動手練習 3

1. 為叢集啟用 OIDC,並用 `eksctl create iamserviceaccount` 建一個有 S3 唯讀權限的 SA。
2. 跑一個 Pod 用這個 SA,在裡面執行 `aws s3 ls` 確認成功。
3. 把 `serviceAccountName` 拿掉再跑一次,觀察 `aws s3 ls` 是否失敗(理解「沒綁 SA = 沒權限」)。
4. 加分:改用 Pod Identity 達成同樣效果,比較兩者設定步驟差異。

---

## 4. 網路:VPC CNI 與 Pod 網路

### 4.1 VPC CNI 外掛的原理

EKS 預設使用 **[Amazon VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)** 外掛(那個跑在每個節點上的 `aws-node` DaemonSet)。它最大的特色是:

> **每個 Pod 直接拿一個「VPC 內的真實 IP」**,而不是像 Flannel/Calico Overlay 那樣另外包一層虛擬網路。

這代表 Pod 在 VPC 裡就像一台「一等公民」的網路裝置,**VPC 內其他資源(RDS、其他 EC2)可以直接用 Security Group 與 Pod 通訊**,延遲低、沒有額外封裝開銷。

```mermaid
flowchart TB
    subgraph VPC["VPC: 10.0.0.0/16"]
        subgraph Node["EC2 節點 (附掛多張 ENI)"]
            ENI1["ENI (主) 10.0.1.10"]
            ENI2["ENI (次) 多個次要 IP"]
            P1["Pod A 10.0.1.21"]
            P2["Pod B 10.0.1.22"]
        end
        RDS["RDS / 其他服務 10.0.2.5"]
    end
    ENI2 --- P1
    ENI2 --- P2
    P1 -->|"直接用 VPC IP 連線"| RDS
```

### 4.2 IP 耗盡 (IP Exhaustion) 問題

VPC CNI 的代價是:**Pod 會吃掉 VPC 子網路的 IP**。常見踩雷:

- 子網路 CIDR 開太小(例如 `/24` 只有 ~250 個 IP),Pod 一多就分不到 IP,新 Pod 卡在 `ContainerCreating`。
- 每種機型能掛的 ENI 數量與每張 ENI 的 IP 數有上限,等於限制了**每個節點能跑的 Pod 數量上限**。

**緩解手段**:

| 手段 | 說明 |
|---|---|
| 子網路給大一點 | 規劃時就用大 CIDR(例如 `/19`、`/18`)避免之後痛苦 |
| [Prefix Delegation](https://docs.aws.amazon.com/eks/latest/userguide/cni-increase-ip-addresses.html) | 開啟後一張 ENI 一次配發一段 IP 前綴(IPv4 為 `/28`),大幅提高單節點 Pod 密度、減少 EC2 API 呼叫 |
| 自訂網路 (Custom Networking) | 把 Pod IP 放到另一段次要 CIDR,節省主子網路 IP |

```bash
# 開啟 Prefix Delegation(提高每節點可容納的 Pod 數)
kubectl set env daemonset aws-node -n kube-system \
  ENABLE_PREFIX_DELEGATION=true
```

> 與自建 K8s 的差異:自建常用 Overlay CNI(Pod IP 是虛擬的、不佔實體網段),不會有 VPC IP 耗盡問題,但失去「Pod 直接被 Security Group 管控」的好處。**這是 EKS 很典型的取捨。**

### 4.3 Pod 專屬 Security Group (Security Group for Pods)

因為 Pod 拿的是 VPC 真實 IP,EKS 支援把 **[Security Group 直接套用到特定 Pod](https://docs.aws.amazon.com/eks/latest/userguide/security-groups-for-pods.html)**,做到 Pod 等級的網路隔離(例如:只有貼了某標籤的 Pod 才能連到 RDS)。這個功能同時支援 **EC2 節點**(大多數 Nitro 機型,但不含 `t` 系列)與 **[Fargate](https://aws.amazon.com/about-aws/whats-new/2021/06/amazon-eks-pods-running-aws-fargate-support-custom-security-groups/)**;但**不支援 Windows 節點**。

> **更新(2026-11):EKS Auto Mode 現在也支援了**。過去 Auto Mode 不支援 Pod 專屬 Security Group,但 AWS 已讓**執行 Kubernetes 1.36 以上**的 Auto Mode 叢集具備等效能力:同樣透過 `SecurityGroupPolicy` 資源宣告(但 Auto Mode 用自己的 API 群組 `eks.amazonaws.com/v1`,而不是標準模式下方範例用的 `vpcresources.k8s.aws/v1beta1`),底層結合 Kubernetes Dynamic Resource Allocation (DRA) 與 EC2 branch network interface 實作,不另外收費。非 Auto Mode、或叢集版本較舊時,仍須用下方範例的 `vpcresources.k8s.aws/v1beta1` 寫法。詳見 AWS 官方〈[Assign security groups to individual pods in EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/auto-sgp.html)〉。

```yaml
# SecurityGroupPolicy:讓符合條件的 Pod 套用指定的 Security Group
apiVersion: vpcresources.k8s.aws/v1beta1
kind: SecurityGroupPolicy
metadata:
  name: db-access
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: needs-db        # 只有貼這個標籤的 Pod 會套用
  securityGroups:
    groupIds:
      - sg-0123456789abcdef0
```

### 動手練習 4

1. `kubectl get pods -A -o wide`,確認 Pod 的 IP 確實落在你的 VPC 子網路 CIDR 內。
2. 查你的節點機型「每節點最大 Pod 數」是多少(可用 `kubectl get node -o yaml` 看 `pods` capacity)。
3. 開啟 Prefix Delegation,觀察單節點可容納 Pod 數的變化。
4. 思考:如果一個子網路只有 250 個 IP,你能跑多少 Pod?(把節點、其他資源也算進去)

---

## 5. 負載平衡與 Ingress

EKS 上對外暴露服務,核心是 **[AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)**(AWS 官方控制器,標準模式下要自己裝;EKS Auto Mode 已內建,不需另外安裝)。它監看 K8s 的 Service 與 Ingress 資源,自動去 AWS 建立對應的負載平衡器。若不裝這個 controller,K8s 會退回用舊版「legacy cloud provider」建立 Classic Load Balancer,官方不建議使用。

### 5.1 三種對應關係

| K8s 資源 | 產生的 AWS 資源 | 用途 |
|---|---|---|
| `Service type=LoadBalancer` | **NLB (Network Load Balancer)**,L4 | TCP/UDP 直接轉發,效能高 |
| `Ingress` | **ALB (Application Load Balancer)**,L7 | HTTP 路由、路徑/網域分流、TLS |
| `Service type=ClusterIP` | (無外部 LB) | 叢集內部通訊 |

```mermaid
flowchart LR
    User["使用者"] -->|"HTTP"| ALB["ALB (L7)"]
    User -->|"TCP"| NLB["NLB (L4)"]
    ALB -->|"Ingress 規則"| SvcA["Service A"]
    NLB -->|"type=LoadBalancer"| SvcB["Service B"]
    SvcA --> PodA["Pods"]
    SvcB --> PodB["Pods"]
```

### 5.2 安裝 AWS Load Balancer Controller

它需要 IAM 權限(所以要先用 IRSA 給它一個 SA),這正好複習第 3 章:

```bash
# 1. 建立給 controller 用的 ServiceAccount(IRSA),賦予建立 ALB/NLB 的權限
eksctl create iamserviceaccount \
  --cluster my-first-eks \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --attach-policy-arn arn:aws:iam::111122223333:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

# 2. 用 Helm 安裝 controller
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-first-eks \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

### 5.3 Ingress 範例(產生 ALB)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing   # 對外
    alb.ingress.kubernetes.io/target-type: ip           # 直接打到 Pod IP
spec:
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80
```

```yaml
# Service type=LoadBalancer 範例(產生 NLB)
apiVersion: v1
kind: Service
metadata:
  name: tcp-svc
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
```

> 成本提醒:**每一個 ALB / NLB 都是按小時 + 流量計費的獨立資源。** 你建了 Ingress 卻忘了它會生出 ALB,刪叢集時若 controller 沒先清乾淨,**ALB 可能會殘留繼續扣費**。刪叢集前先 `kubectl delete ingress,svc --all -A`,確認 LB 被回收(見第 9 章)。

### 動手練習 5

1. 安裝 AWS Load Balancer Controller。
2. 部署一個簡單的 nginx Deployment + Service,套用上面的 Ingress,等幾分鐘後到 EC2 主控台看是否生出一個 ALB。
3. 用 ALB 的 DNS 名稱在瀏覽器打開你的服務。
4. **練習後務必刪掉 Ingress/Service**,確認 ALB 被回收(否則持續扣費)。

---

## 6. 儲存:EBS 與 EFS CSI Driver

K8s 的 PersistentVolume (PV) 在 EKS 上要靠 **CSI Driver (Container Storage Interface)** 去對接 AWS 的儲存服務。兩個主角:

| Driver | 對應 AWS 服務 | 特性 | 適用 |
|---|---|---|---|
| **[EBS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)** | EBS 區塊儲存 | 單一 AZ、**ReadWriteOnce**(一次一個節點掛載);**無法掛載到 Fargate Pod** | 資料庫、需要區塊裝置的應用 |
| **[EFS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)** | EFS 網路檔案系統 | 跨 AZ、**ReadWriteMany**(多 Pod 共享) | 共享檔案、多副本讀寫同一份資料 |

> 關鍵差異:**EBS 不能跨 AZ**。如果 Pod 因為排程跑到別的 AZ,它就掛不到原本那顆 EBS。EFS 沒這問題,但它是檔案系統、不是區塊裝置。

### 6.1 安裝 EBS CSI Driver(用 EKS Addon)

```bash
# 1. 給 driver 用的 IAM 角色(它要有建立/掛載 EBS 的權限)
#    官方目前建議優先用 Pod Identity 設定此權限(見第 3.3 節);以下示範仍以 IRSA 寫法為例
eksctl create iamserviceaccount \
  --cluster my-first-eks --namespace kube-system \
  --name ebs-csi-controller-sa \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicyV2 \
  --approve

# 2. 以 EKS Addon 方式安裝(由 AWS 託管、好升級;EKS Auto Mode 叢集不需要這步,已內建)
eksctl create addon --name aws-ebs-csi-driver --cluster my-first-eks
```

> 官方文件建議透過 [EKS Addon 安裝 EBS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) 以簡化升級與安全性管理;官方目前的建立步驟(eksctl / Console / CLI)已改用權限範圍更收斂的 `AmazonEBSCSIDriverPolicyV2` 受管政策作為預設範例;若不需要以 tag 限縮權限範圍,舊版 `AmazonEBSCSIDriverPolicy` 目前仍是官方支援的選項之一,若要將既有角色從舊政策遷移至 V2,可參考官方的 EBS CSI Driver policy migration 指南。

### 6.2 StorageClass 與 PVC

```yaml
# StorageClass:定義「動態建立」EBS 的規格
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer   # 等 Pod 排到哪個 AZ 再建 EBS(避免跨 AZ 問題)
parameters:
  type: gp3          # gp3 比 gp2 通常更划算
  encrypted: "true"
---
# PVC:跟 StorageClass 要一塊 10Gi 的 EBS
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: ebs-gp3
  resources:
    requests:
      storage: 10Gi
```

> `WaitForFirstConsumer` 這個設定很重要:它讓 EBS 直到「Pod 被排到某個 AZ」之後才建立,確保 EBS 跟 Pod 在**同一個 AZ**,避免掛載失敗。

> **補充:EKS Auto Mode 的 EBS 磁碟區線上修改方式已變更(2026-09-14 公告棄用,2026-10-31 生效)**。社群的 `volume-modifier-for-k8s` sidecar 讓你在 PVC 上貼 annotation 就能線上修改已建立 EBS 磁碟區的類型/IOPS/傳輸量,不必重建 PV;標準(自行安裝)EBS CSI Driver 用的 provisioner 是 `ebs.csi.aws.com`(annotation 即 `ebs.csi.aws.com/volumeType`、`ebs.csi.aws.com/iops`、`ebs.csi.aws.com/throughput`,見 6.2 節範例),但 **EKS Auto Mode** 內建的是另一套獨立的 provisioner **`ebs.csi.eks.amazonaws.com`**,對應 annotation 應為 `ebs.csi.eks.amazonaws.com/volumeType`、`ebs.csi.eks.amazonaws.com/iops`、`ebs.csi.eks.amazonaws.com/throughput`;Auto Mode 本身不能自行安裝 sidecar,過去是靠 AWS 內建同一套 annotation 機制提供等效功能。AWS 已宣布棄用 `volume-modifier-for-k8s`,改以 Kubernetes 原生的 **VolumeAttributesClass(VAC,`storage.k8s.io/v1`,透過 PVC 的 `spec.volumeAttributesClassName` 欄位指定)**取代,**自 2026-10-31 起,EKS Auto Mode 已不再支援**上述 annotation 修改方式(2026-11-06 複查:AWS 官方文件 Auto Mode 異動紀錄仍維持此生效日期,未見延期或撤回公告)。VAC 目前已可在**搭配 Kubernetes 1.34 以上的 EKS Auto Mode** 叢集使用;若叢集版本較舊、或 PVC 還在用這些 annotation,應儘快改寫成 VAC 物件,該日期後對 Auto Mode 叢集下對應的 annotation 修改已不再生效(標準 EKS 若仍相依此 sidecar,也建議同步規劃遷移)。詳見 [EKS Auto Mode release notes](https://docs.aws.amazon.com/eks/latest/userguide/auto-change.html)、AWS 官方部落格〈[Modify Amazon EBS volumes on Kubernetes with Volume Attributes Classes](https://aws.amazon.com/blogs/containers/modify-amazon-ebs-volumes-on-kubernetes-with-volume-attributes-classes/)〉。

### 6.3 EFS(多 Pod 共享)

```yaml
# 使用 EFS 的 StorageClass(需先建好 EFS 與 mount target)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef0   # 你的 EFS ID
```

### 動手練習 6

1. 安裝 EBS CSI Driver,建立上面的 StorageClass 與 PVC。
2. 跑一個掛載這個 PVC 的 Pod,寫一個檔案進去,刪掉 Pod 再起一個新的,確認資料還在(持久化成立)。
3. 到 EC2 主控台的「磁碟區 (Volumes)」確認 EBS 真的被建出來。
4. **練習後刪掉 PVC**,確認 EBS 也一併被刪(否則殘留的 EBS 會持續扣費)。

---

## 7. 節點管理

工作節點 (Worker Node) 是你自己的責任(EKS Auto Mode 例外,見 7.3)。EKS 提供四種運算模式:

| 模式 | 你管什麼 | 適合 |
|---|---|---|
| **Managed Node Group(託管節點群組)** | AWS 幫你管 EC2 生命週期、升級流程;你選機型/數量 | 大多數情境的**首選** |
| **Self-managed(自管節點)** | 你自己管 ASG、AMI、升級 | 需要高度客製(特殊 AMI、GPU 調校) |
| **Fargate(無伺服器)** | **不用管任何節點**,一個 Pod 一個微型 VM | 短任務、不想管節點、安全隔離需求高 |
| **EKS Auto Mode(全託管資料平面)** | **幾乎不管節點**:AWS 幫你管節點生命週期、OS 修補、核心外掛 | 想專注應用、不想維護基礎架構的團隊 |

```mermaid
flowchart TB
    EKS["EKS 控制平面(AWS 全管)"] --> MNG["Managed Node Group<br/>(AWS 協助管 EC2)"]
    EKS --> SELF["Self-managed<br/>(你全管 ASG/AMI)"]
    EKS --> FARGATE["Fargate<br/>(無節點, 一 Pod 一 VM)"]
    EKS --> AUTO["EKS Auto Mode<br/>(AWS 管節點+外掛+擴縮)"]
    style AUTO fill:#c8e6c9
```

### 7.1 Fargate(無伺服器)

Fargate 讓你**完全不管節點**:你定義一個 Fargate Profile(指定哪些 namespace/標籤的 Pod 跑在 Fargate),符合的 Pod 就由 AWS 在背後配一個專屬的微型運算單元執行,按 Pod 的 CPU/記憶體用量計費。

```bash
# 建立 Fargate Profile:讓 default 命名空間的 Pod 跑在 Fargate
eksctl create fargateprofile \
  --cluster my-first-eks \
  --name fp-default \
  --namespace default
```

> [Fargate 取捨](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html):省去管節點、隔離性好,但**不支援 DaemonSet、不能掛 Amazon EBS(只能掛 EFS)、不支援 Fargate Spot、不支援特權容器與 GPU、每 Pod 啟動較慢、單價通常較高**。適合事件型/批次型工作負載。

### 7.2 自動擴縮:Cluster Autoscaler vs Karpenter

當 Pod 因為「沒有節點可排」而卡在 Pending,需要自動加節點。若沒用 EKS Auto Mode(7.3 節,它內建 Karpenter 自動處理),兩種主流自管方案是:

| 項目 | Cluster Autoscaler (CA) | [Karpenter](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html) |
|---|---|---|
| 運作方式 | 調整既有 **Node Group / ASG** 的數量 | **直接、即時**幫你挑機型、開 EC2,不綁固定 Node Group |
| 機型彈性 | 受限於你預先定義的 Node Group 機型 | 自動從眾多機型挑最划算的(含 Spot) |
| 擴容速度 | 較慢(走 ASG) | 較快、更省成本 |
| 複雜度 | 成熟、單純 | API 已於 v1 版(`karpenter.sh/v1`)穩定為 GA |

```yaml
# Karpenter NodePool 範例(節錄):讓它自動挑便宜機型、優先用 Spot
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]   # 優先 Spot 省錢
  limits:
    cpu: "100"      # 設上限,避免失控擴容把帳單炸掉
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized   # 自動把低使用率節點收掉省錢(注意:EKS Auto Mode 上此值已非預設,見下方說明)
```

> 成本觀點:**Karpenter 的 `consolidation`(整併)會主動把閒置/低使用率節點收掉**,是很有效的省錢機制。設 `limits` 上限可避免擴容失控。
>
> **新選項:`Balanced`**。除了範例中的 `WhenEmptyOrUnderutilized`,EKS Auto Mode 於 **2026-07-27** 新增了 `consolidationPolicy: Balanced`——它會同時權衡「整併省下的運算成本」與「整併造成的中斷成本」再決定是否收斂節點(只有在省下的成本大於中斷成本時才整併,因此通常**驅逐的 Pod 更少**),官方將其定位為 `WhenEmptyOrUnderutilized` 的升級路徑。詳見 [EKS Auto Mode 發布紀錄](https://docs.aws.amazon.com/eks/latest/userguide/auto-change.html)。
>
> **重要:預設值已變更**。隨 **Kubernetes 1.37**([EKS 於 2026-10-02 公告支援](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-eks-distro-kubernetes-version-1-37/);詳見 2.2 節版本支援政策的更正說明)上線,**新建**的 EKS Auto Mode NodePool 若**未明確指定** `consolidationPolicy`,預設值已從 `WhenEmptyOrUnderutilized` 改為 `Balanced`;內建的 `general-purpose` 與 `system` NodePool 也已改用 `Balanced`,且**無法變更**這兩個內建 NodePool 的設定。既有 NodePool、或已明確指定策略的設定不受影響。若工作負載(例如長跑的 Job、GPU/Neuron/EFA 上的模型推論)依賴舊版較積極的整併行為,建議在自管 NodePool 上**明確**設定 `consolidationPolicy: WhenEmptyOrUnderutilized`,不要依賴預設值。
>
> 該怎麼選?AWS 官方[最佳實踐指南](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)給的是「依工作負載特性」而非一律建議 Karpenter:負載忽高忽低、機型需求多樣就選 Karpenter;負載穩定單純,Node Group + CA 一樣夠用且更省心。
>
> **升級注意(Karpenter v1.15.3,2026-11-20 發布)**:Karpenter 現在會**忽略** `EC2NodeClass` 的 `amiSelectorTerms`/`subnetSelectorTerms`/`securityGroupSelectorTerms` 等 selector term 裡,`tags` 為空 map、或 `name`/`ssmParameter` 為空字串的設定項——升級前請先清掉這類空值設定;若一個 `EC2NodeClass` 底下**所有** selector term 都是空的,它會變成 `NotReady`(已佈建的既有節點不受影響、不會被自動替換)。詳見 [Karpenter v1.15.3 Release Notes](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.3)(標記為 Action Required)。
>
> **後續更新(Karpenter v1.15.4,2026-12-07 複查發現已發布)**:Karpenter 現在**只會從自己建立的 EC2 launch template 啟動節點**([PR #10023](https://github.com/aws/karpenter-provider-aws/pull/10023))——先前版本可能重用既有、非 controller 自己建立的 launch template;修補後每次建立節點改用自建、帶隨機後綴命名的 template(以 template ID + 固定版本號參照),並清理離開快取或未被追蹤的既有 Karpenter template。不需要額外 IAM 權限,代價是 controller 重啟或升級後 template 會被重新建立。發行頁面未標示為 CVE 或正式資安公告,但此修補收斂了「可能啟動自非 controller 管理 template」的攻擊面,屬於防禦性加固。詳見 [Karpenter v1.15.4 Release Notes](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.4)。
>
> **新版本(Karpenter v1.16.0,2026-12-24 複查發現已發布,多項標記為 Action Required 的破壞性變更)**:(1) **NodePool 的 disruption budgets**:未指定 `reasons` 的 budget,預設適用範圍已從涵蓋所有中斷原因,收斂為僅涵蓋 `Empty`、`Drifted`、`Underutilized` 三種——換言之這類 budget **不再限制 Node Auto Repair** 的中斷節奏,若原本依賴舊版行為限制修復速度,升級後須明確加上 `reasons: ["Unhealthy"]`;(2) **EC2NodeClass 的 EBS 磁碟區**:`io1`/`io2`/`io2a` 類型現在**必須**指定 `iops`,否則建立會失敗;(3) **selector term 驗證收緊**:延續 v1.15.3 已開始的方向,`tags` 為空 map、或 `name`/`ssmParameter` 為空字串的 selector term 會被拒絕(既有 EC2NodeClass 上則被忽略);(4) `nvidia.com/gpu.present` 升級為 well-known label,NodePool 若設定此 label,只會挑選符合的機型;(5) 支援的 Kubernetes 版本下限提高到 **1.32**(不再支援 1.26–1.31;對本教材的 EKS 使用者影響不大,因 EKS 標準支援三版本已是 1.35/1.36/1.37,見 2.2 節);(6) 升級流程變更:須先升級 CRD 再升級 controller,且改用 `helm upgrade --reset-then-reuse-values`(沿用舊版的 `--reuse-values` 會連舊版 image 也一併保留,等於沒升級)。詳見 [Karpenter v1.16.0 Release Notes](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.16.0)。

### 7.3 EKS Auto Mode:讓 AWS 管理整個資料平面

> **源文件**:[EKS Auto Mode 官方文件](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)

**EKS Auto Mode** 於 2024 年 12 月 AWS re:Invent 發布並**立即 GA**。它把 EKS 的託管範圍從「控制平面」延伸到「資料平面」——節點生命週期、OS 安全更新、以及核心外掛(VPC CNI、EBS CSI、Load Balancer Controller)都交由 AWS 全程管理。

本質上可以理解為:**EKS 內建 Karpenter + 自動管理所有必要外掛**,你只需要部署應用。

> **節點的安全與生命週期預設值**:Auto Mode 節點用的是強化過的 [Bottlerocket](https://aws.amazon.com/bottlerocket) AMI(**唯讀根檔案系統、SELinux 強制模式、禁止 SSH/SSM 直連**),而且**每個節點最長存活 21 天**就會被自動汰換成新節點,確保 OS 與元件保持最新。這也是為什麼下表「不支援自訂 AMI / 直接 SSH」——節點被刻意設計成不可變 (immutable)。

> **新功能(2026 年 7 月起):與 ARC Zonal Shift 整合**。EKS Auto Mode 現在原生支援 [Amazon Application Recovery Controller (ARC) 的 zonal shift / zonal autoshift](https://docs.aws.amazon.com/eks/latest/userguide/zone-shift.html)([AWS 公告](https://aws.amazon.com/about-aws/whats-new/2026/07/eks-auto-mode-arc-zonal-shift/)):當某個可用區(AZ)被判定為異常(不論是手動觸發 zonal shift,還是授權 AWS 自動處理的 zonal autoshift),Auto Mode 會**自動停止在該 AZ 佈建新容量,並暫停會造成擾動的自願性節點操作(如整併 consolidation、drift 汰換)**,把叢集內部流量導離受影響的 AZ;shift 結束或取消後自動恢復正常運作。因為節點生命週期本來就由 AWS 管理,啟用這項功能**不需要另外設定 IAM 權限或管理 Karpenter 版本**,直接在叢集上開啟 ARC zonal shift 即可,且**不另外收費**。此功能已在所有提供 EKS Auto Mode 的 AWS 區域上線。

#### 責任分工對比

| 項目 | 標準 EKS | EKS Auto Mode |
|---|---|---|
| 控制平面(API Server / etcd) | **AWS 管** | **AWS 管** |
| 節點佈建 (Provisioning) | 你用 MNG 或 Karpenter 管 | **AWS 自動(內建擴縮引擎)** |
| 節點 OS 修補 / 安全更新 | 你負責輪替 | **AWS 自動輪替** |
| VPC CNI 外掛版本升級 | 你管(Addon 手動升級) | **AWS 自動管** |
| EBS CSI Driver 外掛 | 你安裝並升級 | **AWS 自動管** |
| AWS Load Balancer Controller | 你安裝並管理 | **AWS 自動管** |
| 節點整併 (Consolidation) | 需要 Karpenter 或手動 | **自動整併** |
| 自訂 AMI / kernel 調整 | 支援 | ❌ **不支援** |
| 直接 SSH / SSM 進節點 | 支援 | ❌ **不支援**(節點鎖定,禁止直連) |
| 在節點上跑 DaemonSet | 支援 | ✅ **支援** |

> DaemonSet 是 Auto Mode 下受支援、官方建議的節點客製化方式(取代直接改節點);真正被鎖死的是「直接 SSH/SSM 進節點」與「自訂 AMI」。詳見〈[Configuration - EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)〉。

```mermaid
flowchart LR
    subgraph Standard["標準 EKS"]
        direction TB
        CP1["控制平面 (AWS 管)"]
        DP1["資料平面 (你管)<br/>Node Group / Karpenter<br/>VPC CNI Addon<br/>EBS CSI Addon<br/>LB Controller"]
    end
    subgraph Auto["EKS Auto Mode"]
        direction TB
        CP2["控制平面 (AWS 管)"]
        DP2["資料平面 (AWS 管)<br/>節點生命週期 + OS 更新<br/>核心外掛 + 自動整併"]
        App2["你只需管<br/>Workload / 應用"]
    end
    style Standard fill:#fff3e0,stroke:#f57c00
    style Auto fill:#e8f5e9,stroke:#388e3c
```

#### 如何啟用

**方式一:eksctl 建新叢集時直接開啟**

```bash
eksctl create cluster \
  --name my-auto-eks \
  --region ap-northeast-1 \
  --version 1.37 \                # K8s 版本(請以官方「目前標準支援版本」清單為準,見 2.2 節說明)
  --enable-auto-mode
```

**方式二:Config File(推薦,可版本控管)**

```yaml
# cluster-auto.yaml — EKS Auto Mode 設定檔
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: my-auto-eks
  region: ap-northeast-1
  version: "1.37"   # 建立前請查當下標準支援版本清單(見 2.2 節說明)

autoModeConfig:
  enabled: true
  # Auto Mode 自動管理:vpc-cni、ebs-csi-driver、
  # aws-load-balancer-controller、kube-proxy、coredns
```

```bash
eksctl create cluster -f cluster-auto.yaml

# 驗證:Auto Mode 不會顯示傳統節點 IP,
# 節點由 AWS 按需佈建,只有 Pod 在跑才看得到節點
kubectl get nodes
kubectl get pods -A
```

**方式三:對既有叢集啟用**

```bash
aws eks update-cluster-config \
  --name my-first-eks \
  --compute-config "enabled=true,nodePools=general-purpose,system" \
  --kubernetes-network-config "elasticLoadBalancing={enabled=true}" \
  --storage-config "blockStorage={enabled=true}"
```

#### 計費模式

EKS Auto Mode 費用 = EC2 費用 + 節點管理費用。附加費依機型固定收取,**不分 On-Demand / Spot**([官方定價頁](https://aws.amazon.com/eks/pricing/)):

| 費用項目 | 計費方式 |
|---|---|
| EC2 On-Demand 一般型節點 | EC2 原價 **+ 約 12% 附加費**(AWS 代管節點生命週期費) |
| EC2 Spot 一般型節點 | Spot 原價 **+ 相同的附加費**(總價較低只是因為 Spot 的 EC2 底價較低) |
| GPU / 加速運算節點(G 系列) | EC2 原價 + 附加費,**自 2026 年 7 月 1 日起調降約 35%** |
| GPU / 加速運算節點(P 系列、AWS Trainium) | EC2 原價 + 附加費,**自 2026 年 7 月 1 日起調降約 60%** |
| EKS Control Plane | 同標準 EKS(約 $0.10/hr/叢集) |
| 核心外掛(VPC CNI 等) | 不另收 Addon 費用(已含在附加費內) |

> 成本判斷:官方定價頁只列各機型的實際費率,並未直接寫死「12%」這個數字——這是社群依定價頁反推出的常見估算,可作為量級參考,但實際折扣率會因機型而異,規劃預算前建議直接查[官方定價頁](https://aws.amazon.com/eks/pricing/)核對目標機型的費率。整體來說:**一般型節點約 12% 的附加費換來不需要工程師手動管理 Karpenter 設定、Addon 升級、節點輪替 SOP**,對小型 / 中型團隊通常划算;對成本極度敏感且已有成熟 Karpenter 設定的大型艦隊,繼續使用標準 EKS + Karpenter 可能更省錢。GPU / 加速運算機型的附加費已於 2026 年 7 月大幅調降(G 系列降約 35%、P 系列與 Trainium 降約 60%),讓 Auto Mode 跑 AI/ML 工作負載的溢價明顯降低,詳見〈[Amazon EKS Auto Mode reduces GPU management fees by up to 60%](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-auto-mode-gpu-price/)〉。

#### 何時選 EKS Auto Mode

| 情境 | 建議 |
|---|---|
| 小/中型團隊,想專注應用不想管基礎架構 | ✅ **優先選 Auto Mode** |
| 剛上 EKS,不熟悉 Addon 管理與節點升級 | ✅ 降低入門門檻 |
| 需要自訂 AMI(GPU driver、特殊 kernel 設定) | ❌ 選標準 EKS + 自管節點 |
| 需要直接 SSH / SSM 進節點除錯 | ❌ 選標準 EKS(Auto Mode 節點鎖定、禁止直連) |
| 嚴格合規要求直接掌控節點設定與映像 | ❌ 選標準 EKS |
| 已有成熟 Karpenter 設定且成本極度敏感 | ⚠️ 評估 12% 溢價是否合算 |

### 7.4 Managed Node Group 的 AMI 選擇:AL2023 已取代 AL2

若用 Managed Node Group / Self-managed 節點(非 Auto Mode),節點作業系統 (AMI) 目前主要有三種選擇:

| AMI 類型 | 說明 |
|---|---|
| **[Amazon Linux 2023 (AL2023)](https://docs.aws.amazon.com/eks/latest/userguide/eks-optimized-ami.html)** | **目前的預設值**:1.30 以後新建的 Managed Node Group 自動使用 AL2023;比 AL2 更安全(預設啟用 IMDSv2、SELinux permissive 模式) |
| Amazon Linux 2 (AL2) | **舊版,已停止發布新 AMI**:EKS 已於 2025 年 11 月 26 日起停止發布新的 AL2 最佳化 AMI,`1.32` 是最後支援 AL2 的版本,`1.33` 以後僅提供 AL2023 / Bottlerocket。注意這與 **AL2 作業系統本身**的官方支援終止(End of Support,2026 年 6 月 30 日)是兩件不同的事:前者是 EKS 停止「發布新 AMI」,後者是 AL2 整個發行版不再收到安全更新——兩者疊加後,現在無論是否用 EKS,都不建議再新建 AL2 節點 |
| **Bottlerocket** | AWS 開發的容器專用最小化作業系統,攻擊面更小,EKS Auto Mode 節點即使用 Bottlerocket 變體 |

> 若你的既有 node group 還在用 AL2,建議規劃遷移到 AL2023;若叢集未來要升到 `1.33` 以上,AL2 將不再有官方 AMI 可用。詳見官方〈[Guide to EKS AL2 & AL2-Accelerated AMIs transition](https://docs.aws.amazon.com/eks/latest/userguide/eks-ami-deprecation-faqs.html)〉。

### 7.5 節點池新能力:EFA 與 Placement Group(2026-07 新功能)

> **來源**:[AWS 官方公告(2026-07-22)](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-efa-placement-groups/)

EKS 在 **EKS Auto Mode** 與開源 **Karpenter** 的節點池設定裡,新增了兩項可直接宣告的能力,鎖定分散式訓練 (distributed training) / 推論 (inference) 這類需要多節點高頻寬互聯的工作負載:

- **EFA (Elastic Fabric Adapter) 網路介面設定**:可把 EFA 能力機型上的網路介面設為「標準 ENI」或「EFA-only」。EFA-only 介面**不佔用 IP 位址**,同時保留完整頻寬,讓同一台實例能掛更多 EFA 裝置而不會被 IP 額度卡住。
- **EC2 Placement Group**:可直接在節點池設定裡指定既有的 placement group,支援 `cluster`(叢集,追求最大頻寬)、`spread`(分散,提高可用性)、`partition`(分區,做故障隔離)三種策略,不必再靠手動 workaround 控制實例的實體擺放位置。

```yaml
# EKS Auto Mode NodeClass 範例(節錄):EFA-only 介面 + Placement Group
# 完整欄位定義詳見官方文件 create-node-class.html#static-network-interfaces
apiVersion: eks.amazonaws.com/v1
kind: NodeClass
metadata:
  name: efa-training
spec:
  role: MyNodeRole
  subnetSelectorTerms:
    - tags:
        Name: "private-subnet"
  securityGroupSelectorTerms:
    - tags:
        Name: "efa-security-group"
  placementGroupSelector:
    name: "ml-training-pg"        # 既有的 EC2 Placement Group
  advancedNetworking:
    networkInterfaces:
      - deviceIndex: 0
        interfaceType: interface   # 主要 ENI 一定要是標準 interface
        networkCardIndex: 0
      - deviceIndex: 0
        interfaceType: efa-only    # 額外掛的 EFA-only 介面,不佔 IP
        networkCardIndex: 1
```

> 這兩項能力同時適用於 **EKS Auto Mode**(NodeClass,`eks.amazonaws.com/v1`)與開源 **Karpenter**(NodePool/EC2NodeClass,欄位命名與 apiVersion 略有差異),詳見官方文件:[Create a Node Class for Amazon EKS — Static Network Interface Configuration](https://docs.aws.amazon.com/eks/latest/userguide/create-node-class.html#static-network-interfaces)、[Karpenter NodeClasses — spec.networkInterfaces](https://karpenter.sh/docs/concepts/nodeclasses/#specnetworkinterfaces)。

### 7.6 節點池新能力:進階運算設定 advancedCompute(2026-10 新功能)

> **來源**:[AWS 官方公告(2026-10)](https://aws.amazon.com/about-aws/whats-new/2026/10/eks-auto-mode-advanced-compute-config/)、[Create a Node Class for Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/create-node-class.html)

在此之前,**EKS Auto Mode** 的賣點之一同時是它的限制:節點完全由 AWS 代管,你拿不到 kubelet 參數、核心 (kernel) sysctl、hugepages 這類「貼近節點作業系統」的調校旋鈕(這也是上方 7.3 節表格裡「不支援自訂 AMI / 直接 SSH」的延伸)。2026-10 新增的 **`advancedCompute`** 欄位,在**不破壞 Auto Mode 代管模式**的前提下開了一道口子,讓你能透過 **NodeClass** 宣告式地設定:

- **kubelet 設定**:例如節點資源驅逐門檻 (eviction thresholds)、容器日誌輪替 (container log rotation) 相關參數。
- **核心 sysctl**:例如網路與 ARP 快取相關的核心參數。
- **Hugepages**:支援 `2Mi`、`1Gi` 兩種分頁大小,可靜態保留 (static) 或視需求配置,兩者可分別或同時使用——這對資料庫、記憶體密集運算 (memory-intensive workload) 或部分 GPU/機器學習工作負載的效能調校很關鍵,在此功能推出前,Auto Mode 使用者完全無法設定。
- **User namespaces** 等其他節點層級選項。

這些設定一樣走 Kubernetes API 宣告式套用:EKS Auto Mode 會驗證設定、在節點開機時套用,並在**擴縮與版本升級**過程中持續維持該設定——你不需要、也不能直接 SSH 進節點手動調整。**注意**:內建的 `default` NodeClass/NodePool 仍由 AWS 管理、不應編輯,要用這些進階設定請建立**自訂的 NodeClass**(命名不可為 `default`)。詳細欄位定義請以官方文件的 NodeClass API 參考為準。

### 7.7 Karpenter 新增 DRA(Dynamic Resource Allocation)支援:NVIDIA GPU / EFA(2026-10~11 新功能)

> **來源**:[Karpenter v1.15.0 Release Notes](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.0)、[Karpenter v1.15.2 Release Notes](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.15.2)、Kubernetes 官方部落格〈[Kubernetes v1.34: DRA has graduated to GA](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)〉、AWS 官方 what's new 公告〈[Amazon EKS Auto Mode and Karpenter now support Dynamic Resource Allocation](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-eks-auto-mode-karpenter-dra/)〉(2026-11-09)

Kubernetes 的 **Dynamic Resource Allocation (DRA)** 用 `resource.k8s.io` API(`DeviceClass` / `ResourceClaim` / `ResourceSlice`)取代傳統的 device plugin 機制,讓排程器能理解「要哪一種裝置、要幾份」這類更細緻的硬體需求(例如切分單張 GPU、或要求特定網卡拓樸)。核心 API 已在 **v1.34** GA,並從 **v1.35** 起鎖定為 stable(對應的 feature gate 無法再關閉)。

開源 **Karpenter**(EKS Auto Mode 底層所用的擴縮引擎,見 7.2 節)在 **v1.15.0**(2026-10-10)新增了 NVIDIA GPU 與 EFA 的 DRA driver 支援,由 alpha 等級的 AWS 專屬 feature gate 控制:

```text
settings.awsFeatureGates.draNVIDIAGPU   # 開啟 NVIDIA GPU 的 DRA 支援
settings.awsFeatureGates.draEFA         # 開啟 EFA 的 DRA 支援
settings.enableDRA                      # 總開關
```

這些 feature gate **預設關閉**,需要手動在 Karpenter Helm chart 設定中開啟才會生效。接著 **v1.15.2**(2026-11-12)更新了 DRA 相關的機型 metadata:新增 `g7` / `g7e` 機型的 NVIDIA GPU DRA 資料,並把 EFA DRA 涵蓋的機型數從 29 種擴大到 302 種。

> **更新(2026-11-09 AWS 官方公告,已確認)**:AWS 已發布〈[Amazon EKS Auto Mode and Karpenter now support Dynamic Resource Allocation](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-eks-auto-mode-karpenter-dra/)〉,正式確認 **EKS Auto Mode** 與**自管 Karpenter** 均已支援 NVIDIA GPU、EFA 的 DRA:在 **EKS Auto Mode** 中,NVIDIA DRA driver 與 EFA DRA driver(DRANET)已**內建**,使用者不需要(也無法)像上面自管 Karpenter 那樣手動開啟 `settings.awsFeatureGates.*` feature gate。兩者的 Kubernetes 版本要求不同:**自管 Karpenter 支援所有 Kubernetes 版本**(但仍需手動開啟 feature gate,見上);**EKS Auto Mode 則需 Kubernetes 1.36 以上**。另外,Auto Mode 會**避免同一種裝置類型**的 DRA 工作負載與傳統 device plugin 工作負載被排到同一批節點,降低遷移期間裝置被重複分配的風險。此功能已在**除 AWS GovCloud (US) 與中國區域外的所有 AWS 區域**提供,取代上一次審查留下的待確認事項。

### 7.8 Auto Mode 新能力:Pod 資源重新調整大小 (Resource Optimization,2026-11 Preview 新功能)

> **來源**:AWS 官方公告〈[Amazon EKS Auto Mode now rightsizes Pods to reduce compute costs (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/11/eks-auto-mode-pod-rightsizing-preview/)〉、官方文件〈[Rightsize workloads with resource optimization](https://docs.aws.amazon.com/eks/latest/userguide/auto-resource-optimization.html)〉(本次複查已可直接連線核對全文)

**EKS Auto Mode**(見 7.3 節)在 2026 年 11 月新增**資源優化 (Resource Optimization)** 功能,目前為 **Preview** 階段:它會依據每個容器實際觀測到的用量,產生 CPU / 記憶體 **requests** 的調整建議,目的是讓 Auto Mode 的自動 bin-packing 能用更少、更小的 EC2 執行個體跑相同工作負載,藉此降低運算成本——與本章 9.1 節「成本控制」的主題直接相關。

- **需求**:僅限 **EKS Auto Mode** 叢集,且 Kubernetes 版本需為 **1.36 以上**(既有叢集也可直接使用,不需更新叢集或呼叫任何 EKS API)。
- **適用範圍**:僅支援 **Deployment** 與 **StatefulSet**;不調整 GPU 或 ephemeral storage,也不會改變副本數 (replica count);不會管理 `kube-system`、`kube-public`、`kube-node-lease` 命名空間裡的工作負載。
- **設定方式**:透過宣告式的 `ClusterResourceOptimizationPolicy` 物件選定要管理的 namespace/工作負載,並為其設定模式(未指定時預設為 `Recommend`):
  - **`Recommend`**(預設):僅收集用量並產生建議,不更動任何 Pod。
  - **`Apply`**:透過 Kubernetes 的 Pod **`resize` 子資源**,**原地(in place)**調整執行中 Pod 的資源 requests,不會重建 Pod、也**不會改動** Deployment/StatefulSet 的 Pod template——所以 Argo CD、Flux 等 GitOps 工具不會偵測到 drift。擴縮、節點整併或滾動更新時新建立的 Pod,會直接以建議值啟動(而非 Pod template 裡寫的原始值)。
- **建議如何產生**:Preview 階段僅提供一種最佳化 profile **`Balanced`**——CPU 的 request 會調整到讓觀測用量的 95th percentile 落在約 **87%**;記憶體則落在約 **70%**(記憶體留更多餘裕,因為容器 OOM 會被直接終止,CPU 不足則只是被限流)。建議值會被限制在「Pod 內最小宣告 request 的一半」到「最大宣告 limit 的兩倍」這個區間內;容器若沒宣告 limit 則無上限。每個容器需要約 **12 小時**的用量歷史才會產生第一次建議,之前仍沿用 Pod template 裡宣告的原始值。
- **Preview 階段限制**:功能仍可能變動;**沒有自動回滾機制**——套用後的建議值若造成問題,需手動將該工作負載退回 `Recommend` 模式或 opt-out,且已套用的 requests 不會自動復原,須手動 `kubectl rollout restart` 才能讓 Pod 退回 Pod template 原值;Preview 階段不提供成本/節省金額估算,需自行用 Cost Explorer 等工具評估;EKS 主控台尚無對應的資源優化頁面(Kubernetes 資源檢視器僅能以唯讀方式顯示 `ClusterResourceOptimizationPolicy`/`ResourceOptimization` 物件)。
- **計費**:功能本身**不另外收費**。
- **可用區域(Preview 階段,2026-12 複查確認)**:僅美國東部(北維吉尼亞、俄亥俄)、美國西部(奧勒岡)、歐洲(法蘭克福、愛爾蘭)、亞太(首爾、東京)七個區域,尚未擴大到其他區域(包含尚未支援亞太〔東京〕以外的多數亞太區域),上線前請以[官方文件](https://docs.aws.amazon.com/eks/latest/userguide/auto-resource-optimization.html)為準核對當前支援的區域清單。

與 7.6 節的 `advancedCompute`、7.7 節的 DRA 支援一樣,這是 **EKS Auto Mode** 持續補強「代管節省心力」與「使用者可調性/成本效益」兩端平衡的又一例子——值得在下一輪複查時追蹤其是否轉為正式 GA 功能、支援區域是否擴大。

### 7.9 Auto Mode 新能力:自訂 CoreDNS Corefile(2026-12 新功能)

> **來源**:AWS 官方公告〈[Amazon EKS Auto Mode now supports custom CoreDNS configuration](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-auto-mode-custom-coredns/)〉(2026-12-14)、官方文件〈[Customize the CoreDNS Corefile on EKS Auto Mode nodes](https://docs.aws.amazon.com/eks/latest/userguide/auto-coredns.html)〉

在此之前,**EKS Auto Mode** 節點上的 CoreDNS 其實不是你熟悉的那種「`kube-system` 裡的 Deployment + `coredns` ConfigMap」組合——Auto Mode 節點把 CoreDNS 跑成每台節點上的一個 **`systemd` 服務(`coredns.service`)**,一律套用內建的預設 Corefile,**標準 EKS 慣用的 CoreDNS 自訂流程(改 `kube-system/coredns` ConfigMap)在 Auto Mode 上完全不適用**。這也是為什麼需要客製 DNS 行為(例如把某個網域轉發給地端 DNS 伺服器、調整回應快取 TTL、加內嵌 host 記錄)的團隊,過去在 Auto Mode 上無計可施。

2026-12 新增的這項功能補上這個缺口,但維持 Auto Mode 一貫的宣告式風格:

1. 在 `kube-system` 命名空間建一個 ConfigMap,把完整 Corefile 放進 `data.Corefile` 鍵(**不能**放在 `binaryData`,節點上的 agent 不會讀)。
2. 在 **NodeClass** 的 `spec.advancedNetworking.coredns.configMapRef.name` 指到這個 ConfigMap 名稱(固定讀 `kube-system`,不必另外寫命名空間)。
3. 每個使用該 NodeClass 的節點,開機時由節點上的 agent 驗證並套用這份 Corefile;之後修改 ConfigMap **不必換掉節點**,約 30 秒內就能讓執行中的節點生效。

```yaml
# NodeClass 片段:指向自訂 Corefile 的 ConfigMap
apiVersion: eks.amazonaws.com/v1
kind: NodeClass
metadata:
  name: custom-dns
spec:
  role: MyNodeRole
  advancedNetworking:
    coredns:
      configMapRef:
        name: coredns-auto   # 此 ConfigMap 須已存在於 kube-system,否則 NodeClass 會卡在 not ready
```

> **這不是「裝新外掛」,而是「在既有外掛清單裡挑著用」**:Auto Mode 節點的 CoreDNS 版本與編譯進去的外掛集合固定隨 AMI 出廠(目前涵蓋 CoreDNS 1.11~1.14),**不能自行新增外掛或換版本**;`on`、`tls`、`sign`、`geoip`、`file`、`auto`、`root` 等會讀取節點本機檔案或執行指令的外掛,以及 `import` 指令,一律被拒絕。根區塊(`.:53 { … }`)**必須**保留 `kubernetes` 外掛並帶 `kubeconfig /etc/kubernetes/coredns/kubeconfig`,否則驗證失敗。
>
> **失敗安全 (fail-safe) 設計**:agent 會先驗證 Corefile 再套用;驗證不過時,節點**維持原本的 Corefile 繼續服務**(不會造成 DNS 中斷),並由 EKS 節點監控代理在該節點貼一個 `Warning` 事件(`reason=NetworkingReady`),可用 `kubectl get events -A --field-selector reason=NetworkingReady,involvedObject.kind=Node` 查詢。
>
> **注意**:改動 `configMapRef`(設定、移除、或指到不同 ConfigMap,即使內容相同)都會讓使用該 NodeClass 的**既有節點被標記為 drift 並換掉**;內建的 `default` NodeClass(供 `general-purpose`/`system` 這兩個內建 NodePool 使用)不應編輯,要用這項功能須建立自訂的 NodeClass + NodePool。此功能包含在 Auto Mode 既有計費內、不另外收費,已在所有支援 EKS Auto Mode 的區域上線。

### 動手練習 7

1. 用 `eksctl create nodegroup` 額外加一個 Spot 機型的 Node Group,觀察 Spot 與 On-Demand 的價差。
2. 建一個 Fargate Profile,把一個 Pod 跑上去,`kubectl get node` 看它跑在一個 `fargate-...` 的節點上。
3. 部署一個故意要很多資源的 Deployment,觀察自動擴縮是否加節點(若已裝 CA/Karpenter)。
4. **清理**:刪掉額外的 Node Group 與 Fargate Profile。

---

## 8. 可觀測性與維運

### 8.1 日誌與監控

| 工具 | 用途 |
|---|---|
| **[Control Plane Logging](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html)** | 把 API Server / audit / authenticator / controllerManager / scheduler 等日誌送 CloudWatch(預設關閉,開啟會收費) |
| **[CloudWatch Container Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ContainerInsights.html)** | 收集節點/Pod 的 CPU、記憶體、網路等指標與日誌 |
| **CloudWatch / 自架 Prometheus + Grafana** | 指標監控(自架更彈性,Container Insights 較省事) |

```bash
# 用 EKS Addon 安裝 CloudWatch Observability(含 Container Insights)
eksctl create addon --name amazon-cloudwatch-observability --cluster my-first-eks
```

> 成本提醒:**Container Insights 與 Control Plane Logging 都會產生 CloudWatch 費用**(日誌儲存 + 指標)。練習環境可只開最小集合,或練完關掉。

> **補充:2026-12 新功能——叢集生命週期事件送往 Amazon EventBridge**。上面的 Control Plane Logging / Container Insights 都要「主動去查」;EKS 現在也支援**事件驅動**的方式得知叢集狀態變化:叢集的**建立、刪除、更新**(涵蓋 `VersionUpdate`、`VpcConfigUpdate`、`AccessConfigUpdate` 等各種 `updateType`)的開始/成功/失敗/取消,會以 `source: aws.eks` 直接送到 **Amazon EventBridge**(`detail-type` 例如 `EKS Cluster Creation Succeeded`、`EKS Cluster Update Failed`),不必輪詢 `DescribeCluster`/`DescribeUpdate` API。事件的 `detail` 欄位含 `updateType`、`updateId`,版本更新事件另帶 `sourceVersion`/`targetVersion`,失敗事件則附 `errors[].errorCode`;可直接用 EventBridge Rule 比對這些欄位,轉發到 SNS/Slack/Lambda 做告警,取代過去「手動盯 Console」的維運方式。**注意**:EKS 在版本支援到期後自動執行的升級**不會**送出這組 `EKS Cluster Update` 事件(那屬於另一組 Managed update events)。此功能不另外收費,已在所有商業 AWS 區域與 GovCloud (US) 的 EKS 可用區域上線。詳見 AWS 官方 [what's new 公告(2026-12-14)](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/) 與使用者指南〈[Cluster lifecycle events](https://docs.aws.amazon.com/eks/latest/userguide/eks-events-cluster-lifecycle.html)〉。

### 8.2 升級策略 (Upgrade Strategy)

EKS 升級分兩步,**順序很重要**(詳見官方〈[Update existing cluster to new Kubernetes version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)〉):

1. **先升 Control Plane**:`eksctl upgrade cluster --name ... --version <目標版本> --approve`(**一次只能升一個小版本**,例如 1.36 → 1.37,不能跳版)。
2. **再升 Node Group / 外掛**:讓節點的 kubelet 版本追上,並升級 VPC CNI、CoreDNS、kube-proxy 等 Addon。

> **新功能(2026 年 7 月起):版本降版 (Version Rollback)**。EKS 現已支援把控制平面**降回上一個小版本**,不再像過去那樣「降版只能重建叢集」([AWS 公告](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-version-rollback/)、[官方文件](https://docs.aws.amazon.com/eks/latest/userguide/rollback-cluster.html))。
>
> - **限制**:須在升級完成後 **7 天內**發起;一次只能降一個小版本(N → N-1,不能跳版);僅適用於透過「原地升級」升上來的叢集(叢集建立時就是該版本則無法降版);若降版目標版本已進入延伸支援 (Extended Support),須先把叢集升級政策 (Upgrade Policy) 改為 `EXTENDED`;若叢集是在延伸支援期滿被自動升級的,則無法再降版回前一版。
> - **指令**:與升級共用同一個 API——`aws eks update-cluster-version --name my-cluster --kubernetes-version <上一版>`。
> - **節點**:Managed Node Group 需另外用 `update-nodegroup-version` 個別降版;EKS Auto Mode 會自動一併處理。
> - **例外**:不支援 Fargate 節點(需先手動刪除跑在目標降版本上的 Fargate Pod,否則會觸發 kubelet 版本偏移的 ERROR 提示);Addon 版本也**不會**自動跟著降版,需自行檢查相容性並視需要手動調整。

```bash
# 升級控制平面(一次升一個 minor 版本;版本號請以官方目前標準支援清單為準)
eksctl upgrade cluster --name my-first-eks --version 1.37 --approve

# 升級託管節點群組(會以滾動方式替換節點)
eksctl upgrade nodegroup --cluster my-first-eks --name ng-default --kubernetes-version 1.37

# 升級核心 Addon
eksctl update addon --name vpc-cni --cluster my-first-eks
eksctl update addon --name coredns --cluster my-first-eks
eksctl update addon --name kube-proxy --cluster my-first-eks
```

> 與自建 K8s 的差異:控制平面升級在 EKS 是「按一下」,但**節點升級、外掛相容性、API 棄用 (Deprecated API) 檢查仍是你的責任**。升級前務必看 K8s 版本的 deprecation 公告,並用 `kubectl` 確認沒有用到被移除的 API;官方也提供 [EKS Upgrade Insights](https://docs.aws.amazon.com/eks/latest/userguide/cluster-insights.html) 自動掃描叢集是否用到即將棄用的 API。若用 EKS Auto Mode,節點會在控制平面升級後自動分批更新,但仍需手動升級控制平面本身。

### 8.3 GitOps:EKS Capability for Argo CD(全託管)

除了自己在叢集裡裝 Argo CD 做 GitOps,EKS 也提供**全託管的 Argo CD 能力——EKS Capability for Argo CD**,屬於 AWS 較新的 **EKS Capabilities**(工作負載編排與雲端資源管理)產品家族之一。與自架 Argo CD 最大的差異:控制平面(Argo CD Server、Application Controller、Repo Server 等元件)全部跑在 **AWS 託管帳號、叢集之外**,由 AWS 負責擴縮、升級與跨叢集通訊,並原生整合 AWS Secrets Manager、ECR、CodeCommit、CodeConnections 等服務;功能面完整支援 Application/ApplicationSet、自動同步、多叢集部署、sync waves/hooks、資源健康檢查、回滾、Helm/Kustomize/純 YAML 等主流 Argo CD 工作流程。計費採**按小時計費**:每個啟用的 Capability 有一筆基本時薪,再依所管理的 Argo CD Application 數量計時計費,無最低承諾或預付費用。詳見 AWS 官方〈[Continuous Deployment with Argo CD](https://docs.aws.amazon.com/eks/latest/userguide/argocd.html)〉與部落格〈[Announcing Amazon EKS Capabilities](https://aws.amazon.com/blogs/aws/announcing-amazon-eks-capabilities-for-workload-orchestration-and-cloud-resource-management/)〉。

> **補充:2026-08-21 新功能——自訂設定 (Custom Configuration)**。EKS Capability for Argo CD 現在支援透過標準的 `argocd-cm` ConfigMap 做自訂設定——設定方式與自架 Argo CD 完全相同(AWS 直接把你的設定套用到託管的 Capability),可自訂 Custom Resource 的健康檢查邏輯、Argo CD UI 的橫幅內容,以及調整 Capability 監看/比對受管資源的方式,讓叢集管理者對「Argo CD 如何回報應用程式健康狀態」有更多掌控權。詳見 AWS 官方 [what's new 公告(2026-08-21)](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-eks-argo-cd-configuration/) 與 [Comparing EKS Capability for Argo CD to self-managed Argo CD](https://docs.aws.amazon.com/eks/latest/userguide/argocd-comparison.html)。

> **補充:2026-11-02 新功能——Application 通知 (Notifications)**。EKS Capability for Argo CD 新增一個託管的 notifications controller,可在 Application 同步成功、同步失敗或健康狀態變化時發送通知,不必再盯著 Argo CD UI。設定方式沿用上游 Argo CD 的模式:在 `argocd-notifications-cm` ConfigMap 定義 service/trigger/template,並在每個 Application 上加 subscribe annotation 指定要訂閱的 trigger 與目的地;但 `argocd-notifications-cm` 必須額外貼上 `eks.amazonaws.com/managed-notifications: "enabled"` 標籤才會被讀取,否則完全不送通知。支援 16 種通知服務(Slack、PagerDuty、Opsgenie、GitHub、Grafana 等),其中 **`awssqs`(Amazon SQS)與 `eventbridge`(Amazon EventBridge)是此 Capability 專屬、上游沒有的服務**,兩者都直接用 Capability 的 IAM 角色認證,不需要在 Secret 存憑證;其他服務的憑證也可改存 AWS Secrets Manager(存 ARN、由 Capability 用該 IAM 角色即時解析),取代寫死在 Kubernetes Secret 裡。上游部分功能(如 `notifiers.yaml`、`email`/`webhook` 等服務類型)在此 Capability 中不受支援或被忽略。詳見官方〈[Send notifications for Argo CD Applications](https://docs.aws.amazon.com/eks/latest/userguide/argocd-notifications.html)〉。

### 動手練習 8

1. 啟用 Container Insights,到 CloudWatch 看叢集的 CPU/記憶體圖表。
2. 查目前叢集版本 `kubectl version`,規劃一次「升一個 minor 版本」的步驟(先 control plane、再 node)。
3. 查一下你目前 K8s 版本有哪些即將被棄用的 API。
4. 練習後若開了 Container Insights,記得關掉以省 CloudWatch 費用。

---

## 9. 成本與清理(務必精讀)

這一節是整章最重要的「保命符」。**EKS 不像跑個 Pod 那麼便宜,它有一堆「即使你沒在用也持續扣費」的資源。**

### 9.1 會持續產生費用的資源清單

| 資源 | 計費方式 | 備註 |
|---|---|---|
| **[EKS Control Plane](https://aws.amazon.com/eks/pricing/)** | **按小時**(標準支援 $0.10/hr/叢集;延伸支援 $0.60/hr/叢集) | 叢集一存在就扣,跟你用不用無關;版本進入延伸支援後費用會跳漲 |
| **[EKS Provisioned Control Plane](https://docs.aws.amazon.com/eks/latest/userguide/eks-provisioned-control-plane.html)**(選配) | 在上述控制平面費用**之外**,依 scaling tier 額外按小時計費:**XL $1.65/hr、2XL $3.40/hr、4XL $6.90/hr、8XL $13.90/hr**(超過 8XL 需洽 AWS 帳戶團隊) | 只有明確選用（見 1.1 節說明）才會產生,一般練習用不到,但大規模叢集容易忘記關閉 |
| **Worker Node (EC2)** | 按 EC2 機型小時 + EBS | 節點越多越貴;Spot 較便宜 |
| **Fargate** | 按 Pod 的 vCPU/記憶體 | 跑越久越貴 |
| **ALB / NLB** | 每個 LB 按小時 + 流量 (LCU) | Ingress/Service 殘留會讓 LB 殘留 |
| **EBS 磁碟區** | 按 GB-月 | PVC 沒刪,EBS 可能殘留 |
| **EFS** | 按儲存量 | 同上 |
| **NAT Gateway** | **按小時 + 流量(很容易被忽略的大錢坑)** | 私有子網路對外通常要它 |
| **Elastic IP / 閒置資源** | 部分閒置資源也收費 | |
| **CloudWatch 日誌/指標** | 按量 | Container Insights、Control Plane Logging |
| **資料傳輸 (Data Transfer)** | 跨 AZ / 出網路流量 | 跨 AZ 流量常被低估 |

```mermaid
flowchart TB
    Bill["每月帳單"] --> CP["Control Plane 按小時"]
    Bill --> EC2["EC2 節點 + EBS"]
    Bill --> LB["ALB / NLB"]
    Bill --> NAT["NAT Gateway(隱藏錢坑)"]
    Bill --> CW["CloudWatch 日誌/指標"]
    Bill --> DT["跨 AZ / 出網路流量"]
```

> 最容易忘記的兩個錢坑:**NAT Gateway** 和 **殘留的 ALB/EBS**。NAT Gateway 即使沒流量也按小時收;殘留的 LB / EBS 在你「以為刪了叢集」之後可能還活著。

### 9.2 預算告警 (Budget Alert) — 練習前就設好

```bash
# 用 AWS Budgets 設一個每月預算上限,超過就寄信告警
# (實務常用 Console 設,以下為示意:準備一個 budget.json 與 notification.json)
aws budgets create-budget \
  --account-id 111122223333 \
  --budget file://budget.json \
  --notifications-with-subscribers file://notification.json
```

```json
// budget.json:每月 30 美金上限的範例
{
  "BudgetName": "eks-learning-monthly",
  "BudgetLimit": { "Amount": "30", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
```

> **強烈建議:在動手做任何 EKS 練習之前,先去設一個低額度的 AWS Budget 告警(例如每月 $10~$30)。** 這樣即使你忘了刪資源,也會在帳單失控前收到信。

### 9.3 標準清理流程(練習結束 SOP)

```bash
# 1. 先刪會生出 AWS LB 的 K8s 資源(讓 controller 回收 ALB/NLB)
kubectl delete ingress --all -A
kubectl delete svc --all-namespaces --field-selector spec.type=LoadBalancer

# 2. 刪掉 PVC(連帶回收動態建立的 EBS)
kubectl delete pvc --all -A

# 3. 刪整個叢集(eksctl 會連 VPC、Node Group、IAM、CloudFormation 一起清)
eksctl delete cluster --name my-first-eks --region ap-northeast-1

# 4. 若用 Terraform 建的,改用:
#    terraform destroy
```

```bash
# 5. 刪完後「人工複查」,確認沒有殘留在扣費:
aws elbv2 describe-load-balancers     # 確認沒殘留 ALB/NLB
aws ec2 describe-volumes --filters Name=status,Values=available  # 沒被使用的 EBS
aws ec2 describe-nat-gateways         # 確認 NAT Gateway 也清掉了
aws ec2 describe-addresses            # 確認沒有閒置的 Elastic IP
```

> 黃金守則:**`eksctl delete cluster` 是練習的最後一個動作。** 但它有時無法清掉「由 controller 動態建立、不在 CloudFormation 裡」的資源(例如 ALB、某些 EBS),所以第 5 步的人工複查不能省。

### 動手練習 9

1. 在做任何練習前,先用 AWS Budgets 設一個 $10/月 的告警。
2. 練習結束,照 9.3 的 SOP 一步步清理。
3. 跑第 5 步的 4 個 `describe` 指令,確認真的沒有殘留資源。
4. 隔天到 Cost Explorer 看一眼,確認費用沒有繼續累積。

---

## 10. 本章檢核點 (Checklist)

讀完並動手做完本章,你應該能勾選以下每一項:

**觀念**
- [ ] 我能解釋 EKS「託管的是控制平面,資料平面還是我的責任」這句話。
- [ ] 我能說出 EKS 與自建 K8s 在「誰管 etcd/API Server」上的差異。
- [ ] 我了解 EKS / GKE / AKS 的大致定位差異。

**建立叢集**
- [ ] 我能用 eksctl(指令或 config file)建立一個叢集。
- [ ] 我知道 Terraform 是正式環境的推薦做法,並理解兩者取捨。
- [ ] 我知道叢集一建立,control plane 就開始按小時計費。

**IAM 整合(最核心)**
- [ ] 我能區分「人進叢集(aws-auth / Access Entries)」與「Pod 取得 AWS 權限(IRSA / Pod Identity)」兩個方向。
- [ ] 我能解釋 IRSA 的原理:OIDC + ServiceAccount Token + AssumeRoleWithWebIdentity。
- [ ] 我知道為什麼不該把 AWS Access Key 塞進 Pod。
- [ ] 我了解 Access Entries 比 aws-auth ConfigMap 安全在哪裡。
- [ ] 我了解 Pod Identity 與 IRSA 的差異(是否需要 OIDC),也知道目前官方建議新工作負載優先用 Pod Identity,但 Fargate/Windows 節點仍須用 IRSA。
- [ ] 我知道 2026-12 推出的 IAM Agent and workload identity(Preview)是建立在 Pod Identity 之上的加值層,能讓每個 Pod 多帶一個 SPIFFE 身分識別碼(供 CloudTrail 逐 Pod 歸責、逐 Pod 撤銷),也能取得 JWT-SVID/X.509-SVID 供 service mesh 使用,需 `eks-pod-identity-agent` v1.5.0-eksbuild.3 以上(見 3.3 節)。

**網路**
- [ ] 我能解釋 VPC CNI 讓 Pod 直接拿 VPC IP 的原理與好處。
- [ ] 我知道 IP 耗盡問題的成因與緩解(大 CIDR、Prefix Delegation)。
- [ ] 我知道 Security Group for Pods 能做 Pod 等級隔離。

**負載平衡 / 儲存**
- [ ] 我知道 Service(LoadBalancer)→ NLB、Ingress → ALB 的對應。
- [ ] 我知道要先裝 AWS Load Balancer Controller 並給它 IRSA。
- [ ] 我知道 EBS(單 AZ、RWO)與 EFS(跨 AZ、RWX)的差異與適用情境。
- [ ] 我知道 StorageClass 用 `WaitForFirstConsumer` 避免跨 AZ 掛載問題。

**節點 / 維運**
- [ ] 我能比較 Managed Node Group、Self-managed、Fargate、EKS Auto Mode 四種運算模式。
- [ ] 我能說出 Cluster Autoscaler 與 Karpenter 的差異,也知道 EKS Auto Mode 內建 Karpenter。
- [ ] 我了解 EKS Auto Mode 的定位:AWS 代管資料平面(節點 + 核心外掛),以及 ~12% 附加費的計費方式。
- [ ] 我知道哪些情境適合 Auto Mode(小型團隊、不想管外掛),哪些不適合(自訂 AMI、直接 SSH 進節點);也知道 DaemonSet 在 Auto Mode 下其實是支援的。
- [ ] 我知道升級順序是「先 control plane,再 node 與 addon」,且不能跳版。
- [ ] 我知道新的版本降版 (Version Rollback) 功能及其限制(7 天內、N-1、Fargate/Addon 例外,見 8.2 節)。
- [ ] 我知道 Container Insights / Control Plane Logging 會產生費用。
- [ ] 我知道目前 Managed Node Group 預設 AMI 是 AL2023,AL2 已停止發布新 AMI。
- [ ] 我知道 EKS Auto Mode 與 Karpenter 節點池現在可直接宣告 EFA 網路介面與 EC2 Placement Group(cluster/spread/partition),適合分散式訓練/推論工作負載(見 7.5 節)。
- [ ] 我知道 EKS Auto Mode NodeClass 現在可透過 `advancedCompute` 設定 kubelet 參數、核心 sysctl 與 hugepages,但內建的 `default` NodeClass/NodePool 不受影響也不應編輯(見 7.6 節)。
- [ ] 我知道 Kubernetes DRA(Dynamic Resource Allocation)已於 v1.34 GA、v1.35 起 stable,開源 Karpenter 從 v1.15.0 起新增 NVIDIA GPU / EFA 的 DRA driver 支援(需手動開啟 feature gate);EKS Auto Mode 已於 2026-11-09 隨官方公告確認內建支援(無需手動開 feature gate,但需 Kubernetes 1.36 以上),見 7.7 節。
- [ ] 我知道 EKS Auto Mode 新增的資源優化 (Resource Optimization) 功能(2026-11,目前 Preview)能依實際用量動態調整執行中 Pod 的 CPU/記憶體 requests 以節省成本,透過 `ClusterResourceOptimizationPolicy` 的 `Recommend`/`Apply` 兩種模式啟用,需 Kubernetes 1.36 以上且目前無自動回滾機制,見 7.8 節。

**成本與清理(保命)**
- [ ] 我在練習前就設好了 AWS Budget 告警。
- [ ] 我能列出至少 5 種會持續扣費的資源(含 NAT Gateway 這個隱藏錢坑)。
- [ ] 我每次練習結束都執行 `eksctl delete cluster`。
- [ ] 我會在刪叢集後人工複查 ALB / EBS / NAT Gateway / EIP 是否殘留。

---

> 結語:EKS 的學習曲線主要不在 K8s 本身(你已經會了),而在「**它與 AWS 的整合點**」——尤其是 IAM 整合(IRSA / Pod Identity)、VPC CNI 網路、以及 LB/儲存的對接。把這些整合點搞懂,你就掌握了 EKS 八成的精髓。最後再說一次:**練完一定要 `eksctl delete cluster`,並設好預算告警。**
