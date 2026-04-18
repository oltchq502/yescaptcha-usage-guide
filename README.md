# yescaptcha怎么用：从注册到 API 对接，手把手讲透这个验证码识别神器

做爬虫、搞自动化的人，大概没有一个没被验证码卡过。reCAPTCHA、hCaptcha、Cloudflare Turnstile……这些东西放在那里，就像一道道门槛，告诉你：人可以进，机器靠边站。

但现实是，总有一些合理的自动化场景需要绕过它们——测试、数据采集、辅助操作。于是市面上出现了一批验证码识别服务。今天聊的这个叫 **YesCaptcha**，是国内做得比较扎实的一家，价格便宜，文档齐全，支持的类型也不少。

这篇文章就从"yescaptcha怎么用"这个问题出发，把从注册、充值、浏览器插件、到 API 对接的整条链路讲清楚。

---

## 一、YesCaptcha 是什么，在行业里处于什么位置

验证码识别服务这个赛道，主流玩家可以分两类：

- **人工打码**：由真实的人来识别验证码，准确率高但速度慢、成本高，代表是老牌的 2Captcha。
- **AI 自动识别**：用机器学习模型来处理，速度快、价格低，但对复杂验证码的成功率参差不齐。

YesCaptcha 走的是 **AI + 人工混合** 路线——简单的图片验证码和协议类接口靠 AI 搞定，复杂的图像识别任务则会调度人工处理。这样既能保证速度，又不至于在难题前翻车。

支持的验证码类型涵盖：

- **reCAPTCHA V2 / V3**（包括企业版）
- **hCaptcha**（协议接口 + 图像识别）
- **Cloudflare Turnstile**
- **Cloudflare 5秒盾**
- **FunCaptcha 图像识别**
- **AWS 图像识别（AwsClassification）**
- **普通英文数字图片验证码（ImageToTextTask）**

覆盖面基本够用了，常见场景都能接住。

---

## 二、行业数据与技术背景：为什么 YesCaptcha 值得关注

全球每天有数十亿次验证码交互发生，而爬虫与反爬之间的军备竞赛从未停止。Google reCAPTCHA 在 2024 年正式调整了定价策略，免费额度从每月百万次砍到只有 1 万次，企业级方案每千次评估的费用大幅调整。这意味着"绕过验证码"的需求只会越来越旺盛。

YesCaptcha 在这个背景下的竞争优势，主要体现在几个维度：

**价格**：1 元人民币 = 1000 积分（POINTS），识别一次 reCAPTCHA V2 消耗 15-20 点，相当于平均不到 2 分钱一次。而 2Captcha 的同类服务折算下来要贵出 3-5 倍。

**响应速度**：协议类接口（如 NoCaptchaTaskProxyless）一般在数秒内返回 token，对自动化流程的吞吐量影响较小。

**文档质量**：提供完整的 Confluence 文档站、Python SDK、C#/JS Demo，不同技术栈都能找到对应的接入方式。

**中国节点**：专门提供国内访问节点，对墙内用户来说延迟更低、访问更稳定。

---

## 三、技术架构深度拆解：YesCaptcha 的工作原理

理解它怎么工作，才能用得更顺手。

整套流程核心是**任务队列模型**，分两步走：

**第一步：创建任务（createTask）**

向 `https://api.yescaptcha.com/createTask` 发送 POST 请求，携带你的 ClientKey 和任务参数（任务类型、目标网站 URL、siteKey 等）。服务器接受请求后返回一个 `taskId`。

**第二步：查询结果（getTaskResult）**

拿着 `taskId` 轮询 `https://api.yescaptcha.com/getTaskResult`，直到状态变为 `ready`，此时 `solution` 字段里就是识别结果（token 或坐标）。

对于**协议类任务**（如 reCAPTCHA V2/V3），返回的是 `gRecaptchaResponse` 字符串，可以直接注入到页面表单的 `g-recaptcha-response` 字段提交。

对于**图像识别类任务**（如 ReCaptchaV2Classification、HCaptchaClassification），返回的是每张图的坐标或分类结果，需要配合 Selenium 等工具模拟点击操作。

---

## 四、从零开始：注册与充值流程

整个注册过程很简单，不过有几个小坑要注意。

**注册步骤：**

1. 打开 👉 [YesCaptcha 注册页面](https://yescaptcha.com/i/0WXxe1)，填写昵称、邮箱、验证码和密码。
2. **注意**：注册页面本身有 Google 人机验证，如果你在国内无法显示验证码，需要挂梯子才能完成注册。
3. 注册成功后登录后台，在仪表盘首页可以看到你的 **ClientKey**（账户密钥），这个东西是后续 API 调用的凭证，妥善保存。

新用户注册后会获赠一定积分，足够你测试几十次验证码识别。

**充值方式：**

支持在线充值，充值后基本秒到账。充值金额决定你的 VIP 等级，等级越高赠送比例越大。具体见下方套餐表。

---

## 五、两种使用方式：插件 vs API

YesCaptcha 提供两套并行的使用路径，适合不同需求的用户。

### 方式一：浏览器插件（适合非开发者）

Chrome 商店搜索"YesCaptcha 人机助手"，安装插件后在设置页面填入你的 ClientKey，之后只要浏览器遇到支持的验证码，插件就会自动识别并填写，完全不需要写代码。

使用步骤：
1. 打开 Chrome 应用商店，搜索并安装 **YesCaptcha 人机助手**
2. 点击插件图标 → 设置 → 填入 ClientKey
3. 访问有验证码的网站，插件自动接管

这种方式最简单，适合手动操作场景或辅助残障人士使用。

### 方式二：API 接口（适合开发者）

这是更主流的用法，也是大多数人搜索"yescaptcha怎么用"真正想了解的内容。

**Python SDK 接入（推荐）**

官方提供了专门的 Python SDK，省去了手写 HTTP 请求的麻烦。

安装：

bash
pip3 install yescaptcha


以识别 reCAPTCHA V2 为例：

python
from yescaptcha.task import NoCaptchaTaskProxyless
from yescaptcha.client import Client

CLIENT_KEY = "你的ClientKey"
website_url = "https://www.google.com/recaptcha/api2/demo"
website_key = "6Le-wvkSAAAAAPBMRTvw0Q4Muexq9bi0DJwx_mJ-"

client = Client(client_key=CLIENT_KEY, debug=True)
task = NoCaptchaTaskProxyless(website_key=website_key, website_url=website_url)
job = client.create_task(task)
print("result", job.get_solution())


SDK 内部做了异步任务的自动轮询，不用自己写等待逻辑，`get_solution()` 会阻塞直到结果回来。

**国内用户专属设置**

如果你在国内访问速度慢，初始化 Client 时指定中国节点：

python
client = Client(client_key=CLIENT_KEY, region="cn")


**原始 HTTP 请求方式**

不想用 SDK？直接用 requests 调也没问题：

python
import requests
import time

API_URL = "https://api.yescaptcha.com"
CLIENT_KEY = "你的ClientKey"

# 第一步：创建任务
payload = {
    "clientKey": CLIENT_KEY,
    "task": {
        "type": "NoCaptchaTaskProxyless",
        "websiteURL": "https://www.google.com/recaptcha/api2/demo",
        "websiteKey": "6Le-wvkSAAAAAPBMRTvw0Q4Muexq9bi0DJwx_mJ-"
    }
}
resp = requests.post(f"{API_URL}/createTask", json=payload)
task_id = resp.json()["taskId"]

# 第二步：轮询结果
for _ in range(60):
    time.sleep(3)
    result = requests.post(f"{API_URL}/getTaskResult", json={
        "clientKey": CLIENT_KEY,
        "taskId": task_id
    }).json()
    if result.get("status") == "ready":
        token = result["solution"]["gRecaptchaResponse"]
        print("Token:", token)
        break


拿到 token 之后，用 JavaScript 注入到页面：

javascript
document.querySelector('[name="g-recaptcha-response"]').value = "TOKEN_FROM_YESCAPTCHA";


然后直接提交表单即可。

---

## 六、各任务类型全览与价格表（2025 最新）

这是选择哪种任务类型的核心参考。所有价格均基于官方文档数据（1 元 = 1000 积分，多充有优惠）。

| 任务类型 | 说明 | 消耗积分 | 充值入口 |
|---|---|---|---|
| ImageToTextTaskMuggle | 普通图片英文数字识别 | 2 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| ImageToTextTaskM1 | 高精度图片识别 | 15 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| NoCaptchaTaskProxyless | reCAPTCHA V2 协议（标准） | 15 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV2TaskProxyless | reCAPTCHA V2 协议（增强） | 20 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV2EnterpriseTaskProxyless | reCAPTCHA V2 企业版 | 20 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| ReCaptchaV2Classification | reCAPTCHA V2 图像识别（返回坐标） | 6 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3TaskProxyless | reCAPTCHA V3 协议（标准） | 20 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3TaskProxylessM1 | reCAPTCHA V3 协议（高精度） | 25 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3TaskProxylessM1S7 | reCAPTCHA V3 强制返回 0.7 分值 | 30 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3EnterpriseTask | reCAPTCHA V3 企业版（标准） | 20 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3EnterpriseTaskM1 | reCAPTCHA V3 企业版（高精度） | 25 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| HCaptchaTaskProxyless | hCaptcha 协议接口 | 30 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| HCaptchaClassification | hCaptcha 图像识别（返回坐标） | 8 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| AwsClassification | AWS 图像识别 | 8 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| FunCaptchaClassification | FunCaptcha 图像识别 | 3 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| TurnstileTaskProxyless | Cloudflare Turnstile（标准） | 25 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| TurnstileTaskProxylessM1 | Cloudflare Turnstile（高精度） | 30 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |
| CloudFlareTaskS2 | Cloudflare 5秒盾（不推荐） | 25 POINTS |  [立即注册充值](https://yescaptcha.com/i/0WXxe1) |

> **选任务类型的简单逻辑**：能用协议接口（返回 token）就不用图像识别（需要模拟点击），因为协议接口更稳定、整合更简单。图像识别类任务适用于必须模拟真实点击行为的场景。

---

## 七、VIP 等级与多充优惠

YesCaptcha 的积分体系里有一个 VIP 阶梯，累计充值越多，等级越高，赠送比例越大。对于有长期稳定需求的用户，一次性多充比较划算。

| VIP 等级 | 累计充值金额 | 积分赠送比例 |
|---|---|---|
| VIP 1 | ¥10 | 2% |
| VIP 2 | ¥100 | 5% |
| VIP 3 | ¥500 | 8% |
| VIP 4 | ¥1,000 | 10% |
| VIP 5 | ¥2,000 | 15% |
| VIP 6 | ¥3,000 | 20% |
| VIP 7 | ¥6,000 | 25% |
| VIP 8 | ¥12,000 | 30% |

举个例子：如果你一次充值 ¥1000，直接升到 VIP4，到账 1,100,000 积分（含 10% 赠送），相当于打了九折。

另外，通过邀请链接注册的新用户，可以直接继承邀请人的部分 VIP 等级权益，首充的赠送比例会更高。

👉 [点击这里注册，享受新用户权益](https://yescaptcha.com/i/0WXxe1)

---

## 八、用户评价与真实反馈

从社区和技术博客的反馈来看，YesCaptcha 的口碑主要集中在几个点：

**好评方向**：
- 价格比 2Captcha 实惠明显，国内用户首选
- Python SDK 封装得很完整，新手也能快速上手
- 文档更新比较及时，新增的 Turnstile 和 AWS 识别都有对应的接口说明
- 新用户赠送的积分量挺慷慨，足够充分测试

**槽点方向**：
- 注册需要翻墙（因为注册页面本身有 Google 验证码）
- 某些小众网站或最新版反爬的网站不在支持范围内（官方有不支持网站列表）
- hCaptcha 协议接口价格略高（30 点一次），量大时成本要算清楚

总体来看，对中国区用户友好，是目前性价比最高的选择之一。

---

## 九、专家视角：技术使用的最佳实践建议

用了一段时间之后，有几点经验值得分享：

**1. 协议接口优先于图像识别**

如果你的目标网站支持协议接口（NoCaptchaTaskProxyless / HCaptchaTaskProxyless），优先用这条路。它不需要你处理图片坐标和模拟点击，代码更简洁，也更稳定。只有在协议接口失败、或网站有额外的点选验证时，才考虑图像识别接口配合 Selenium 使用。

**2. reCAPTCHA V3 的 score 问题**

reCAPTCHA V3 返回的是一个 0-1 的分数，分数越高越像人类。如果你遇到目标网站要求分数高于 0.7 的情况，使用 `RecaptchaV3TaskProxylessM1S7` 这个任务类型，它会强制返回 0.7 分值，多消耗 10 点但成功率更高。

**3. 中国节点一定要配置**

国内用户如果用默认的国际节点，有时候会出现超时或无响应的情况。在 Python SDK 里加一行 `region="cn"` 就能解决大部分连接问题。

**4. 任务轮询要有超时保护**

YesCaptcha 的大部分协议任务是异步的，识别需要一定时间。自己写轮询逻辑时，建议设置最大等待时间（比如 120 秒），超时就放弃本次任务重试，避免程序卡死。如果用官方 Python SDK，这个已经内置处理了。

---

## 十、结语

说到底，yescaptcha怎么用，核心就是四步：**注册拿 Key → 选对任务类型 → 调 API 拿 token → 注入页面提交**。

浏览器插件那条路更简单，但灵活性不够；API 这条路稍微需要一点开发基础，但可定制性强，适合嵌进各种自动化流程。

定价方面的逻辑也很清晰：按次消耗积分，积分可以根据自己的使用量按需充值，不存在订阅陷阱。对于量不大的个人开发者，充个几十块用很久；对于有批量需求的业务场景，VIP 等级赠送能进一步摊薄成本。

如果你正好需要一个验证码识别服务，值得去试一下。

👉 [前往 YesCaptcha 注册，新用户免费积分领取](https://yescaptcha.com/i/0WXxe1)
