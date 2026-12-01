# 课程实验与项目合集

电子科技大学 · AI 辅助的程序设计与开发。一个课程项目 + 三个云工开物实验，按目录编号排列。

| # | 目录 | 内容 | 形态 | 说明 |
|---|---|---|---|---|
| 1 | [`1-digital-forecast/`](1-digital-forecast/) | 大学生人格数字预测 H5 | 有代码 | MBTI 倾向 + 职业方向 + 虚拟形象 + 朋友圈文案，零依赖静态站 |
| 2 | [`2-reading-notes/`](2-reading-notes/) | 读书笔记系统（AI 编程） | 有代码 | 单文件前端 + 零依赖 Node 服务，部署到 ECS |
| 3 | [`3-rag-assistant/`](3-rag-assistant/) | RAG 智能学习助手 | 纯配置 | 阿里云百炼建知识库 + Agent 2.0，双教材双库 |
| 4 | [`4-deepseek-geo/`](4-deepseek-geo/) | DeepSeek 课程学习助手 | 纯配置 | 百炼 + DeepSeek-R1，单教材单库，重点是出题格式与知识边界 |

> 目录名带数字前缀是为了固定显示顺序——GitHub 按字母排序，不加前缀顺序会乱。

---

## 1 · 大学生人格数字预测 H5

2026 年 10 月做的课程项目，从独立仓库 [`young-elm/digital-forecast`](https://github.com/young-elm/digital-forecast) 整份搬进来。**只搬了文件，原来的提交历史没跟过来**，原仓库也还留着。

- 纯静态：`index.html` + `js/` + `styles/`，零依赖；`serve.js` 起本地服务
- 题库驱动：`js/data/questions.js` 出题 → `js/scoring.js` 算 MBTI 倾向 → 匹配职业方向（`js/data/careers.js`）、拼虚拟形象（`js/avatar.js`）、生成朋友圈文案（`js/sharecard.js` + `js/data/copy.js`）
- `deploy/` 里带一套 nginx 配置 + 服务器初始化脚本；`tools/validate.js` 校验题库数据一致性

```bash
cd 1-digital-forecast
node serve.js
```

详细的题库设计、计分规则见该目录自己的 `README.md`。

---

## 2 · 读书笔记系统

不写一行代码、用通义灵码从 0 生成，再部署到 ECS 上对外提供访问。

![笔记列表](2-reading-notes/docs/screen-list.png)

- 技术栈：原生 HTML/CSS/JS + `localStorage`，服务端 `server.js` 只做静态托管（无任何第三方依赖）
- 功能：新建 / 编辑（行内）/ 删除 / 按字段搜索 / 表格列表 / 刷新后数据保留
- 部署：Alibaba Cloud Linux 4 + Node v24，`node server.js` 直接跑在 80 端口

```bash
cd 2-reading-notes
node server.js        # 打开 http://127.0.0.1/
```

细节和踩坑（HTTPS vs HTTP、Node 24 进程名、安全组）见 [`2-reading-notes/README.md`](2-reading-notes/README.md)。

## 3 · RAG 智能学习助手

在阿里云百炼上，用两本教材（《货币金融学》米什金、《高等数学》同济七版）建两个知识库，再用 Agent 2.0 + 提示词工程做成学科助教。

- 核心设计：**一库一书**，避免双库混检串台；提示词里做意图识别与防呆反问
- 交付物：可直接粘贴的提示词、6 组测试用例（含预期答案）、按屏压缩的操作清单
- 教材 PDF 体积大（22 MB + 54 MB），未入库，官方下载地址：

  - [货币金融学 米什金（中文版第九版）](https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241219/qzuifo/%E8%B4%A7%E5%B8%81%E9%87%91%E8%9E%8D%E5%AD%A6+%E7%B1%B3%E4%BB%80%E9%87%91%EF%BC%88%E4%B8%AD%E6%96%87%E7%89%88%E7%AC%AC%E4%B9%9D%E7%89%88%EF%BC%89.pdf)
  - [高等数学·上册 第七版（同济大学数学系）](https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260617/sytmvq/%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6%C2%B7%E4%B8%8A%E5%86%8C_%E7%AC%AC%E4%B8%83%E7%89%88_%28%E5%90%8C%E6%B5%8E%E5%A4%A7%E5%AD%A6%E6%95%B0%E5%AD%A6%E7%B3%BB%29+%281%29.pdf)

## 4 · DeepSeek 课程学习助手

同一套百炼底子，换成一本书、一个库、换模型：用《义务教育教科书 地理 七年级 上册》建知识库，挂 DeepSeek-R1，提示词里写死 4 个技能（总结 / 出题 / 辅导 / 荐书）和知识边界约束。

- 难点不在建库，在**出题的输出格式**：题目全部出完 → `-----答案------` 分隔 → 再给答案与解析，靠提示词里的示例钉住
- 另加两条边界用例：超范围（量子纠缠）、跨学科（二次函数），考它会不会硬答
- 教材 PDF 35 MB，同样未入库，官方地址：[义务教育教科书 地理 七年级 上册](https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20261028/okbwbs/%E4%B9%89%E5%8A%A1%E6%95%99%E8%82%B2%E6%95%99%E7%A7%91%E4%B9%A6+%E5%9C%B0%E7%90%86+%E4%B8%83%E5%B9%B4%E7%BA%A7+%E4%B8%8A%E5%86%8C.pdf)

---

## 实验的账

三个云工开物实验都走学生券，但**计费方式完全不同**：

| 目录 | 花什么钱 | 忘记收尾的代价 |
|---|---|---|
| `2-reading-notes` | ECS 按量付费，约 1 元/小时 | 实例一直跑，按小时烧券 |
| `3-rag-assistant` | token 费 + 知识库 **0.03 元/个/小时** | 两个库放着，一天 1.44 元 |
| `4-deepseek-geo` | DeepSeek-R1 token 费（输出 0.016 元/千 tokens，是输入的 4 倍）+ 知识库 0.03 元/小时 | 一个库放着，一天 0.72 元 |

`1-digital-forecast` 是纯静态站，不产生云资源费用。

百炼两个实验的收尾顺序一样：**删知识库 → 删数据连接 → 删应用**，最后回实验页点「结束实操」。
