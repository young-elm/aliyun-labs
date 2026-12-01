# 阿里云「云工开物」高校实验合集

电子科技大学 · AI 辅助的程序设计与开发 课程实验记录。

| 实验 | 目录 | 形态 | 说明 |
|---|---|---|---|
| AI编程：快速打造专属读书笔记系统 | [`lab1-reading-notes/`](lab1-reading-notes/) | 有代码 | 单文件前端 + 零依赖 Node 服务，部署到 ECS |
| RAG：搭建智能学习助手 | [`lab2-rag-assistant/`](lab2-rag-assistant/) | 纯配置 | 阿里云百炼上建知识库 + Agent 2.0 应用 |

---

## lab1 · 读书笔记系统

不写一行代码、用通义灵码从 0 生成，再部署到 ECS 上对外提供访问。

![笔记列表](lab1-reading-notes/docs/screen-list.png)

- 技术栈：原生 HTML/CSS/JS + `localStorage`，服务端 `server.js` 只做静态托管（无任何第三方依赖）
- 功能：新建 / 编辑（行内）/ 删除 / 按字段搜索 / 表格列表 / 刷新后数据保留
- 部署：Alibaba Cloud Linux 4 + Node v24，`node server.js` 直接跑在 80 端口

```bash
cd lab1-reading-notes
node server.js        # 打开 http://127.0.0.1/
```

细节和踩坑（HTTPS vs HTTP、Node 24 进程名、安全组）见 [`lab1-reading-notes/README.md`](lab1-reading-notes/README.md)。

## lab2 · RAG 智能学习助手

在阿里云百炼上，用两本教材（《货币金融学》米什金、《高等数学》同济七版）建两个知识库，再用 Agent 2.0 + 提示词工程做成学科助教。

- 核心设计：**一库一书**，避免双库混检串台；提示词里做意图识别与防呆反问
- 交付物：可直接粘贴的提示词、6 组测试用例（含预期答案）、按屏压缩的操作清单
- 教材 PDF 体积大（22 MB + 54 MB），未入库，官方下载地址：

  - [货币金融学 米什金（中文版第九版）](https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241219/qzuifo/%E8%B4%A7%E5%B8%81%E9%87%91%E8%9E%8D%E5%AD%A6+%E7%B1%B3%E4%BB%80%E9%87%91%EF%BC%88%E4%B8%AD%E6%96%87%E7%89%88%E7%AC%AC%E4%B9%9D%E7%89%88%EF%BC%89.pdf)
  - [高等数学·上册 第七版（同济大学数学系）](https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260617/sytmvq/%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6%C2%B7%E4%B8%8A%E5%86%8C_%E7%AC%AC%E4%B8%83%E7%89%88_%28%E5%90%8C%E6%B5%8E%E5%A4%A7%E5%AD%A6%E6%95%B0%E5%AD%A6%E7%B3%BB%29+%281%29.pdf)

---

## 两个实验的账

两个实验都走学生券，但**计费方式完全不同**：

| 实验 | 花什么钱 | 忘记收尾的代价 |
|---|---|---|
| lab1 | ECS 按量付费，约 1 元/小时 | 实例一直跑，按小时烧券 |
| lab2 | token 费 + 知识库 **0.03 元/个/小时** | 两个库放着，一天 1.44 元 |

lab2 收尾顺序：**删知识库 → 删数据连接 → 删应用**，最后回实验页点「结束实操」。
