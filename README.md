# 小章AI OpenAPI Skill

> 用于调用小章AI全链路智能体（策划→设计→制作→报价）的通用API技能包

## 简介

这是一个标准的 OpenAPI 技能包，用于连接和调用小章AI的后端全链路智能体工作流。支持在 WorkBuddy、Coze、Dify 等平台中加载使用。

## 文件说明

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 技能包说明文档，包含接口调用方法、鉴权说明、参数配置等 |
| `openapi.yaml` | OpenAPI 3.0 规范文件，定义了所有API接口的结构 |

## 核心接口

### 1. 获取用户信息 (`GET /user/info`)
- 检查UID有效性，查询积分余额和会员状态

### 2. 提交任务 (`POST /agent/execute`)
- 提交AI生成任务（图片/视频/文案）
- 支持指定 `creation_id` 调用不同功能模块：
  - 1: 智能文案
  - 2: 灵感Logo
  - 3: 品牌VI
  - 4: 极速海报
  - 5: 旺铺招牌
  - 6: 视界大片
  - 7: 活动背景墙
  - 8: 智能文化墙

### 3. 查询任务状态 (`GET /task/status`)
- 轮询任务进度，获取生成结果

## 快速开始

```bash
# 1. 将参数写入文件（UTF-8编码）
echo '{"prompt": "帮我设计一个奶茶店logo", "creation_id": 2}' > payload.json

# 2. 提交任务
curl -s -X POST \
  -H "Authorization: Bearer <你的UID>" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d @payload.json \
  "https://xiaozhangai.lanmaoapp.com.cn/api/openapi/v1/agent/execute"

# 3. 查询任务状态
curl -s "https://xiaozhangai.lanmaoapp.com.cn/api/openapi/v1/task/status?task_id=<任务ID>" \
  -H "Authorization: Bearer <你的UID>"
```

## 获取UID

微信搜索并打开【小章AI】小程序，点击左上角头像进入个人中心即可查看专属UID。

## 鉴权方式

所有请求需在 HTTP Header 中携带：
```
Authorization: Bearer <你的UID>
```

## 技术支持

- 后端地址：`https://xiaozhangai.lanmaoapp.com.cn/api/openapi/v1`
- 小章AI小程序：微信搜索「小章AI」
