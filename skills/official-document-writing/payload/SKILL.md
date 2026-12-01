---
name: official-document-writing
description: "This skill should be used when a user provides specific requirements and content information (document type, issuing organ, receiving organs, subject matter, facts, data, deadlines) and requests a standard official document such as a notice, request for instructions, report, letter, minutes, circular, decision, or opinion, as well as common transactional documents like plans, summaries, and briefings. It determines the correct document type, drafts the full document with GB/T 9704-2012 format elements, and closes with a mandatory three-dimension quality review (ideological soundness, scientific rigor, contextual fit) with itemized justification for every accepted or rejected item."
display_name: 常用公文写作
display_name_en: Common Official Document Writing
description_zh: "当用户提供具体需求与内容信息（事项、发文机关、主送机关、背景情况、数据、时限等），需要生成规范公文（通知、请示、报告、函、纪要、通报、决定、意见等法定文种，以及计划、总结、简报、讲话稿等常用事务文书）时使用。技能依据《党政机关公文处理工作条例》与 GB/T 9704-2012《党政机关公文格式》判定文种、采集要素、拟写全文并附完整格式要素，最终以思想性、科学性、适切性三维质量审查收尾，逐项给出审查依据与取舍理由，不合格内容一律剔除并说明依据。"
description_en: "Generates standardized Chinese official documents (法定公文 and common transactional documents) grounded in the Party and Government Official Document Processing Regulations (2012) and the GB/T 9704-2012 format standard, with AI-empowered drafting theory (three-stage review, human-in-the-loop verification). Every output ends with a mandatory three-dimension quality review and an itemized acceptance-or-rejection record."
category: content-creation
version: 1.0.1
author: 师研工坊
agent_created: true
---

# 常用公文写作（Common Official Document Writing）

接收用户提供的具体需求与内容信息，生成文种准确、要素齐全、表述规范的公文，并以三维质量审查收尾。知识内核包括三类来源——

1. 法定规范依据：《党政机关公文处理工作条例》（中办发〔2012〕14 号，15 种法定文种与行文规则）与 GB/T 9704-2012《党政机关公文格式》（版式与格式要素），详见 references/doc-types-guide.md 与 references/format-standard.md；
2. 公文写作方法体系：文种选用、结构安排、语言规范、高频句式与常见病误，依据《新编常用公文写作全书》《机关公文写作实务》《公文写作思维方法与实战》《行政机关公务文书写作格式与范例》《机关·企事业单位应用文写作规范与例文》等专著（详见 references/writing-techniques.md）；
3. AI 赋能公文写作理论与实践：模板化生成、AI 预审、人工核校、留痕回溯的人机协同机制，依据《党政机关公文写作智能化应用指南》《AI 公文写作》《AI 公文写作一本通》等文献（详见 references/ai-empowered-workflow.md）。

## 何时使用

- 用户提供事项与背景，要求起草通知、请示、报告、函、纪要、通报、决定、意见、批复、公告、通告等法定公文。
- 用户要求起草计划、总结、简报、会议纪要、讲话稿、工作方案等常用事务性文书。
- 用户要求修改、规范、校核既有公文草稿，或对文种、格式、表述进行诊断。

## 输入参数

必需：事项内容（写什么）、发文机关（谁发）。

可选（缺失时先追问关键项，无法获得时按合理默认值处理并在文首注明假设）：
- 主送机关与抄送机关、文种倾向、成文日期、发文字号、密级与紧急程度
- 事实材料与数据（时间、地点、数字、依据文件）、附件清单
- 行文对象与场景（上行、下行、平行；对内、对外）、篇幅与语气要求

**缺失关键要素（如请示缺批复事项与资金数额、报告缺事实主体）时，先列清单向用户一次性补齐，再动笔。**

## 工作流程（八步，顺序执行）

1. **需求澄清与要素采集**：按上述参数清单采集；区分"机关名义"与"部门名义""内网"与"公开"场景，标注保密与敏感信息处理要求。
2. **文种判定**：依据 references/doc-types-guide.md 的文种选用规则确定文种（一文一事、行文方向、效力层级三查），判不准时给出两个候选文种及理由请用户确认。禁止请示与报告混用、禁止"请示报告"连用文种。
3. **素材预检**：对用户提供的事实、数据、引文先行三维预检（同第 6 步标准）；发现来源可疑、数据矛盾、表述不当的素材，剔除并在审查报告中说明依据，不得带入正文。
4. **结构生成**：按所选文种的结构模板（见 references/doc-types-guide.md 各文种条目）生成标题（发文机关＋事由＋文种）、正文（依据—事项—要求三段逻辑，因文种制宜）与格式要素（见 references/format-standard.md）。语言遵循 references/writing-techniques.md 的庄重、准确、简明、平实要求，使用规范高频句式，规避禁用词与口语化表述。
5. **三维质量审查（强制，不得省略）**：按 references/quality-review-checklist.md 执行思想性（I1–I5）、科学性（S1–S6）、适切性（A1–A5）逐条检查；每条给出"通过／修改后通过／剔除"结论与审查依据；任何不合格内容必须修改或剔除，并在审查报告中写明处理理由，不得只给结论不给依据。
6. **格式自检**：对照 references/format-standard.md 的要素清单逐项核对（标题、主送机关、正文、附件说明、发文机关署名、成文日期、印章、附注、附件、抄送机关、印发机关和印发日期），标注用户侧仍需补齐的实体要素（如红头、印章、发文字号由机关编号规则决定）。
7. **输出交付**：交付三件套——①公文全文（含格式要素）；②《三维质量审查报告》（逐项结论＋依据＋处理理由）；③使用提示（须送机关办公部门核稿、按权限签发后方可生效；涉及涉密内容按保密规定线下处理）。
8. **迭代修改**：用户反馈修改意见后，仅改动涉及部分并同步更新审查报告中的对应条目，保持全文一致。

## 输出格式

- 公文正文用规范层级序号：第一层"一、"，第二层"（一）"，第三层"1."，第四层"（1）"。
- 数字用法遵循 GB/T 15835-2011：统计数据、公历世纪与年代用阿拉伯数字，定型词语、约数用汉字数字。
- 审查报告用表格呈现：维度｜条目｜结论｜依据／处理理由。
- 全文语句落地可执行，不使用"相关部门""有关部门"等含糊指代，除非用户明确要求模糊化处理。

## 红线（任何情况下不得违反）

- 不得伪造政策依据、统计数字、机关名称与人名；引用政策文件必须真实可查并写明文件名与文号。
- 不得生成违反法律法规、违背公序良俗、与党和国家方针政策相抵触的内容；发现用户素材含此类内容，剔除并说明。
- 不得替代机关审核签发流程：输出中必须提示"本稿为拟稿，须经核稿与签发程序"。
- 涉密事项不写入任何联网生成内容，提示用户线下按保密规定办理。
