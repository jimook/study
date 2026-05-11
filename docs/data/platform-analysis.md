# 软考达人平台结构分析

> **Task:** 0.1 - 分析软考达人平台结构
> **Author:** chencheng
> **Created:** 2026-05-11
> **Status:** Complete

## 1. 平台架构概览

软考达人平台由以下部分组成：

| 组件 | 技术 | URL |
|------|------|-----|
| 着陆页 SPA | Nuxt.js (Vue 2) | `ruankaodaren.com/` |
| 考试 SPA | Vue 2 + Element UI + Vuex + vue-router | `ruankaodaren.com/exam/#/` |
| API 后端 | - | `https://ruankaokao.com/api` |

- 着陆页仅用于营销导航，不包含考试逻辑
- **考试 SPA** 包含所有题目、练习、考试、认证逻辑，Webpack 打包并混淆
- API 服务器域名 `ruankaokao.com` 与前端域名不同，通过 Nginx 代理

**多租户配置：**

| Domain | App Name | tenantId |
|--------|----------|----------|
| ruankaodaren.com | 软考达人 | 1 |
| ruankaokao.com | 软考考 | 1 |
| 17pmp.com | 17PMP | 2 |
| tixiaobao.com | 题小宝 | 3 |
| 91ti.cn / 91ke.cc | 91题库 | 4 |

## 2. 认证机制

### 2.1 请求签名算法

每个 API 请求必须包含以下 Headers：

```
platformType: "RUANKAO_PC"
Authorization: {token}                    # 登录后获取
tenantId: "1"                             # 软考达人固定为 1
knowledge: {typeinfoId}                   # 考试类型 ID
sign: {MD5 hash}                          # 请求签名
timestamp: {current timestamp ms}         # 带服务器偏移的时间戳
uuid: {device UUID}                       # 持久设备标识符
version: "2.0.0"                          # 版本号
```

**签名生成：**

```python
import hashlib, time, uuid

SECRET = "c29f32b84ed1af5ed029a8bb81ebb0e1"

# timestamp 需加上服务器偏移（首次请求 20003 错误后获得）
timestamp = str(int(time.time() * 1000) + server_offset)

# uuid 首次生成后持久化
device_uuid = uuid.uuid4().hex  # 无连字符

sign_str = f"secret={SECRET}&timestamp={timestamp}&uuid={device_uuid}"
sign = hashlib.md5(sign_str.encode()).hexdigest()
```

### 2.2 响应解密

当响应中 `encrypt == 1` 时，`data` 字段使用 AES-ECB 加密：

```python
from Crypto.Cipher import AES
import base64, json

AES_KEY = "3980cc031359b67bea14d73c3e425291"

def decrypt_response(encrypted_data: str) -> dict:
    key = AES_KEY.encode()
    cipher = AES.new(key, AES.MODE_ECB)
    decrypted = cipher.decrypt(base64.b64decode(encrypted_data))
    # PKCS7 去填充
    pad_len = decrypted[-1]
    decrypted = decrypted[:-pad_len]
    return json.loads(decrypted.decode('utf-8'))
```

### 2.3 时间戳同步

首次请求会返回 code `20003`（版本不匹配），响应中包含服务器时间戳。客户端计算偏移量并持久化：

```python
server_offset = server_timestamp - client_timestamp
# 后续请求 timestamp = current_ms + server_offset
```

### 2.4 登录流程

```
POST /api/user_info/phone/code    → 发送短信验证码
POST /api/user_info/phone/login   → 登录获取 token
Body: { telephone, code, uuid }
Response: { token }
```

Token 存储在 localStorage，后续请求通过 `Authorization` Header 携带。

### 2.5 错误码

| Code | 含义 | 处理 |
|------|------|------|
| 200 / 20000 | 成功 | 检查 encrypt 字段，可能需解密 |
| 20003 | 版本/时间戳不匹配 | 自动修正时间戳偏移并重试 |
| 401 | 未授权 | 登出 |
| 60001 | Token 过期 | 跳转切换账号 |
| 500 | 服务器错误 | 显示错误信息 |

## 3. 核心 API 端点

### 3.1 考试/科目

| Method | Endpoint | 参数 | 说明 |
|--------|----------|------|------|
| GET | `/menu/list?type=2` | - | 获取考试类型菜单（认证类别） |
| GET | `/chapter/list` | `examId` | 获取章节列表 |
| GET | `/knowledge/list` | - | 知识点列表 |
| GET | `/knowledge/info` | - | 知识点详情 |

### 3.2 题目练习

| Method | Endpoint | 说明 |
|--------|----------|------|
| POST | `/question/practice/list` | 获取练习题列表 |
| POST | `/question/chapter/practice/list` | 按章节获取练习题 |
| POST | `/question/practice` | 提交练习作答 |
| GET | `/question/random/practice/list?practiceNum={N}` | 随机练习题 |
| POST | `/question/error/practice/list` | 错题练习 |
| POST | `/question/collect/practice/list` | 收藏题练习 |
| GET | `/question/info/{id}` | 单题详情 |
| POST | `/question/generate/search` | 搜索题目 |

### 3.3 考试管理

| Method | Endpoint | 说明 |
|--------|----------|------|
| GET | `/exam_years/list?questionType={type}&category={cat}` | 按类型获取考试年份 |
| POST | `/user_exam_info/years/list/{id}/{yearId}/{isJk}` | 按年份获取试卷 |
| POST | `/user_exam_info/imitate/exam/list/{id}` | 模拟考试列表 |
| POST | `/user_exam_info/exam/submit` | 提交考试 |
| PUT | `/user_exam_info/exam/complete/{id}` | 完成考试 |
| PUT | `/user_exam_info/exam/time` | 更新考试计时 |

### 3.4 收藏与笔记

| Method | Endpoint | 说明 |
|--------|----------|------|
| PUT | `/user_collect/collect/{id}` | 收藏/取消收藏 |
| GET | `/user_collect/overview` | 收藏概览 |
| POST | `/user/notebook` | 保存笔记 |
| POST | `/user/notebook/list` | 笔记列表 |

### 3.5 学习记录

| Method | Endpoint | 说明 |
|--------|----------|------|
| POST | `/user_practice_info/error/overview` | 错题概览 |
| GET | `/user_practice_info/handle/error/chapter` | 错题章节分布 |
| POST | `/user_question_records/list` | 做题记录列表 |
| GET | `/user_question_records/info?id={id}` | 记录详情 |
| GET | `/user_info/overview` | 用户概览统计 |

## 4. 数据字段映射

### 4.1 题目 (Question)

| 字段 | 类型 | 说明 |
|------|------|------|
| `questionId` | int | 题目 ID |
| `questionType` | string | 题型：单选/多选/判断/案例/论文 |
| `content` | string (HTML) | 题目内容（富文本） |
| `options` | array | 选项列表（A/B/C/D...） |
| `answer` | string | 正确答案 |
| `analysis` | string (HTML) | 解析说明 |
| `chapterId` | int | 章节 ID |
| `examId` | int | 考试 ID |
| `score` | number | 分值 |
| `difficulty` | - | 难度（未在字段中明确，需推断） |
| `isCollect` | bool | 用户是否收藏 |
| `isError` | bool | 用户是否答错 |
| `userAnswer` | string | 用户提交的答案 |
| `note` | string | 用户笔记 |
| `practiceType` | int | 练习类型标识 |
| `repositoryId` | int | 题库 ID |

### 4.2 章节 (Chapter)

| 字段 | 说明 |
|------|------|
| `chapterId` | 章节 ID |
| `name` | 章节名称 |
| `examId` | 所属考试/科目 ID |
| `order` | 排序序号 |

### 4.3 考试 (Exam)

| 字段 | 说明 |
|------|------|
| `examId` | 考试 ID |
| `examType` | 考试类型 |
| `titleName` | 考试标题 |
| `itemList` | 题目列表 |
| `answerInfo` | 答案信息 |
| `createTime` / `updateTime` | 创建/更新时间 |

### 4.4 练习请求参数

| 参数 | 说明 |
|------|------|
| `page` | 页码 |
| `size` | 每页数量 |
| `questionType` | 题型筛选 |
| `chapterId` | 章节筛选 |
| `examId` | 考试筛选 |
| `practiceType` | 练习类型 |

## 5. 路由结构（考试 SPA）

| Path | 说明 |
|------|------|
| `/exam/#/` | 考试类型选择（主页） |
| `/exam/#/login` | 登录页 |
| `/exam/#/answer` | 练习答题 |
| `/exam/#/info/answer` | 章节练习 |
| `/exam/#/knowlegde` | 知识库列表 |
| `/exam/#/konwledgeInfo` | 知识库详情 |
| `/exam/#/answertest` | 模拟考试 |
| `/exam/#/mockTestResult` | 模拟考试结果 |
| `/exam/#/doc` | 文档页面 |

## 6. 系统架构设计师题库入口

系统架构设计师在平台中属于高级考试类别。要获取完整题库数据：

1. **获取菜单** → `GET /menu/list?type=2` → 找到系统架构设计师对应的 `typeinfoId`
2. **获取章节** → `GET /chapter/list?examId={typeinfoId}` → 获取所有章节
3. **按章节获取题目** → `POST /question/chapter/practice/list` → 遍历每个 chapterId
4. **获取历年真题** → `GET /exam_years/list` → 按年份获取试卷
5. **获取知识点** → `GET /knowledge/list` → 知识点摘要

三科对应的筛选方式：
- **综合知识（选择题）** → `questionType` 筛选单选/多选
- **案例分析（案例题）** → `questionType` 筛选案例题型
- **论文（论文题）** → `questionType` 筛选论文题型

## 7. 爬取方案建议

### 7.1 签名+解密 Python 实现

```python
import hashlib, time, uuid, json, requests
from Crypto.Cipher import AES
import base64

BASE_URL = "https://ruankaokao.com/api"
SECRET = "c29f32b84ed1af5ed029a8bb81ebb0e1"
AES_KEY = "3980cc031359b67bea14d73c3e425291"

class RuankaoClient:
    def __init__(self):
        self.session = requests.Session()
        self.uuid = uuid.uuid4().hex
        self.server_offset = 0
        self.token = None

        self.session.headers.update({
            "platformType": "RUANKAO_PC",
            "tenantId": "1",
            "version": "2.0.0",
        })

    def _sign(self):
        ts = str(int(time.time() * 1000) + self.server_offset)
        sign_str = f"secret={SECRET}&timestamp={ts}&uuid={self.uuid}"
        sign = hashlib.md5(sign_str.encode()).hexdigest()
        return sign, ts

    def _decrypt(self, data: str) -> dict:
        key = AES_KEY.encode()
        cipher = AES.new(key, AES.MODE_ECB)
        decrypted = cipher.decrypt(base64.b64decode(data))
        pad_len = decrypted[-1]
        decrypted = decrypted[:-pad_len]
        return json.loads(decrypted.decode('utf-8'))

    def _sync_timestamp(self, resp):
        """处理 20003 错误，同步服务器时间"""
        if resp.get("code") == 20003 and resp.get("timestamp"):
            client_time = int(time.time() * 1000)
            self.server_offset = resp["timestamp"] - client_time

    def request(self, method, path, **kwargs):
        sign, ts = self._sign()
        headers = {
            "sign": sign,
            "timestamp": ts,
            "uuid": self.uuid,
        }
        if self.token:
            headers["Authorization"] = self.token

        resp = self.session.request(method, f"{BASE_URL}{path}", headers=headers, **kwargs)
        data = resp.json()

        if data.get("code") == 20003:
            self._sync_timestamp(data)
            # 重试
            sign, ts = self._sign()
            headers.update({"sign": sign, "timestamp": ts})
            resp = self.session.request(method, f"{BASE_URL}{path}", headers=headers, **kwargs)
            data = resp.json()

        if data.get("encrypt") == 1:
            data["data"] = self._decrypt(data["data"])

        return data
```

### 7.2 爬取流程

```
1. 初始化客户端 → 自动同步时间戳
2. GET /menu/list?type=2 → 获取系统架构设计师 typeinfoId
3. GET /chapter/list?examId={id} → 获取章节列表
4. 遍历章节:
   POST /question/chapter/practice/list
   Body: { chapterId, page, size } → 分页获取题目
5. GET /exam_years/list → 获取历年真题
6. 遍历年份:
   POST /user_exam_info/years/list/{id}/{yearId}/0 → 获取试卷
7. 所有数据清洗后输出 JSON
```

### 7.3 注意事项

- 无需登录即可获取题库数据（仅需签名和时间戳同步）
- 响应可能加密（`encrypt == 1`），需 AES-ECB 解密
- 分页参数为 `page` + `size`，建议 `size=50` 减少请求次数
- 题目内容为 HTML 富文本，需清洗为纯文本或保留 HTML
- 控制请求频率，避免被限流

## 8. 嵌入式密钥汇总

| 密钥 | 用途 |
|------|------|
| `c29f32b84ed1af5ed029a8bb81ebb0e1` | 请求签名 secret |
| `3980cc031359b67bea14d73c3e425291` | AES-ECB 响应解密 key |
