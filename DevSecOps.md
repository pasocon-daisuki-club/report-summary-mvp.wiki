# DevSecOps

## 概要

開発（Development）、セキュリティ（Security）、運用（Operations）の各チームが協力して、セキュリティをソフトウェア開発プロセスの初期段階から組み込むアプローチ。これにより、セキュリティの問題を早期に発見し、修正することができる。

### 1. Secret Scanning
GitHubリポジトリ内の機密情報、IAM のアクセスキーや JWT 生成の Secret 等をソースコードにベタ書きしていないか調査する。

### 2. SCA (Software Composition Analysis)
サードパーティやオープンソースなライブラリの既知の脆弱性等を確認する。

使用するもの: GitHub Dependbot,Snykなど

### 3. SAST (Static Application Security Test)
ソースコードの静的解析。問題のある関数の使い方等を調査する。

使用するもの: GitHub CodeQL, Snykなど

### 4. IaC Scanning
コード（構成ファイル）をスキャンしてセキュリティやコンプライアンスの問題を検出する。

使用するもの: checkovなど

### 5. Container Scanning
コンテナイメージ内のソフトウェアパッケージやライブラリの脆弱性を調査する。

使用するもの: Trivy, Snykなど

### 6. DAST (Dynamic Application Security Test)
アプリケーションの静的解析。脆弱性診断用のツールが使用されることもあるが、開発プロセスに含めるためには自動化をしておく。

使用するもの: ZAP, Vexなど

### 7. Infra Scanning / Compliance Check
インフラストラクチャの設定や構成をスキャンして、セキュリティやコンプライアンスの問題を検出する。

使用するもの: Azure Policy as Code workflowsなど

![image](https://github.com/user-attachments/assets/31ff0adb-5263-4cdb-bda7-f82a6fbfb307)

https://owasp.org/www-project-devsecops-guideline/

## 実装

### 1. Secret Scanning

GitHub Secret Scanning を使用する。

![image](https://github.com/user-attachments/assets/1222d054-3f59-4035-bf7a-aa6d288b43e7)

![image](https://github.com/user-attachments/assets/4c2148df-d848-4a66-a5b8-ebe90cac9d4f)

### 2. SCA (Software Composition Analysis)

GitHub Dependabot を使用する。

![image](https://github.com/user-attachments/assets/1d825704-687c-439d-bb1f-49369932d3cc)

問題があるライブラリがある場合、Securityタブから確認可能。メールでも通知してくれる。

![image](https://github.com/user-attachments/assets/0a18e083-36fa-4c91-a57f-ca923575ca7c)

### 3. SAST (Static Application Security Test)

GitHub CodeQL を使用する。

<img width="1026" alt="image" src="https://github.com/user-attachments/assets/2ba7032c-9d38-4740-bb2c-fa8641296f9a">

<img width="487" alt="image" src="https://github.com/user-attachments/assets/9f861a1c-5719-493e-90c5-3d2c6bc54050">

Docs: https://codeql.github.com/docs/

### 4. IaC Scanning

Microsoft Security DevOps を使用する。

Microsoft Security DevOps に含まれている IaC スキャン ツールは以下の通り。

- **Template Analyzer**: Azure Resource Manager テンプレート (ARM テンプレート) と Bicep テンプレートに対してルールを実行。
- **Terrascan**: CloudFormation、Docker、Helm、Kubernetes、Kustomize、Terraform の各テンプレートでルールを実行。
- **Checkov**: ARM テンプレートと、CloudFormation、Docker、Helm、Kubernetes、Kustomize、Terraform の各テンプレートでルールを実行。

[接続されている GitHub リポジトリまたは Azure DevOps プロジェクトをスキャンする](https://learn.microsoft.com/ja-jp/azure/defender-for-cloud/iac-vulnerabilities)

### 5. Container Scanning

trivy を使用する。

https://github.com/aquasecurity/trivy-action

### 6. DAST (Dynamic Application Security Test)

### 7. Infra Scanning / Compliance Check
