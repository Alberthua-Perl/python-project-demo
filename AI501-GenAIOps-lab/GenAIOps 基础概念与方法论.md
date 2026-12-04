# AI501 GenAIOps 概念与实验方法论

## 文档说明

## 文档目录

- [AI501 GenAIOps 概念与实验方法论](#ai501-genaiops-概念与实验方法论)
  - [文档说明](#文档说明)
  - [文档目录](#文档目录)
  - [1. Lab 总览](#1-lab-总览)
  - [Module 2 - Linguistics](#module-2---linguistics)
  - [Module 3 - Ready to Scale 101](#module-3---ready-to-scale-101)
  - [Module：检索增强生成（RAG）](#module检索增强生成rag)
  - [Module：模型上下文协议（MCP）](#module模型上下文协议mcp)
  - [Module：Agent 智能体](#moduleagent-智能体)
  - [参考链接](#参考链接)

## 1. Lab 总览

基于 rhoai-genaiops.github.io/lab-instructions (https://rhoai-genaiops.github.io/lab-instructions/#/) 的文档内容，总结如下：

- 项目与技术栈总览：
  - 项目背景：这是一套 GenAIOps 实训课程（AI501），由 Red Hat 设计。它围绕一个虚构的 Redwood Digital University (RDU) 场景，手把手教你把一个生成式 AI 应用从实验环境推进到生产环境。
  - 核心示例项目：
    - Canopy：一个面向教育场景的 AI 助手，功能从简单的文本摘要，逐步扩展到 RAG 知识问答、Agent 日程安排、苏格拉底式辅导等。
    - 课程通过 Canopy 的迭代，串联起提示词工程、RAG、Agent、评估、监控、模型优化、MaaS 等 GenAIOps 主题。
  - 主要技术栈：

    | 层面 | 技术 |
    | ----- | ----- |
    | 平台 | Red Hat OpenShift AI / OpenShift |
    | 应用前端 | Streamlit（Canopy UI） |
    | 应用后端 | Python（Canopy Backend） |
    | 模型推理 | vLLM、OpenShift AI Model Serving |
    | 模型 | Llama 3.2、TinyLlama、微调后的 Qwen2-0.5B（Socratic Tutor） |
    | 编排/RAG 抽象 | OGX（Open GenAI Stack，原 Llama Stack） |
    | 向量数据库 | Milvus |
    | 文档解析 | Docling |
    | Prompt 管理 | MLflow Prompt Registry / Traces / Evaluations |
    | Agent 框架 | LangGraph、ReAct、Llama Stack Agent APIs |
    | 工具协议 | MCP（Model Context Protocol），如 Calendar MCP |
    | 安全护栏 | NeMo Guardrails、Llama Stack Shields |
    | CI/CD & GitOps | Argo CD、Helm、Tekton、Kubeflow Pipelines (KFP) |
    | 可观测性 | OpenTelemetry、Prometheus、Grafana、LokiStack |
    | 模型优化 | llm-compressor（量化、FP8）、lm-evaluation-harness |
    | MaaS | LiteMaaS |
    | 代码/制品仓库 | Gitea、OpenShift AI Model Registry |

- Canopy 如何利用 prompt、mlflow、rag、mcp、agent 这几个组件？
  - **Prompt**
    - Canopy 的行为由系统提示词（system prompt）定义，不同功能对应不同 prompt：summarization、information-search、student-assistant、socratic-tutor 等。
    - 提示词集中存储在 MLflow Prompt Registry 中，支持版本化，并可用别名/标签管理，例如 latest（实验/测试环境）和 prod（生产环境）。
    - Canopy 后端通过配置 mlflow_prompt 和 mlflow_prompt_version 拉取对应提示词。修改 registry 中的提示词后，无需重新部署代码即可更新应用行为（有缓存刷新机制）。
  - **MLflow**
    - Prompt Registry：集中管理、版本化、复用提示词。
    - Tracing：自动记录每次请求的 system prompt、user prompt、模型输出、RAG 检索到的文档片段、工具调用链等。
    - 评估数据集与运行：把 trace 加入 dataset，设定 expectations，再用 scorers 评估输出质量。
    - 内置/自定义 scorer：如 answer_quality、retrieval_relevance、retrieval_groundedness、tool_call_correctness、tool_call_efficiency。
    - 反馈闭环：用户差评可被导出为新的测试用例，驱动提示词或模型迭代。
  - **RAG**
    - 文档存储在 MinIO，通过 Kubeflow Pipelines (KFP) 自动化处理：Docling 解析 PDF → embedding 模型生成向量 → 写入 Milvus。
    - 用 Tekton + MinIO Webhook 实现“上传文档即触发”的自动化文档入库。
    - Canopy 的 information-search 功能启用后，查询会先经 OGX/Llama Stack 在 Milvus 中检索相关文档片段，再把检索结果作为上下文拼入 prompt，最终交给 LLM 生成答案。
    - 通过 vector_db_id 配置控制使用哪个向量库集合/别名。
  - **MCP**
    - MCP（Model Context Protocol）服务器是一组可被 LLM 调用的工具的集合。课程中部署了 Calendar MCP Server，提供如 get_upcoming_events、create_event、find_professors_by_expertise 等工具。
    - Canopy 的 student-assistant 功能在后端配置中通过 mcp_calendar_url 注册 MCP 服务器。
    - Llama Stack 启用 MCP 支持后，LangGraph 可通过其 Responses API 自动发现工具并执行调用，无需为每个工具手写包装代码。
    - 生产环境中用 OAuth 2.1 + Keycloak 对 MCP 服务器做鉴权，防止未授权访问。
  - **Agent**
    - Canopy 从“问答机器人”升级为 Agent，核心入口是 student-assistant 功能。
    - 采用 ReAct（Reasoning + Acting） 模式：Thought → Action → Observation → 循环，直到任务完成。
    - 实现框架为 LangGraph + Llama Stack Agent APIs。
    - 典型工作流：学生提问 → 先搜索知识库；如果知识库无法回答，则查找相关教授 → 检查日历冲突 → 自动创建会议 → 告知学生已预约。
    - 评估方式分三层：工具单元测试、LLM 输出 JSON/工具选择正确性验证、端到端工作流评估。

- **总结**：Canopy 是这套课程的“主线应用”，它把 Prompt（行为定义）、MLflow（生命周期管理与评估）、RAG（知识 grounding）、MCP（工具生态）、Agent（自主决策）串联成一个可 GitOps 部署、可观测、可评估的生成式 AI 生产系统。

  ![AI501-GPU-vLLM-1](images/AI501-GPU-vLLM-1.png)

  ![AI501-GPU-vLLM-2](images/AI501-GPU-vLLM-2.png)

## Module 2 - Linguistics

- 基本概念：
  - 提示词版本（prompt versioning）
  - 提示词注册表（prompt registry）
- 把好的提示想象成一个写得很好的函数或组件。一旦你把它弄对了，就希望能在不同的应用和用户之间重复使用它。
- 但在生成式AI的工作流中，我们面临一个重大挑战：提示实验往往难以 **察觉（invisible）**、**无法追踪（untracked）**，且 **不可重复使用（not reusable）**。
- 这使得协作变得困难，且几乎无法实现可重复性 —— 尤其是在大规模情况下。
- 这里提供了多种不同的策略，用于存储提示内容以及如何将其加载到应用程序中。
- 在我们的情况下，我们将把提示存储在 **MLflow Prompt Registry** 中！
- ❓ 实验疑问：
  - MLflow 管理 prompt registry 吗？
  - `MLFLOW_TRACKING_URI` 如何与 `Canopy UI Chart` 集成？
  - Canopy UI 如何对接名为 summarization 的 prompt version？

## Module 3 - Ready to Scale 101

- ❓ 实验疑问：
  - 名为 lsd-genai-playground 的 Deployment 部署的 pod 内进程的功能是什么？

    ```bash
    [lab-user@bastion ~]$ oc exec pod/lsd-genai-playground-c785c6df9-8p8xv -n user1-canopy -- cat /proc/1/cmdline; echo
    /opt/app-root/bin/python3.12/opt/app-root/bin/llamastackrun/etc/llama-stack/config.yaml
    ```

  - 如何理解 ArgoCD 创建 <USER_NAME>-toolings 项目中应用的过程？

    ```plaintext
    On the “GENERAL” box
      1. Application Name: token-visualizer
      2. Project Name: default    # 如何理解此项目？
      3. Sync Policy: Automatic
    On the “SOURCE” box
      4. Repository URL: https://rhoai-genaiops.github.io/genaiops-helmcharts/
      5. Select Helm from the right GIT/HELM drop down menu
      6. Chart: token-visualizer
      7. Version: 1.0.2
    On the “DESTINATION” box
      8. Cluster URL: https://kubernetes.default.svc
      9. Namespace: <USER_NAME>-toolings    # 如何理解此项目？
      10. Change the Directory dropdown to Helm and set
      11. Values Files: values.yaml
    Note: The dropdown menu item may already be selected to Helm
    ```

    > 注意：如何在离线 OpenShift 中部署 ArgoCD 组件？举例说明如何从头部署 ArgoCD + Helm 的应用？

## Module：检索增强生成（RAG）

## Module：模型上下文协议（MCP）

## Module：Agent 智能体

## 参考链接

- [An open platform for AI models in the hybrid cloud | RedHat](https://www.redhat.com/en/resources/openshift-ai-overview#:~:text=OpenShift%20AI%20accelerates%20the%20delivery%20of%20AI-enabled%20applications,%20helping%20organizations%20move%20from%20early%20pilots%20into%20operationally%20reliable%20deployments%20with%20greater%20speed%20and%20control.The%20platform%20offers%20an%20integrated%20user%20interface%20(UI)%20experience%20with%20tooling%20for%20building,%20training,%20tuning,%20deploy)
- [Red Hat OpenShift AI | RedHat](https://www.redhat.com/en/products/ai/openshift-ai)
- [🌿 rhoai-genaiops | GitHub](https://github.com/rhoai-genaiops)
- [🧪 experiments | GitHub](https://github.com/rhoai-genaiops/experiments/tree/main)
- [🖼️ AI501 - GenAIOps Enablement with Red Hat AI Enterprise](https://rhoai-genaiops.github.io/lab-instructions/slides/ai501-index.html)
- [🔄️ **MLflow**](https://mlflow.org/)
