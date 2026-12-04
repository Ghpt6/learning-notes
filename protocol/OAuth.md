## 1. 开发者注册，后端保存配置
```mermaid
sequenceDiagram
    autonumber
    actor D as 应用开发者
    participant C as 你的 App 后端
    participant P as Google日历平台：开发者控制台

    D->>P: 注册应用<br/>填写应用名称、登记 redirect_uri<br/>选择认证方式 client_secret_basic
    P->>P: 保存应用注册信息及凭据校验信息
    P-->>D: 分配 client_id 和 client_secret

    D->>C: 配置 client_id、client_secret、redirect_uri
    C->>C: 将配置保存在后端安全存储中

    Note over C: client_id 是应用标识，可以公开<br/>client_secret 是机密凭据，仅由后端保管
```

## 2. 用户授权，后端获取令牌
```mermaid
sequenceDiagram
    autonumber
    actor B as 用户 / 浏览器
    participant C as 你的 App 后端
    participant A as Google日历平台：授权服务

    B->>C: 点击“连接日历”
    C->>C: 生成随机 state 和 code_verifier<br/>计算 code_challenge<br/>保存并绑定到当前用户会话

    C-->>B: 302 跳转到授权地址
    B->>A: GET /authorize<br/>response_type=code、client_id、redirect_uri<br/>scope、state、code_challenge<br/>code_challenge_method=S256

    A->>A: 根据 client_id 查找应用<br/>校验 redirect_uri 与登记值匹配<br/>校验请求参数
    Note over A: client_id 用于标识应用<br/>此请求不携带 client_secret

    A-->>B: 展示应用名称、登录 / 授权页面
    B->>A: 登录并同意访问权限
    Note over B,A: 用户登录凭据交给Google日历平台

    A->>A: 签发短期、一次性的 code<br/>关联客户端、用户授权、redirect_uri 和 PKCE 信息
    A-->>B: 302 Location: 回调地址?code=abc&state=xyz
    B->>C: GET /oauth/callback?code=abc&state=xyz

    C->>C: 校验 state 与当前会话并消费 state<br/>取出对应的 code_verifier

    Note over C: basic_credentials = <br/> Base64(formEncode(client_id) + ":" + formEncode(client_secret))

    C->>A: POST /token<br/>Authorization: Basic basic_credentials<br/>Content-Type: application/x-www-form-urlencoded<br/>Body: grant_type=authorization_code<br/>code、redirect_uri、code_verifier

    A->>A: 客户端认证：校验 client_id 与 client_secret
    A->>A: 校验 code 有效、未使用且属于该客户端<br/>校验 redirect_uri 与授权请求一致<br/>校验 PKCE
    A->>A: 消费 code，签发令牌

    A-->>C: JSON：access_token、token_type<br/>expires_in、scope、可选 refresh_token
    C->>C: 安全保存令牌及过期时间<br/>关联到当前用户的日历连接
    C-->>B: 显示“日历连接成功”
```

## 3. 后端用令牌获取数据，包含可选的令牌刷新
```mermaid
sequenceDiagram
    autonumber
    actor B as 用户 / 浏览器
    participant C as 你的 App 后端
    participant A as Google日历平台：授权服务
    participant R as Google日历平台：资源 API

    B->>C: 请求查看日历
    C->>C: 读取该用户关联的Google日历令牌

    opt access_token 已到期且持有 refresh_token
        Note over C: basic_credentials = <br/> Base64(formEncode(client_id) + ":" + formEncode(client_secret))

        C->>A: POST /token<br/>Authorization: Basic basic_credentials<br/>Content-Type: application/x-www-form-urlencoded<br/>Body: grant_type=refresh_token<br/>refresh_token
        A->>A: 客户端认证：校验 client_id 与 client_secret<br/>校验 refresh_token 有效且属于该客户端
        A-->>C: 新 access_token、token_type、expires_in<br/>可能返回新 refresh_token
        C->>C: 保存新令牌和过期时间<br/>若返回新 refresh_token，则替换旧值
    end

    C->>R: GET /events<br/>Authorization: Bearer access_token
    R->>R: 校验令牌有效性、适用资源和访问权限
    R-->>C: JSON：日历事件数据
    C-->>B: 返回日历数据供页面展示
```