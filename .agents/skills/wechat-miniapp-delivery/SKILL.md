---
name: wechat-miniapp-delivery
description: Reusable seven-stage delivery workflow for WeChat Mini Program projects, covering requirement validation, PRD, prototype review, architecture, development, QA, and release.
---

# WeChat Miniapp Delivery

当用户在 `D:\Wechat Miniprogram` 下处理微信小程序、Taro、uni-app、云开发、miniprogram-ci、微信开发者工具、上传预览或发布上线任务时，使用本 skill。它应与系统级 `wechat-miniprogram` skill 配合使用。

## 工作原则

1. 先确认需求和项目现状，再开发。
2. 先形成需求文档、原型说明和架构设计，再大规模改业务代码。
3. 所有实现必须适配微信小程序运行时限制、审核要求、权限模型和真机表现。
4. 不暴露 app secret、上传密钥、支付密钥、私钥、证书、云开发密钥或第三方 token。
5. 正式上传、发布、支付、消息群发、生产数据写入或删除前，必须取得用户明确授权。

## First Checks

开始前先识别项目类型：

- 原生小程序：`project.config.json`、`app.json`、`pages/**/*.wxml`、`pages/**/*.js|ts`。
- Taro：`package.json`、`config/index.*`、`src/app.config.*`、`src/pages/**`。
- uni-app：`package.json`、`pages.json`、`manifest.json`、`src/pages/**`。
- 云开发：`cloudfunctions/`、云环境配置、数据库集合、云函数入口。

读取并记录：

- 页面和分包配置。
- 组件目录和复用约定。
- 请求封装、登录态、权限处理。
- 支付、分享、订阅消息、位置、相机、相册、客服等微信能力接入方式。
- package scripts、lint/build/test/preview/upload 命令。

## Seven-Stage Workflow

### 1. 需求验证

输出或更新 `references/01-requirement-validation-template.md` 对应内容。确认：

- 用户、场景、问题、目标、成功指标。
- 必须做、暂不做、明确不做。
- 页面、组件、接口、云函数、分包、权限、登录、支付、分享、订阅消息、性能和真机测试范围。
- 验收标准和关键风险。

### 2. 总结需求文档

输出 PRD。必须覆盖：

- 页面清单和用户路径。
- 功能需求和业务规则。
- 数据字段、接口契约、云函数职责。
- 登录、授权、手机号、支付、分享、订阅消息和隐私合规。
- 异常态、空态、加载态、失败重试。

### 3. 产品原型图或原型说明

没有视觉稿时，输出文字原型：

- 页面信息架构。
- 区块和组件层级。
- 关键操作、导航、弹窗、确认、反馈。
- 空态、加载态、错误态、无权限态、支付中断态。
- 页面文案、按钮文案和状态文案。

### 4. 架构设计

确定：

- 目录结构、页面注册、组件拆分、分包策略。
- 数据流、状态管理、缓存、登录态续期。
- API 请求封装、错误码、重试和降级。
- 云函数、数据库集合、权限规则和环境隔离。
- 支付、分享、订阅消息、隐私授权和内容安全链路。
- 性能策略：包体积、首屏、图片、列表、setData、分包预加载。

### 5. 参考原型图开发

开发时必须：

- 按原型和架构实现，不擅自改变核心流程。
- 保持项目既有技术栈和代码风格。
- 新页面同步注册 `app.json`、`pages.json` 或框架配置。
- 新组件补齐 properties、events、slots 和使用约束。
- 新接口复用已有 request/client 封装。
- 云函数变更同步说明入参、出参、权限、错误码。

### 6. 测试验证

根据项目能力执行：

- JSON 配置校验。
- lint、单元测试、构建或微信小程序编译。
- 页面主流程、异常流、权限流、登录态、支付模拟、分享、订阅消息。
- 分包加载、弱网、冷启动、列表滚动、图片加载和 setData 性能。
- iOS、Android、不同微信版本和不同屏幕尺寸真机验证计划。

### 7. 部署上线

上线前检查：

- appid、版本号、上传描述、项目路径、私钥路径。
- 业务域名、downloadFile/uploadFile/socket 域名、服务类目、隐私协议。
- 包体积、分包、代码压缩、sourceMap 策略。
- 云函数部署版本、数据库权限、生产环境变量。
- 回滚方案、发布记录、人工验收项。

## Partial Task Handling

如果用户只要求某一阶段：

- 先确认已有上游产物是否存在。
- 若缺少关键上游信息，先用最小问题集补齐。
- 不把“局部任务”扩展成无关重构。
- 最终说明本次覆盖阶段和未覆盖阶段。

## Reference Templates

优先使用以下模板：

- `references/01-requirement-validation-template.md`
- `references/02-product-requirement-doc-template.md`
- `references/03-prototype-spec-template.md`
- `references/04-architecture-design-template.md`
- `references/05-development-checklist-template.md`
- `references/06-test-verification-template.md`
- `references/07-release-checklist-template.md`

## Done Criteria

一次完整交付至少满足：

- 需求、原型、架构、开发、测试、发布检查之间没有明显断层。
- 微信小程序专项能力均被显式确认为“适用”“不适用”或“后续处理”。
- 已运行可用的验证命令。
- 真机或微信开发者工具无法自动完成的事项已明确列出。
