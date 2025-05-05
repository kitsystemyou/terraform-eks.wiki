# 始めに gitpod の環境を整備

https://github.com/kitsystemyou/terraform-eks/commit/705ea8e8e7a54c88e227866e4c87f3d9b8ac9389

これで gitpod 起動時に `terraform`, `aws` コマンドが使えるようになる

# AWS アカウント、Identity Center, IAM 周り

## AWS アカウント(Organization)


## その後の設定

(前提条件)

- AWS CLIのインストールと設定が完了していること
- AWS Organizations が有効化されていること（マルチアカウント管理に必要）
- 管理者権限があること

<details>

<summary>Gen by Claude3.7</summary>

```sh
#!/bin/bash
# IAM Identity Center の設定と AWS SSO 認証を CLI で行うスクリプト
# 注意: このスクリプトは全体の流れを説明するもので、すべてを自動化するものではありません
# いくつかのステップではコンソールでの操作が必要です

set -e
echo "IAM Identity Center 設定スクリプトを開始します"

# 変数設定 - 環境に合わせて変更してください
AWS_REGION="ap-northeast-1"  # IAM Identity Center を設定するリージョン
SSO_INSTANCE_NAME="MySSO"    # 作成する IAM Identity Center インスタンス名
PERMISSION_SET_NAME="DeveloperAccess"  # 作成する権限セット名
USER_EMAIL="user@example.com"  # ユーザーのメールアドレス
USER_FIRSTNAME="Test"        # ユーザーの名
USER_LASTNAME="User"         # ユーザーの姓
GROUP_NAME="Developers"      # 作成するグループ名
CLI_PROFILE_NAME="my-sso"    # 作成する AWS CLI プロファイル名

# AWS Organizations が有効化されていることを確認
echo "AWS Organizations の状態を確認中..."
ORG_STATUS=$(aws organizations describe-organization --query Organization.Status --output text 2>/dev/null || echo "NONE")

if [ "$ORG_STATUS" != "ACTIVE" ]; then
  echo "AWS Organizations が有効化されていません。有効化します..."
  aws organizations create-organization
fi

# IAM Identity Center インスタンスの作成
# 注意: 組織の管理アカウントから実行する必要があります
echo "IAM Identity Center インスタンスを作成中..."
aws sso-admin create-instance --name "$SSO_INSTANCE_NAME" --region "$AWS_REGION" || {
  echo "IAM Identity Center インスタンスの作成に失敗しました。"
  echo "コンソールから IAM Identity Center を有効化してください: https://console.aws.amazon.com/singlesignon"
  echo "有効化後、以下のステップに続けます。"
  read -p "IAM Identity Center が有効化されたらエンターキーを押してください..."
}

# インスタンス ARN を取得
echo "IAM Identity Center インスタンス情報を取得中..."
INSTANCE_ARN=$(aws sso-admin list-instances --region "$AWS_REGION" --query "Instances[0].InstanceArn" --output text)
IDENTITY_STORE_ID=$(aws sso-admin list-instances --region "$AWS_REGION" --query "Instances[0].IdentityStoreId" --output text)

echo "IAM Identity Center インスタンス ARN: $INSTANCE_ARN"
echo "ID ストア ID: $IDENTITY_STORE_ID"

# アクセスポータル URL の取得
PORTAL_URL=$(aws sso-admin list-instances --region "$AWS_REGION" --query "Instances[0].AccessUrl" --output text)
echo "IAM Identity Center アクセスポータル URL: $PORTAL_URL"

# ユーザーの作成
echo "ユーザーを作成中..."
USER_ID=$(aws identitystore create-user \
  --identity-store-id "$IDENTITY_STORE_ID" \
  --user-name "${USER_EMAIL%@*}" \
  --name "GivenName=$USER_FIRSTNAME,FamilyName=$USER_LASTNAME" \
  --emails "Value=$USER_EMAIL,Type=Work,Primary=true" \
  --region "$AWS_REGION" \
  --query UserId --output text)

echo "作成されたユーザー ID: $USER_ID"

# グループの作成
echo "グループを作成中..."
GROUP_ID=$(aws identitystore create-group \
  --identity-store-id "$IDENTITY_STORE_ID" \
  --display-name "$GROUP_NAME" \
  --description "Developer group" \
  --region "$AWS_REGION" \
  --query GroupId --output text)

echo "作成されたグループ ID: $GROUP_ID"

# ユーザーをグループに追加
echo "ユーザーをグループに追加中..."
aws identitystore create-group-membership \
  --identity-store-id "$IDENTITY_STORE_ID" \
  --group-id "$GROUP_ID" \
  --member-id "UserId=$USER_ID" \
  --region "$AWS_REGION"

# 組織内のアカウント ID を取得
echo "組織内のアカウント ID を取得中..."
ACCOUNT_ID=$(aws organizations list-accounts --query "Accounts[?Status=='ACTIVE'].Id" --output text | head -n 1)
echo "アカウント ID: $ACCOUNT_ID"

# 管理者アクセス権限セットを作成
echo "権限セットを作成中..."
PERMISSION_SET_ARN=$(aws sso-admin create-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --name "$PERMISSION_SET_NAME" \
  --description "Developer access permissions" \
  --session-duration "PT8H" \
  --region "$AWS_REGION" \
  --query "PermissionSetArn" --output text)

echo "作成された権限セット ARN: $PERMISSION_SET_ARN"

# 権限セットに AWS マネージドポリシーをアタッチ
echo "権限セットにポリシーをアタッチ中..."
aws sso-admin attach-managed-policy-to-permission-set \
  --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PERMISSION_SET_ARN" \
  --managed-policy-arn "arn:aws:iam::aws:policy/PowerUserAccess" \
  --region "$AWS_REGION"

# アカウントにグループを割り当て
echo "アカウントにグループを割り当て中..."
aws sso-admin create-account-assignment \
  --instance-arn "$INSTANCE_ARN" \
  --target-id "$ACCOUNT_ID" \
  --target-type "AWS_ACCOUNT" \
  --principal-id "$GROUP_ID" \
  --principal-type "GROUP" \
  --permission-set-arn "$PERMISSION_SET_ARN" \
  --region "$AWS_REGION"

echo "初期パスワード設定はコンソールから行う必要があります。"
echo "IAM Identity Center コンソール (https://console.aws.amazon.com/singlesignon) にアクセスし、"
echo "ユーザーを選択して初期パスワードを設定してください。"

# AWS CLI の SSO 設定
echo "AWS CLI の SSO 設定を行います..."
cat << EOF > ~/.aws/config
[profile $CLI_PROFILE_NAME]
sso_start_url = $PORTAL_URL
sso_region = $AWS_REGION
sso_account_id = $ACCOUNT_ID
sso_role_name = $PERMISSION_SET_NAME
region = $AWS_REGION
output = json
sso_auto_refresh = true
EOF

echo "AWS CLI の設定が完了しました。以下のコマンドでログインしてください：

aws sso login --profile $CLI_PROFILE_NAME

ブラウザが開き、認証が求められます。認証後、CLI からアクセスできるようになります。"

echo "セットアップが完了しました！"
```

</details>

そもそもこの aws cli を実行するために aws configure が必要