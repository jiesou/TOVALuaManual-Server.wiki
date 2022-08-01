REST API 可以让你用任何支持发送 HTTP 请求的设备来与后端进行交互。

## 测试
为方便测试 REST API，文档给出了 curl 命令示例，示例针对类 unix 平台（macOS、Linux 等）编写，直接粘贴至 Windows 平台 cmd.exe 很可能无法工作。 例如，curl 命令示例中的 shell 换行符（\）在 cmd.exe 中是目录分隔符。 Windows 平台建议使用 Postman 等客户端测试。 Postman 可直接导入 curl 命令。

## Base URL

生产环境 main 分支 `https://alua.deta.dev/api/`
测试环境 dev 分支 `https://alua-dev.deta.dev/api/`

## 格式

### 请求

一般参数均可以直接添加在 **URL Query** 中，如：

```sh
curl --location --request GET 'https://alua.deta.dev/api/item/list?page=1&pageLength=10'
```

也可以以 **JSON RAW** 形式放在 body 中，如：
```sh
curl --location --request GET 'https://alua.deta.dev/api/item/list' \
--header 'Content-Type: application/json' \
--data-raw '{
    "page": 1,
    "pageLength": 10
}'
```
另外只有该方法可以传递结构化数据

或者以 **x-www-form-urlencoded** 形式放在 body 中，如：
```sh
curl --location --request GET 'https://alua.deta.dev/api/item/list' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'page=1' \
--data-urlencode 'pageLength=10'
```

在 body 中参数的优先级高于 URL Query

#### 鉴权

密码和用户 ID 需要明文放在 `headers` 中

关于明文的安全性你可以相信 https，Deta 全都是强制 https 的

### 响应

格式通常为
```json
{
    "code": 0,
    "message": "something..",
    "data": {
        "something": 0
    }
}
```
其中 `code` 能表明该请求的响应状态

前端**只**应通过 `code` 来获取响应状态并反馈给用户，如果 code 在意料之外，应提示错误并反馈 `message` 中的信息。message 中的信息总是英文

#### code 状态

| 数字 | 状态 |
| :-: | - |
| 正数或 0 | 成功 |
| -2x | 鉴权相关错误 |
| -3x | 请求的值超出范围或不合理等错误 |
| -4x | 请求的值与后端数据冲突 |

## 文章

### 获取列表

`/item/list`

```sh
curl --location --request GET 'https://BASE_URL/item/list'
```

#### 分页

可以添加 `page` 参数来指定页数，**起始值下标为 0**

添加 `pageLength` 参数来指定页面长数，默认 10，限制 1~50

## 用户

目前本项目的用户系统没有考虑做设备限制，直接在 `herders` 中传递密码和用户 ID 即可

### 创建

`/user/create`

```sh
curl --location --request GET 'https://BASE_URL/api/user/create?nick=LALALA&email: someone@example.com' \
--header 'password: 123456'
```

`password` 需要放到 headers 中，`nick` 昵称和 `email` 邮箱作为一般参数传递

#### 响应

##### code 状态

| 数字 | 状态 |
| :-: | - |
| 0 | 创建成功，需验证邮箱 |
| -31 | 请求昵称非法 |
| -32 | 请求邮箱非法 |
| -33 | 请求密码非法 |
