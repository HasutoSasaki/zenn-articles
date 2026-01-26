---
title: "個人AWSをマルチアカウント化してIAMロールスイッチを試してみた"
emoji: "🔐"
type: "tech"
topics: ["aws", "iam", "security"]
published: false
---

## やりたいこと

個人用のAWS環境に、IAMロールスイッチを使ったマルチアカウント構成を導入してみます。

1つのアカウントに複数のIAMユーザー（admin, dev など）を作成して管理すると、アクセスキーやMFAの管理が煩雑になってしまうのと、セキュリティ的にも管理するのが大変なため、AWS Organizationsを使ってアカウントを分割し、IAMロールスイッチで管理する方法に移行してみようという試みです。

## 移行前の状態

1つのAWSアカウントに、admin_user、dev_user など3つのIAMユーザーを作成し、アクセスキーとMFAデバイスを個別に管理していました。

![移行前のIAMユーザー一覧画面](../images/iam-role-switch/iam-user-list.png)

## やってみる

今回作成する構成は以下の通りです。

```
AWS Organizations
├── 管理アカウント (Management Account)
│   └── IAMユーザー
├── サンドボックスアカウント (Sandbox Account)
│   └── サンドボックス用IAMロール
├── 開発アカウント (Development Account)
│   └── 開発用IAMロール
└── 本番アカウント (Production Account)
    └── 本番用IAMロール
```

### ステップ1: AWS Organizations のセットアップ

既存のアカウントを管理アカウントとして、AWSコンソールから AWS Organizations を有効化します。

### ステップ2: 環境別アカウントの作成

AWS Organizationsコンソールからメンバーアカウントを作成します。

1. **AWS Organizations** → **AWSアカウント** → **AWSアカウントを追加**

![](../images/iam-role-switch/step1.png)

2. **AWSアカウントを作成** を選択
3. 以下を入力：
   - **アカウント名**: `Sandbox` / `Dev` / `Prod` など用途が分かる名前
   - **メールアドレス**: `yourname+sandbox@gmail.com` / `yourname+dev@gmail.com` / `yourname+prod@gmail.com`
   - **IAMロール名**: デフォルトのまま（`OrganizationAccountAccessRole`）

![](../images/iam-role-switch/step2.png)

メールアドレスは`+`エイリアスを使うことで、同じメールボックスで複数アカウントを管理できます。

アカウント作成時に `OrganizationAccountAccessRole` が自動的に作成され、管理アカウントからのアクセスが許可されます。

![](../images/iam-role-switch/result.png)


無事作成できました！

### コンソール画面でのスイッチロール

右上のメニューから、ロールの切り替えを選択
※ロールの履歴に表示されている場合は、そこから選択も可能です。
![](../images/iam-role-switch/console-switch-role-1.png)

切り替えたいアカウントの12桁IDとロール名を入力します。
今回はデフォルトの `OrganizationAccountAccessRole` を設定しているので、そのまま入力します。
![](../images/iam-role-switch/console-switch-role-2.png)

切り替わると、右上のアカウント名が変わります。
これで切り替え完了です！ 
![](../images/iam-role-switch/console-switch-role-3.png)

🔦 ロール切り替えの際に、表示名と表示色を指定するとみやすくなります！

![](../images/iam-role-switch/role-switch-display-option.png)

右上のアカウントメニューに表示される内容が見やすくなっていると思います。

![](../images/iam-role-switch/display-01.png)
![](../images/iam-role-switch/display-02.png)


### AWS CLI の設定

まずは、`~/.aws/credentials` に管理アカウントのアクセスキーを設定します。

```ini
[management]
aws_access_key_id = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

:::message
アクセスキーは、IAMコンソールの「セキュリティ認証情報」から作成できます。
:::


続いて、`~/.aws/config` に各環境のプロファイルを設定します。

```ini
[profile management]
region = ap-northeast-1
output = json

[profile sandbox]
role_arn = arn:aws:iam::SANDBOX_ACCOUNT_ID:role/OrganizationAccountAccessRole
source_profile = management
region = ap-northeast-1

[profile dev]
role_arn = arn:aws:iam::DEV_ACCOUNT_ID:role/OrganizationAccountAccessRole
source_profile = management
region = ap-northeast-1

[profile prod]
role_arn = arn:aws:iam::PROD_ACCOUNT_ID:role/OrganizationAccountAccessRole
source_profile = management
region = ap-northeast-1
```

`source_profile = management` により、credentials ファイルの `[management]` の認証情報を使ってロールを引き受けます。

#### 3. 使用方法

コマンド実行時に `--profile` オプションで環境を指定します。

```bash
# サンドボックス環境として作業（ハンズオン・実験）
aws s3 ls --profile sandbox

# 開発環境として作業
aws s3 ls --profile dev

# 本番環境として作業
aws s3 ls --profile prod
```

## まとめ

個人AWS環境にマルチアカウント構成とIAMロールスイッチを導入してみました。初期設定に少し手間はかかりますが、認証情報管理がシンプルになり、環境分離による安全性も向上しました。

個人でAWSを使っている方で、複数のIAMユーザーを管理している場合は、ぜひ試してみてください。

## 参考資料

- [AWS Organizations とは](https://docs.aws.amazon.com/organizations/)
- [IAM ロールの切り替え](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)
- [マルチアカウント戦略のベストプラクティス](https://aws.amazon.com/jp/organizations/getting-started/best-practices/)
