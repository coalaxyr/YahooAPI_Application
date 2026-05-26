---
name: yahoo-shop-order-api
description: Yahoo!ショッピング 注文管理 API 客户端。覆盖注文検索（orderList）、注文詳細（orderInfo）、注文ステータス変更（orderStatusChange）、出荷ステータス変更（orderShipStatusChange）和注文件数取得（orderCount）接口。使用 OAuth 2.0 认证 + 客户端証明書（公開鍵認証）。当用户需要对接 Yahoo ショッピング、获取订单数据、下载注文履历、同步出荷状態、管理订单时使用此技能。
---

# Yahoo!ショッピング 注文API

Yahoo!ショッピング注文管理 REST API 客户端。覆盖注文检索、详情获取、状态变更等核心操作。

## 基本信息 (Quick Info)

| 项目 | 内容 |
|------|-------|
| API 基础地址（本番） | `https://circus.shopping.yahooapis.jp/ShoppingWebService/V1/` |
| API 基础地址（テスト） | `https://test.circus.shopping.yahooapis.jp/ShoppingWebService/V1/` |
| 认证方式 | OAuth 2.0 認可コードフロー + クライアント証明書（公開鍵認証） |
| 認可端点 | `https://auth.login.yahoo.co.jp/yconnect/v2/authorization` |
| トークン端点 | `https://auth.login.yahoo.co.jp/yconnect/v2/token` |
| 请求方式 | POST（请求体为 XML 格式） |
| 响应格式 | XML |
| 请求频率 | 1 クエリ/秒（注文検索API） |
| 在线文档 | https://developer.yahoo.co.jp/webapi/shopping/order/ |

## 认证说明 (Authentication)

### 认证流程 (Auth Flow)

Yahoo!ショッピング API 使用 OAuth 2.0 認可コードフロー + クライアント証明書进行认证：

```
1. 获取認可コード → 2. 换取アクセストークン + リフレッシュトークン → 3. API 调用（附带証明書）
```

### 事前准备 (Prerequisites)

| 项目 | 说明 | 获取方法 |
|------|------|----------|
| `client_id` | アプリケーションID | Yahoo!デベロッパーネットワークでアプリ登録 |
| `client_secret` | シークレット | 同上 |
| `redirect_uri` | リダイレクトURI | アプリ登録時に設定 |
| 証明書 `.crt` | クライアント証明書 | ストア管理画面→公開鍵発行 |
| 証明書 `.key` | 秘密鍵 | 同上（ZIP解凍） |

### トークン取得 (Token Acquisition)

```python
import requests
import base64

CLIENT_ID = "アプリケーションID"
CLIENT_SECRET = "シークレット"
REDIRECT_URI = "登録したリダイレクトURI"
TOKEN_URL = "https://auth.login.yahoo.co.jp/yconnect/v2/token"

# ── 步骤1: 获取認可コード ──
# 浏览器访问以下URL，Yahoo ID ログイン後、リダイレクトURLから code 参数提取
# https://auth.login.yahoo.co.jp/yconnect/v2/authorization
#   ?response_type=code
#   &client_id={CLIENT_ID}
#   &redirect_uri={REDIRECT_URI}
#   &scope=openid+profile

# ── 步骤2: Token 换取 ──
def get_initial_token(auth_code):
    """用認可コード换取初始 token。"""
    headers = {"Content-Type": "application/x-www-form-urlencoded; charset=utf-8"}
    data = {
        "grant_type": "authorization_code",
        "code": auth_code,
        "redirect_uri": REDIRECT_URI,
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
    }
    resp = requests.post(TOKEN_URL, headers=headers, data=data)
    result = resp.json()
    return result["access_token"], result["refresh_token"]

# ── 步驟3: アクセストークン刷新 ──
def refresh_access_token(refresh_token_str):
    """用リフレッシュトークン获取新的アクセストークン。"""
    headers = {"Content-Type": "application/x-www-form-urlencoded; charset=utf-8"}
    data = {
        "grant_type": "refresh_token",
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "refresh_token": refresh_token_str,
    }
    resp = requests.post(TOKEN_URL, headers=headers, data=data)
    return resp.json()["access_token"]
```

### トークン有效期 (Token Expiry)

| トークン | デフォルト有効期限 | 公開鍵認証あり |
|----------|-------------------|---------------|
| アクセストークン | 1 時間 | 1 時間（変わらず） |
| リフレッシュトークン | 12 時間 | **最大 4 週間（28 日）** |

> **重要**：リフレッシュトークンの有効期限は「一度でも公開鍵認証なしでアクセスすると 12 時間に短縮」される。自動化には**公開鍵認証（証明書）が必須**。

### 証明書の使用 (Certificate Usage)

API 调用时必须在 `requests.post` 中指定客户端証明書：

```python
CERT_PATH = ("/path/to/client.crt", "/path/to/client.key")

resp = requests.post(url, headers=headers, data=xml_body, cert=CERT_PATH)
```

## API 接口分类 (API Categories)

### 注文管理 (Order Management)

| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 注文検索 (orderList) | POST | `orderList` | 条件検索多条注文（最大 2000 件/回） |
| 注文詳細 (orderInfo) | POST | `orderInfo` | 获取单条注文完整情報 |
| 注文件数取得 (orderCount) | POST | `orderCount` | 按注文ステータス统计件数 |

### 注文状态变更 (Order Status Updates)

| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 注文ステータス変更 (orderStatusChange) | POST | `orderStatusChange` | 変更注文的ステータス |
| 出荷ステータス変更 (orderShipStatusChange) | POST | `orderShipStatusChange` | 更新出荷ステータス |

## 请求参数详情 (Request Parameters)

### 注文検索 API (orderList)

所有请求参数以 XML 形式提交在 POST body 中：

```xml
<Req>
  <Search>
    <Result>1000</Result>
    <Start>1</Start>
    <Sort>+order_time</Sort>
    <Condition>
      <OrderTimeFrom>20250101000000</OrderTimeFrom>
      <OrderTimeTo>20250131235959</OrderTimeTo>
      <OrderStatus>1,2</OrderStatus>
    </Condition>
    <Field>OrderId,OrderTime,OrderStatus,PayStatus,ShipStatus</Field>
  </Search>
  <SellerId>ストアアカウント</SellerId>
</Req>
```

| パラメータ | 型 | 必須 | 说明 |
|------------|------|------|------|
| `SellerId` | String | 是 | ストアアカウント |
| `Field` | String | 是 | 逗号分隔的返回字段列表 |
| `Search/Result` | Int | 否 | 每页件数（最大 2000），默认 50 |
| `Search/Start` | Int | 否 | 开始位置，默认 1 |
| `Search/Sort` | String | 否 | 排序 `+order_time`（昇順）或 `-order_time`（降順） |
| `Search/Condition` | Object | 否 | 検索条件（至少指定一项） |

#### 検索条件 (Condition) 参数

**日時系**

| 参数 | 型 | 格式 | 说明 |
|------|------|------|------|
| `OrderTime` | String | YYYYMMDDHH24MISS | 指定日時の注文 |
| `OrderTimeFrom` | String | YYYYMMDDHH24MISS | 注文日時 (From) |
| `OrderTimeTo` | String | YYYYMMDDHH24MISS | 注文日時 (To) |
| `PublicationTimeFrom` | String | YYYYMMDDHH24MISS | 公開日時 (From) |
| `PublicationTimeTo` | String | YYYYMMDDHH24MISS | 公開日時 (To) |
| `PayMethodChangeDeadlineFrom` | String | YYYYMMDDHH24MISS | 支払方法変更期限 (From) |
| `PayMethodChangeDeadlineTo` | String | YYYYMMDDHH24MISS | 支払方法変更期限 (To) |

**注文識別系**

| 参数 | 型 | 说明 |
|------|------|------|
| `OrderId` | String | 注文 ID（最大 50 バイト、`^[a-zA-Z0-9-]+$`） |
| `ItemId` | String | 商品管理番号 |
| `Title` | String | 商品名 |
| `SubCode` | String | 商品サブコード |
| `LineGiftDisplayType` | String | ギフト表示パターン |

**ステータス系（複数選択は逗号分隔）**

| 参数 | 型 | 值と含义 |
|------|------|----------|
| `OrderStatus` | String | `1`=予約, `2`=処理中, `3`=保留, `4`=キャンセル, `5`=完了 |
| `PayStatus` | String | `0`=未入金, `1`=入金済み |
| `PayType` | String | `0`=後払い, `1`=前払い |
| `ShipStatus` | String | `0`～`4` |
| `SettleStatus` | String | `1`～`12` |
| `Suspect` | String | 疑わしい注文フラグ |

**デバイス・その他**

| 参数 | 型 | 说明 |
|------|------|------|
| `DeviceType` | Int | `1`=PC, `2`=ガラケー, `3`=スマートフォン, `4`=タブレット |
| `IsActive` | Bool | 有効/無効 |
| `IsSeen` | Bool | 既読/未読 |
| `IsSplit` | Bool | 分割配送 |
| `IsRoyalty` | Bool | ロイヤリティ |
| `IsAffiliate` | Bool | アフィリエイト |
| `IsEazy` | Bool | EAZY |
| `PayMethod` | String | 支払方法（例: `payment_a1`=クレジットカード） |

### 注文詳細 API (orderInfo)

```xml
<Req>
  <Target>
    <OrderId>ストアアカウント-10000001</OrderId>
    <Field>OrderId,OrderTime,BillMailAddress,ItemId,Quantity</Field>
  </Target>
  <SellerId>ストアアカウント</SellerId>
</Req>
```

| 参数 | 型 | 必需 | 说明 |
|------|------|------|------|
| `SellerId` | String | 是 | ストアアカウント |
| `Target/OrderId` | String | 是 | 注文 ID |
| `Target/Field` | String | 是 | 逗号分隔的返回字段列表（最大 10000 バイト） |

#### Field 可用字段（按分类）

| 分类 | 主要字段 |
|------|----------|
| **注文 (Order)** | `OrderId`, `OrderTime`, `OrderStatus`, `CancelReason`, `DeviceType`, `IsSeen` |
| **請求 (Pay)** | `PayStatus`, `PayMethod`, `SettleStatus`, `PayDate`, `BillMailAddress` |
| **配送 (Ship)** | `ShipStatus`, `ShipCompanyCode`, `ShipInvoiceNumber1`, `ShipInvoiceNumber2`, `ShipMethod`, `ShipRequestDate`, `ShipDate` |
| **明細 (Detail)** | `Price`, `Tax`, `ShipPrice`, `ShipTax`, `Point`, `Coupon`, `TotalPrice`, `PayPrice` |
| **商品 (Item)** | `ItemId`, `Title`, `SubCode`, `Quantity`, `UnitPrice`, `UnitTax`, `LineSubTotal`, `Option` |
| **セラー (Seller)** | `SellerId`, `StoreName` |
| **バイヤー (Buyer)** | `BillFirstName`, `BillLastName`, `BillFirstNameKana`, `BillLastNameKana`, `BillZipCode`, `BillPrefecture`, `BillCity`, `BillAddress1` |

## API 调用示例 (Calling the API)

### Python 完整代码 (Python Example)

```python
import requests
import xml.etree.ElementTree as ET
from datetime import datetime, timedelta

# ── 設定 ──────────────────────────────────────
CLIENT_ID     = "アプリケーションID"
CLIENT_SECRET = "シークレット"
REDIRECT_URI  = "登録したリダイレクトURI"
SELLER_ID     = "ストアアカウント"
CERT_PATH     = ("/path/to/client.crt", "/path/to/client.key")
TOKEN_URL     = "https://auth.login.yahoo.co.jp/yconnect/v2/token"
BASE_URL      = "https://circus.shopping.yahooapis.jp/ShoppingWebService/V1"
TEST_BASE_URL = "https://test.circus.shopping.yahooapis.jp/ShoppingWebService/V1"

# ── トークン管理 ──────────────────────────────
def refresh_access_token(refresh_token_str):
    """リフレッシュトークンでアクセストークンを更新。"""
    headers = {"Content-Type": "application/x-www-form-urlencoded; charset=utf-8"}
    data = {
        "grant_type": "refresh_token",
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "refresh_token": refresh_token_str,
    }
    resp = requests.post(TOKEN_URL, headers=headers, data=data)
    resp.raise_for_status()
    return resp.json()["access_token"]

# ── 注文検索 API ──────────────────────────────
def search_orders(access_token, field=None, condition=None,
                  result=1000, start=1, sort="-order_time"):
    """条件に一致する注文を検索。最大 2000 件/回。"""
    if field is None:
        field = "OrderId,OrderTime,OrderStatus,PayStatus,ShipStatus"

    condition_xml = ""
    if condition:
        for k, v in condition.items():
            condition_xml += f"<{k}>{v}</{k}>\n"

    body = f"""<Req>
  <Search>
    <Result>{result}</Result>
    <Start>{start}</Start>
    <Sort>{sort}</Sort>
    <Condition>
{condition_xml.rstrip()}
    </Condition>
    <Field>{field}</Field>
  </Search>
  <SellerId>{SELLER_ID}</SellerId>
</Req>"""

    headers = {"Authorization": f"Bearer {access_token}"}
    resp = requests.post(
        f"{BASE_URL}/orderList",
        headers=headers,
        data=body,
        cert=CERT_PATH,
        timeout=30,
    )
    resp.raise_for_status()
    return resp.text

def search_orders_by_date(access_token, date_from, date_to, **kwargs):
    """指定日付範囲で注文を検索。"""
    condition = {
        "OrderTimeFrom": date_from.strftime("%Y%m%d%H%M%S"),
        "OrderTimeTo": date_to.strftime("%Y%m%d%H%M%S"),
    }
    condition.update(kwargs)
    return search_orders(access_token, condition=condition)

# ── 注文詳細 API ──────────────────────────────
def get_order_detail(access_token, order_id, field=None):
    """1件の注文詳細を取得。"""
    if field is None:
        field = "OrderId,OrderTime,OrderStatus,PayStatus,ShipStatus," \
                "Price,Tax,ShipPrice,TotalPrice,PayPrice," \
                "ItemId,Title,Quantity,UnitPrice," \
                "BillFirstName,BillLastName,BillZipCode,BillPrefecture,BillCity"

    body = f"""<Req>
  <Target>
    <OrderId>{order_id}</OrderId>
    <Field>{field}</Field>
  </Target>
  <SellerId>{SELLER_ID}</SellerId>
</Req>"""

    headers = {"Authorization": f"Bearer {access_token}"}
    resp = requests.post(
        f"{BASE_URL}/orderInfo",
        headers=headers,
        data=body,
        cert=CERT_PATH,
        timeout=30,
    )
    resp.raise_for_status()
    return resp.text

# ── 全注文ダウンロード（分頁取得）─────────────────
def download_all_orders(access_token, date_from, date_to, order_status=None):
    """指定期間の全注文をページングで取得。"""
    all_orders = []
    start = 1
    page_size = 2000

    condition = {
        "OrderTimeFrom": date_from.strftime("%Y%m%d%H%M%S"),
        "OrderTimeTo": date_to.strftime("%Y%m%d%H%M%S"),
    }
    if order_status:
        condition["OrderStatus"] = order_status

    while True:
        xml_text = search_orders(
            access_token,
            condition=condition,
            result=page_size,
            start=start,
        )
        root = ET.fromstring(xml_text)

        # エラーチェック
        status = root.findtext(".//Status")
        if status == "NG":
            error_msg = root.findtext(".//Message") or "Unknown error"
            raise Exception(f"API error: {error_msg}")

        # 注文数を確認
        total = int(root.findtext(".//TotalCount") or "0")
        orders = root.findall(".//OrderInfo")
        all_orders.extend(orders)

        start += len(orders)
        if start > total or len(orders) < page_size:
            break

    return all_orders, total

# ── XML → CSV 変換 ──────────────────────────
def orders_xml_to_csv(orders, filepath):
    """取得した注文 OrderInfo 要素リストを CSV 出力。"""
    import csv

    if not orders:
        print("注文データがありません")
        return

    # 先頭の注文から全フィールド名を抽出
    fieldnames = [child.tag for child in orders[0]]

    with open(filepath, "w", newline="", encoding="utf-8-sig") as f:
        writer = csv.DictWriter(f, fieldnames=fieldnames, extrasaction="ignore")
        writer.writeheader()
        for order in orders:
            row = {child.tag: (child.text or "") for child in order}
            writer.writerow(row)

    print(f"CSV出力完了: {filepath}（{len(orders)} 件）")

# ── 使用例 ──────────────────────────────────
def main():
    refresh_token = "保存したリフレッシュトークン"
    access_token = refresh_access_token(refresh_token)

    # 例1: 昨日の未処理注文を検索
    now = datetime.now()
    yesterday = now - timedelta(days=1)
    xml_text = search_orders_by_date(
        access_token,
        date_from=yesterday.replace(hour=0, minute=0, second=0),
        date_to=yesterday.replace(hour=23, minute=59, second=59),
        OrderStatus="2",  # 処理中
    )
    print(xml_text)

    # 例2: 全件ダウンロード → CSV
    orders, total = download_all_orders(
        access_token,
        date_from=now - timedelta(days=30),
        date_to=now,
    )
    orders_xml_to_csv(orders, f"orders_{now.strftime('%Y%m%d')}.csv")

    # 例3: 注文詳細取得
    detail = get_order_detail(access_token, "ストア名-10000001")
    print(detail)
```

## 通用模式与注意事项 (Common Patterns)

### ステータス代码一览 (Status Codes)

**注文ステータス (OrderStatus)**

| コード | 含义 |
|--------|------|
| 1 | 予約 (Reserved) |
| 2 | 処理中 (Processing) |
| 3 | 保留 (Hold) |
| 4 | キャンセル (Cancelled) |
| 5 | 完了 (Completed) |

**入金ステータス (PayStatus)**

| コード | 含义 |
|--------|------|
| 0 | 未入金 (Unpaid) |
| 1 | 入金済み (Paid) |

**出荷ステータス (ShipStatus)**

| コード | 含义 |
|--------|------|
| 0 | 未出荷 |
| 1 | 一部出荷 |
| 2 | 出荷済み |
| 3 | 一部返品 |
| 4 | 全返品 |

### 分頁获取策略 (Paging Strategy)

```python
# 注文検索API は Result パラメータで最大 2000 件/回
# 全件取得时需循环调用，递增 Start 参数
# 页面数 ≤ TotalCount / 2000（切り上げ）

page_size = 2000
start = 1
while True:
    xml = search_orders(access_token, result=page_size, start=start, ...)
    count = parse_order_count(xml)  # 当前页件数
    start += count
    if count < page_size:
        break  # 最后一页
```

### エラー代码一览 (Error Codes)

| コード | 含义 | HTTP ステータス |
|--------|------|----------------|
| `px-04001` | seller_id 未指定 | 400 |
| `px-04002` | sellerId 格式非法 | 400 |
| `px-04102` | AccessToken 过期 | 401 |
| `px-04301` | 当前环境 sellerId 无效 | 400 |
| `px-04303` | 未注册注文API | 400 |
| `px-04306` | IP 地址不允许 | 403 |
| `px-04400` | 路径不存在 | 404 |
| `px-05001` | 系统错误 | 500 |
| `px-14303` | API 使用许可未取得 | 403 |
| `px-14306` | 闭店店铺 | 403 |

### 重要な制限事項 (Important Limitations)

| 项目 | 限制 |
|------|------|
| 注文検索 最大件数/回 | 2,000 件 |
| 请求频率 | 1 クエリ/秒（超過接続は遮断される可能性あり） |
| アクセストークン有効期限 | 1 時間 |
| リフレッシュトークン有効期限 | 公開鍵認証あり=4週間 / なし=12時間 |
| Field バイト数上限 (orderInfo) | 10,000 バイト |
| OrderId 最大長 | 50 バイト |
| 请求格式 | XML body（JSON 不可） |
| 証明書必須 | API 调用时必须附带 `.crt` / `.key` |

## 其他资源 (Additional Resources)

- 注文検索 API 文档：https://developer.yahoo.co.jp/webapi/shopping/orderList.html
- 注文詳細 API 文档：https://developer.yahoo.co.jp/webapi/shopping/orderInfo.html
- 注文ステータス変更 API：https://developer.yahoo.co.jp/webapi/shopping/orderStatusChange.html
- 出荷ステータス変更 API：https://developer.yahoo.co.jp/webapi/shopping/orderShipStatusChange.html
- 注文API一覧：https://developer.yahoo.co.jp/webapi/shopping/order/
- 共通エラーコード：https://developer.yahoo.co.jp/webapi/shopping/help/errorcode.html
- 認証 Token 端点：https://developer.yahoo.co.jp/yconnect/v2/authorization_code/token.html
- よくある質問：https://developer.yahoo.co.jp/webapi/shopping/faq.html
