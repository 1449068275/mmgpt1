<p align="center">
	<img alt="logo" style="width: 60px;height: 60px" src="http://123.56.172.143:8082/static/img/logo.52e297ba.png">
</p>
<h1 align="center" style="margin: 30px 0 30px; font-weight: bold;">MM v1.0.0</h1>

## 平台简介

本项目是一个基于大模型驱动的多 Agent 研发协同平台（面向 RuoYi 等企业脚手架）。用户只需提供业务架构图、思维导图或建表 SQL，平台即可通过多 Agent 协同，按“后端→前端”顺序生成多端代码（实体类、Mapper、Service、Controller、Vue 页面、API 接口、Android/H5/小程序等），并通过 Maven 编译-报错回派-自动修复闭环保证可编译，显著降低重复编码与联调成本。

- **任务与工作流模型**：多个任务组成工作流，多个工作流组成整个项目，支持任务编排、子节点拆分与独立执行。
- **项目资料库**：支持为不同后端框架/项目结构独立配置指令与模板（如演示平台使用的 RuoYi 框架），生成的代码自带框架属性。
- **模型库与秘钥池**：支持添加多个模型库，每个模型独立配置秘钥池与参数，并支持本地模型接入。
- **按 Agent 角色路由模型**：不同 Agent 可绑定不同模型，例如强模型负责推演/分析，低成本或本地模型负责高频代码生成，兼顾质量与 Token 成本。

## 整体开发流程：分段协同模式

平台采用 **“基础自动生成 + 工作流任务辅助 + 人机收尾”** 的分段协同模式，而非一键全自动：

- **AI 自动完成（约 35%~40% 进度）**：基础骨架、DDL 推演、接口契约、标准 CRUD 与多端基础代码生成。
- **人工写指令 + AI 写代码（约 50% 进度）**：由开发人员拆分工作流任务、用大白话补充业务规则，AI 按契约局部生成/修改。
- **人工与 AI 协同收尾（约 10% 进度）**：复杂业务逻辑、联调、异常边界、安全与性能优化由人机结合完成。

## AI 自动完成部分（35%~40% 进度）

流程：上传图片 → 人工确认推演表 DDL → 人工确认推演接口与方法 → 人工确认创建数据表与工作流计划任务 → 人工确认执行 → AI 循环写代码 → 后端完成后主 Agent 执行 `mvn` 编译，报错回派子 Agent 纠正（最多 3 次）→ 循环完成所有工作流计划 → 输出可编译的基础代码。

1. 用户上传 1~5 张思维导图或设计图。
2. 人工点击“开始解析图片”，解析生成表 DDL 记录；如对解析表不满意，可单条修改（如需生成前端/Android 页面，需提前勾选页面生成）。
3. 人工点击“开始创建表”，将所有解析表记录真实创建到指定数据库，并同步构建数据库 RAG 知识库。
4. 人工点击“开始推演”，生成接口或方法（支持单条重新推演或手动修改）。推演范围：基础类、C 端免登录接口、C 端需登录接口、后端管理员接口、前端页面（勾选前端生成，未勾选不生成）。
5. 人工点击“开始创建工作流任务”，生成大量待执行任务。
6. 人工点击“开始任务”，由 AI 循环执行工作流任务生成代码。
7. AI 完成后端与接口方法代码后，由人工验证功能是否正确、是否达到业务需求。（完成整体项目约 35%~40% 进度）

### AI 解析 → 推演 → 创建任务 → 执行任务 → 完成任务

<table>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_001.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_002.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_003.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_004.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_005.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_006.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_007.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_008.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_009.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_010.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_011.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_012.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_013.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_014.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_015.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_016.png"/></td>
    </tr>
</table>

## 人工写指令 + AI 写代码（50% 进度）

1. 支持创建工作流任务，可设置定时，添加子任务节点。
2. 将复杂项目任务拆分为单个子节点任务分别完成，各子任务间上下文独立，通过契约协议传输。
3. 节点列表可查看子任务执行情况，支持单独重新生成代码。
4. 每次执行完成都会保留执行记录，支持一键回档（若代码被二次修改，回档会恢复到初始状态，需注意）。

### 创建工作流 → 创建子节点任务 → 执行任务 → 完成任务

<table>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_0171.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_017.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_018.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_019.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_020.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_021.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_022.png"/></td>
    </tr>
</table>

## 核心机制说明

- **多 Agent 职责隔离**：MainAgent 仅做需求拆解、规划调度，禁止读写代码；专家子 Agent（Mapper/Service/Controller/Controller APP/Vue/Android/H5/Python）按契约执行；遵循“按需生成、空壳防脑补”，未要求的方法不派发。
- **两阶段人工确认**：DDL 阶段与方法契约阶段均支持单条修改/重新推演，把业务确定性留在人工确认节点。
- **上下文控制与 AST 改写**：通过物理路径/类名鉴权分流规则抑制命名幻觉与同义方法重复生成；正则与截断解决思考标签导致的 JSON 解析失败；基于 JavaParser 实现方法级源码读取与局部替换，避免破坏原有逻辑。
- **编译闭环与安全回档**：生成 → 审查 → `mvn` 编译 → 报错日志解析 → 定位子 Agent 契约 → 回派修复（最多 3 次）；每步 create/update 操作留痕并本地备份，支持失败一键回档。

## 在线体验

- 暂不提供公网试用环境。

## 平台配置演示

<table>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_023.png"/></td>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_024.png"/></td>
    </tr>
    <tr>
        <td><img src="https://wenmingcom.oss-cn-hangzhou.aliyuncs.com/aiimage/%E5%9B%BE%E7%89%87_025.png"/></td>
    </tr>
</table>

## 后期 1.1 版本更新预告

1. 提示词优化：支持输入首字母或部分字母，搜索出现对应文件列表供用户选择，并支持搜索类里面的方法。
2. 优化 Android、小程序、Vue：支持根据 1~5 张图片参考模板生成相似页面，并自动对接后台接口。

## 联系方式

- 暂无
