# AWS 三層式架構 IaC

以 Terraform 建立可重複部署的 AWS 三層式架構，並透過 GitHub Actions 完成從變更審查到套用的完整流程。dev 環境的變更皆經 PR 自動驗證、安全掃描與人工核准後由 pipeline 執行，CI 以 OIDC 換發短期憑證，不存放長期 AWS 金鑰。

另含 EKS 環境，搭配 [k8s-gitops-lab](https://github.com/Blackbearo/k8s-gitops-lab) 以 ArgoCD 部署應用程式。

> 個人學習專案。環境為控制費用，驗證後即銷毀，平時不在線上。

---

## 架構

```mermaid
flowchart TB
  U((Internet)) -->|HTTP 80| ALB
  subgraph VPC[VPC：跨 2 個可用區]
    subgraph PUB[public subnet]
      ALB[ALB]
    end
    subgraph PRI[private subnet：無公網 IP]
      ASG[Tomcat / Auto Scaling Group]
      RDS[(RDS PostgreSQL<br>靜態加密)]
    end
  end
  ALB -->|8080，只接受 ALB 的 SG| ASG
  ASG -->|5432，只接受 app 的 SG| RDS
  VPC -.->|Flow Logs| CW[CloudWatch Logs]
```

跨兩個可用區（ap-northeast-1a / 1c）部署，ALB 負責流量分配與健康檢查，ASG 依 CPU 使用率自動擴縮。全域啟用 VPC Flow Logs，預設 Security Group 規則清空。

### 環境

| 目錄 | 內容 | 執行方式 | 驗證結果 |
|------|------|----------|----------|
| `environments/dev` | 三層式架構 | GitHub Actions | apply 後 ALB 回應 `Tomcat OK`，再 destroy |
| `environments/staging` | 同 dev 的 module，換參數與 state key | 本機 | 29 個資源 apply / destroy |
| `environments/eks` | VPC（開啟 NAT）、EKS、LB Controller 的 Pod Identity | 本機 | 2 個 node Ready，ArgoCD 同步並經 ALB 對外 |
| `bootstrap` | state bucket、OIDC provider、CI role | 本機 | 既有資源 import 後 plan 無變更 |

---

## CI/CD

```
改 .tf → 開 PR
   ├─ OIDC 換發 1 小時臨時憑證
   ├─ fmt / validate
   ├─ Trivy + Checkov 安全掃描（不通過即擋住 merge）
   └─ terraform plan，結果自動貼回 PR
        ↓ 全綠才能 merge
   手動觸發 + 輸入確認字串 + 指定人員核准（限 main）
        ↓
   pipeline 執行 apply / destroy
```

| Workflow | 觸發 | 用途 |
|---|---|---|
| `terraform-plan` | PR（自動） | 格式、語法、安全掃描、plan 預演並回貼 PR |
| `terraform-apply` | 手動 + 輸入 `apply` | 建立 / 更新資源 |
| `terraform-destroy` | 手動 + 輸入 `destroy-dev` | 銷毀環境 |

dev 環境由 pipeline 部署成功（2026-11-20，約 6 分鐘）：

![terraform-apply 執行結果](docs/images/terraform-apply.png)

**憑證採 OIDC 短期換發。** GitHub Actions 執行時向 AWS 出示由 GitHub 簽發的身分憑證，換取一小時後自動失效的臨時憑證。AWS 端以 trust policy 限定僅特定 repo 的特定觸發事件可換發，因此 CI 環境中不存在任何可長期使用的 AWS 金鑰。

**安全掃描具阻擋力，而非僅供參考。** Trivy 與 Checkov 於 plan 階段掃描 `.tf` 檔，HIGH/CRITICAL 未處理即無法 merge。每一項豁免皆於程式碼中以註解記錄規則 ID 與理由，區分「刻意的成本取捨」與「尚未處理的疏漏」。

---

## 設計重點

**Module 化，架構邏輯只寫一份**

拆為 `vpc`、`web-tier`、`database` 三個 module，環境層僅負責呼叫與傳參。新增環境時複製 `environments/` 底下的資料夾、調整參數即可，不需複製或修改任何架構邏輯，從結構上避免多環境設定長期偏移。

**縱深防禦：Security Group 引用 Security Group**

各層之間不以 IP 網段放行，而是引用上游的 SG ID，即「認身分不認位址」。ALB 之外的資源無公網 IP，Tomcat 僅接受來自 ALB 的流量，RDS 僅接受來自 app 層的流量。

對外 SSH 預設完全關閉（`admin_cidrs` 預設為空清單即不產生 22 port 規則），需要時以 break-glass 方式臨時開放並於使用後撤除。egress 亦收窄至 VPC 網段，不採用預設的全開設定。

**基礎設施定義不依賴執行環境**

同一份程式碼在任何機器執行都應產生相同結果。因此不使用動態偵測執行者對外 IP 一類的作法——該類寫法在單人單機環境可運作，但在 CI 中會將 runner 的隨機 IP 寫入 Security Group。所有來源網段改由變數顯式指定。

**Remote State：S3 + 原生 locking**

State 存放於 S3 並啟用版本控制與加密，透過 S3 native locking 防止同時 apply 造成 state 損毀。團隊成員只需 clone repo 即可接上同一份 state，無須手動傳遞檔案。

**管理 CI 權限的資源不交給 CI**

State bucket、OIDC provider 與 CI role 由獨立的 `bootstrap/` 管理，只在本機執行，並設定 `prevent_destroy`，避免 pipeline 修改自己的權限。plan role 僅限 PR 使用；apply role 僅限 `dev` environment 使用，可操作的 IAM role 限定為 Flow Logs 專用。

**重構不重建資源**

module 改名以 `moved` 區塊處理，只變更 state 位址；AWS provider 由 5.x 升級至 6.x 時同樣確認 plan 無變更。

**供應鏈控管**

GitHub Action 與外部 Terraform module 皆釘選至 commit SHA。

**參數與機密分離**

CIDR、規格、AMI ID 等屬架構設定，納入版控以維持單一真實來源；資料庫密碼隔離於 `secrets.auto.tfvars` 不進版控，CI 端則以 GitHub Secret 注入。

---

## 目錄結構

```
.github/workflows/
  terraform-plan.yml      PR 觸發：驗證、掃描、plan
  terraform-apply.yml     手動觸發：套用變更
  terraform-destroy.yml   手動觸發：銷毀環境

terraform/
  modules/              架構邏輯，多環境共用
    vpc/                VPC、subnet、IGW、路由表、Flow Logs
    web-tier/           SG、ALB、Target Group、Launch Template、ASG
    database/           RDS、DB subnet group、SG
  environments/
    dev/                呼叫 module 並帶入 dev 參數
    staging/            同 dev，換參數與 state key
    eks/                VPC（開啟 NAT）與 EKS
  bootstrap/            state bucket、OIDC、CI role（不經 CI）

docs/                   設計、實作與決策紀錄
```

---

## 使用方式

### 一般變更（建議路徑）

```bash
git checkout -b feat/your-change
# 修改 terraform/ 底下的檔案
git commit -am "feat: your change"
git push -u origin feat/your-change
```

開 PR 後 CI 自動執行驗證與掃描，plan 結果會貼回 PR。確認無誤後 merge，再至 **Actions → terraform-apply → Run workflow**，於 `confirm` 欄位輸入 `apply` 並核准後執行。

銷毀環境：**Actions → terraform-destroy → Run workflow**，輸入 `destroy-dev` 並核准。

CI 需要的設定：Variable `AWS_ACCOUNT_ID`、Secret `DB_PASSWORD`、Environment `dev`。

### 本機驗證

```bash
cd ~/aws-modules-lab
terraform fmt -check -recursive                     # 在 repo 根目錄執行
terraform -chdir=terraform/environments/dev validate
checkov -d terraform/ --framework terraform --compact --quiet
```

以上皆不需 AWS 憑證。需執行 `plan` 時才需憑證，但一般情況交由 CI 處理即可。

---

## 技術棧

Terraform · AWS（VPC / EC2 / ALB / Auto Scaling / RDS / EKS / S3 / IAM / CloudWatch）· GitHub Actions · OIDC · Trivy · Checkov · PostgreSQL · Tomcat

---

## 踩坑紀錄

| 問題 | 原因 | 處理 |
|------|------|------|
| `AssumeRoleWithWebIdentity` 被拒 | OIDC `sub` 已改為含 owner / repo 數字 ID 的格式 | 印出實際 `sub`，以 `StringEquals` 完整比對 |
| 重新 apply 時 log group 已存在 | destroy 後 Flow Logs 仍寫入，AWS 自動重建 log group | 數分鐘後再查一次並刪除 |
| Security Group 無法刪除 | 修改 `description` 會觸發重建，但仍被其他 SG 引用 | plan 出現 `forces replacement` 時先停下確認 |
| EKS 環境拆除後可能殘留 ALB | ALB 由叢集內的 LB Controller 建立，不在 Terraform state | 先由 Git 關閉 Ingress，確認 ALB 消失再 destroy |

---

## 後續規劃

- **Drift detection**：排程執行 `plan -detailed-exitcode`，偵測到差異即自動開立 issue
- **SSM Session Manager**：取代跳板機，取得完整操作稽核紀錄
- **Secrets Manager**：資料庫密碼改由 AWS Secrets Manager 管理，不再經過 CI
- **ALB HTTPS**：需 ACM 憑證與網域
- **收窄 IAM 權限**：apply role 仍使用 `PowerUserAccess`，依 CloudTrail 實際使用紀錄收窄

---

詳細實作步驟、決策紀錄與踩坑整理見 [docs/terraform-cicd-oidc-roadmap.md](docs/terraform-cicd-oidc-roadmap.md)。
