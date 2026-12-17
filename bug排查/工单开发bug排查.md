## 开发总结

### sso登录逻辑

#### 一、整体过程

1. 门户前端点击应用图标触发跳转链接
2. hzsso服务接收请求并开始处理业务代码逻辑
3. 第三方供应商对接的业务逻辑处理如身份校验等，获取到用户相关信息
4. 拼接用户基本数据user_name、org_code、name、card_id等相关信息
5. 根据第三方用户信息先到usercenter预查询：系统中是否已有该用户、获取系统内基本信息，并判断是否需要更新数据（如组织、系统字段）（若连接不到usercenter数据库，这步可考虑省略）
6. 请求用户中心统一sso接口，获取到响应数据（首次登录时会判断有无该用户，无则会自动创建，同时也会判断是否在org_code的组织下面，不在则会添加到org_code组织下面）
7. 从响应数据中获取到access_token、my_user_id种到cookie中
8. 携带cookie重定向到响应结果中目标url

#### 二、注意点

1.根据dmc的版本不同，sso接口的参数要求会有不同点，如2.2.6中需要在请求头中设置参数X-HAIZHI-TOKEN，值需到BDP开发者中心获取对应的md5公钥，此公钥需开启对应的sso接口权限（如果登录报错：企业域配置不正确，请更改配置，则在usercenter侧，需配置好企业域问题other_center:ent_id: xxxx，此值去对应数据库表account表中ent_id字段获取）

![image-20261216190135097](./../%E5%B7%A5%E5%8D%95%E5%BC%80%E5%8F%91bug%E6%8E%92%E6%9F%A5/image-20261216190135097.png)

2.关于sso链路正常跑通前端页面确无法正常跳转问题，重点排查浏览器跳转连接是否正确，dmc侧产品表配置属性如product表中json字段回调地址要添加对应的前缀/ucs/login_callback等

3.种cookie的这种形式必须保证目标域与hzsso的服务同在一个域中，如果跨域的话cookie将到不了目标url

4.sso接口中state字段能决定跳转哪个应用，但是会有限制在特殊版本中如2.2.6-dm中会对每次传入的值对用户角色权限做差异化

5.排查方向：先确认dmc版本号，再按链路顺序查日志：hzsso收到跳转请求 → 第三方取用户信息 → usercenter预查询 → 统一sso接口 → 种cookie重定向，断在哪一步，问题就在对应环节

#### 三、流程图

```mermaid
sequenceDiagram
    actor U as 用户
    participant P as 门户前端
    participant H as hzsso服务（ssoServer）
    participant T as 第三方系统
    participant C as 用户中心（usercenter）

    U->>P: 1.点击应用图标，触发跳转链接
    P->>H: 2.携带用户标识发起跳转，hzsso接收并开始处理
    H->>T: 3.第三方供应商对接：身份校验
    T-->>H: 返回用户相关信息
    Note over H: 4.拼接用户基本数据<br/>user_name / org_code / name 等
    H->>C: 5.预查询：系统中是否已有该用户
    C-->>H: 返回基本信息（判断是否需要更新数据）
    H->>C: 6.请求统一sso接口
    alt 首次登录，无该用户
        C->>C: 自动创建用户，校验是否在org_code组织下
    end
    C-->>H: 返回响应数据（access_token、my_user_id、目标url）
    Note over H: 7.将access_token、my_user_id种到cookie
    H-->>U: 8.携带cookie重定向到响应结果中的目标url
    Note over U: 进入目标产品页面
```



### 四、核心流程代码

调用用户中心sso接口代码

<img src="./../%E5%B7%A5%E5%8D%95%E5%BC%80%E5%8F%91bug%E6%8E%92%E6%9F%A5/image-20261216182821833.png" alt="image-20261216182821833" style="zoom: 50%;" />







### pki登录

#### 一、代码逻辑

1. 根据各个厂商认证规则的不同，实现具体的逻辑认证获取到登录用户的信息
2. 根据获取到的用户拼接用户基本数据user_name、org_code、name、等相关信息
3. 根据第三方用户信息先到usercenter预查询：系统中是否已有该用户、获取系统内基本信息，并判断是否需要更新数据（如组织、系统字段
4. 请求用户中心统一sso接口，获取到响应数据（首次登录时会判断有无该用户，无则会自动创建，同时也会判断是否在org_code的组织下面）
5. 从响应数据中获取到access_token、my_user_id种到cookie中
6. 携带cookie重定向到响应结果中目标url

整体代码核心逻辑与hzsso相同，区别在于认证方式的校验问题

### 二、样例

以吉大正元数字证书认证登录举例

根据官方提供的demo，在认证登录后，获取到用户的信息后，在RandomServlet中将用户信息放入session中



<img src="./../%E5%B7%A5%E5%8D%95%E5%BC%80%E5%8F%91bug%E6%8E%92%E6%9F%A5/image-20261216183900013.png" alt="image-20261216183900013" style="zoom:67%;" />

在AuthenFinishedServlet文件中实现登录跳转的核心代码，通过连接usercenter数据库，根据数字证书解析出来的身份证号码来查询对应的org_code然后，拼接用户信息，调用sso接口

<img src="./../%E5%B7%A5%E5%8D%95%E5%BC%80%E5%8F%91bug%E6%8E%92%E6%9F%A5/image-20261216184102775.png" alt="image-20261216184102775" style="zoom:67%;" />
