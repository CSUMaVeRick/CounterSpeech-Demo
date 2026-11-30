# 文献、场景与测量框架

## 一、Coach 原始回复

以下为 coach（gemini-4-carbon）的完整原始回复，未做修改。

---

这是一项非常有潜力的研究。将“社会支持（在线点赞机制）”作为调节变量介入Counter Speech（CS）的研究，是对现有传播学文献中单纯关注“CS类型效果”的重要补充。

### 第一部分：文献综述 (2021-2026)

以下文献聚焦中国社交媒体语境下的性别话语，选取了兼具理论深度和实证价值的研究。

#### 1. 反女权与性别话语冲突

**文献：** Chen, Y., & Chen, H. (2022). *Cyber-nationalism and the "anti-feminist" backlash in China*. **New Media & Society**.

**研究类型：** 内容分析 + 话语分析。

**关键发现：** 揭示了中国社交媒体上“反女权”话语如何通过将性别议题与民族主义、传统道德挂钩进行污名化。

**启发：** 场景材料中，有害评论不仅应包含性别羞辱，还可尝试引入“传统家庭价值”叙事，这能让CS策略（如诉诸事实）更具针对性。

#### 2. 婚育羞辱与社会压力

**文献：** Song, X., & Cook, S. (2023). *Marriage and motherhood in the digital age: Stigmatization of "leftover women" on Weibo*. **Journal of Gender Studies**.

**研究类型：** 质性话语分析 + 在线调查。

**关键发现：** 社交媒体通过“剩女”标签及对生育选择的攻击，构建了一种强制性的家庭规范；讨论中常出现个体权利与集体规范的激烈对立。

**启发：** 可以在实验中设置针对“独身女性”或“拒绝生育女性”的恶意评论，测量CS如何影响被试对这些群体的“规范感知”。

#### 3. 网络性别暴力（Cyber GBV）与受害者责备

**文献：** Li, Y., et al. (2024). *Victim-blaming in online discussions of gender-based violence in China*. **Communication Research**.

**研究类型：** 实验法。

**关键发现：** 网民在讨论性别暴力时，通过受害者责备逻辑将个体行为合法化。

**启发：** 提供了“直接回骂”作为CS策略时，为何可能导致“反弹效应”的解释依据——直接攻击往往被视为破坏讨论规范，反而强化了受害者责备倾向。

#### 4. 算法推荐与性别话语极化

**文献：** Zhang, J., et al. (2025). *Algorithmic polarization of gendered discourse in Chinese short-video platforms*. **Information, Communication & Society**.

**研究类型：** 大数据计算分析 + 实验。

**关键发现：** 点赞数不仅是情感认同，更是“社会流行度”的信号，高赞的有害言论会改变用户的沉默螺旋轨迹。

**启发：** 证实了将“高点赞/高点踩”作为极化指标的合理性——在社交媒体中，极端观点若伴随高互动，会显著改变受众的感知门槛。

### 第二部分：研究设计建议

#### 1. 测量变量建议

- **对CS的评价：** 可信度 (Credibility)、感知效能 (Perceived Effectiveness)、友好度 (Politeness)、攻击性感知。
- **议题与群体态度：** 对目标群体（女性）的共情水平、对性别偏见言论的接受度 (Tolerance of Sexism)、性别刻板印象修正意愿。
- **规范感知：** 感知描述性规范 (Descriptive Norms，认为多数人支持哪种态度)、感知禁止性规范 (Injunctive Norms，认为多数人认为什么是不可接受的)。
- **情绪反应：** 愤怒、焦虑、对他人的同情 (Compassionate concern)。
- **行为意图：** 转发/点赞CS的意图、举报原评论的意图、参与后续讨论的意图。
- **个体差异（控制/调节）：** 敌意性别主义 (Hostile Sexism) 评分、性别角色传统度、社交媒体依赖度。

#### 2. 可验证的假设模型

**模型 A：社会支持的“共识效应”与CS策略的匹配性**

- **核心变量：** 自变量（策略×社会支持）、中介变量（感知的描述性规范）、因变量（对CS的采纳意图）。
- **逻辑：** 当原评论获得“高点赞”时，被试会感知到一种“主流民意”。此时，**诉诸事实**的CS被感知为挑战主流，效果较弱；而**直接回骂**可能被视为反抗主流的“勇敢”行为，产生非线性效应。
- **新意：** 现有研究多关注CS本身的效果，该模型引入了“社会证明（Social Proof）”如何调节不同话语风格的接受度，解释了为何在极化情境下温和的理智讨论会失效。

**模型 B：CS策略诱发的情绪-认知双路径模型**

- **核心变量：** 自变量（策略）、中介变量（愤怒程度、理智评估）、调节变量（对性别议题的预设态度）、因变量（性别偏见修正意愿）。
- **逻辑：** “诉诸共情”通过降低被试防御心理，通过“共情-利他”机制减少偏见；“直接回骂”则通过诱发愤怒，激化被试原有的“敌意性别主义”立场。
- **新意：** 探讨了CS在不同动机驱动下的“适得其反（Backfire）”机制。它超越了简单的“CS是否有用”，探讨了CS如何根据用户的原始倾向导致认知偏移。

**模型 C：规范冲突下的CS“第三方效应”**

- **核心变量：** 自变量（社会支持：高点赞 vs. 极化）、中介变量（感知的群体极化水平）、因变量（沉默螺旋倾向）。
- **逻辑：** 在“极化（高赞高踩）”状态下，被试感受到更强的群体断裂，此时任何CS策略（无论多好）都会引发观察者的“认知失调”，导致人们更倾向于选择沉默而非站队。
- **新意：** 引入了“极化状态”作为测量指标，考察了社交媒体“点赞/点踩”的混合信号如何增加用户的决策成本，从而抑制而非鼓励了有益的公共讨论。

**实验注意事项：**

- **操纵检查：** 务必在Pilot测试中确认，被试能准确通过UI看到“点赞数”和“点踩数”的区别。
- **伦理：** 考虑到针对女性的攻击性内容，实验后需进行充分的Debriefing（揭示实验目的），并提供相应的性别平权资源链接，缓解被试暴露在有害内容后的情绪负荷。

---

## 二、Coach 文献核对

Coach 给出的 4 篇文献，我在 OpenAlex 逐一检索，均未找到对应记录。以下为核对结果。

| Coach 给出的文献 | 检索结果 | 相近的真实文献 |
| --- | --- | --- |
| Chen & Chen (2022), *Cyber-nationalism and the "anti-feminist" backlash in China*, New Media & Society | 查无此文 | Nationalized anti-feminism: A collusion between nationalism and gender-equal sexism (2023, International Journal of Cultural Studies, DOI 10.1177/13675494231191486) |
| Song & Cook (2023), *Marriage and motherhood in the digital age*, Journal of Gender Studies | 查无此文 | Courtesy Stigma Management: Social Identity Work among China's "Leftover Women" (2021, Journal of Consumer Research, DOI 10.1093/jcr/ucab065) |
| Li et al. (2024), *Victim-blaming in online discussions of gender-based violence in China*, Communication Research | 查无此文 | "There are too many women with love brains": domestic violence and victim blaming in China (2025, Journal of Gender-Based Violence, DOI 10.1332/23986808y2025d000000073) |
| Zhang et al. (2025), *Algorithmic polarization of gendered discourse*, Information, Communication & Society | 查无此文 | Polarization of public opinions on feminism in China (2025, Humanities and Social Sciences Communications, DOI 10.1057/s41599-025-04635-z) |

另有两点判断需要修正：

1. Coach 模型 A 写“当原评论获得高点赞时”，把社会支持加在了原评论上。本实验只操纵 counter speech 的赞踩，原评论的赞踩保持马赛克。这个模型需要改写。
2. Coach 说“极化状态下任何 CS 策略都会引发认知失调”，这个断言过强。极化更可能降低感知规范的清晰度，是否引发失调、是否导致沉默，都需要作为待检验的假设，不能预先写成结论。

## 三、真实文献清单（2021–2026）

### A. 反女权与性别对立话语

| 文献 | 期刊 | 类型 | 关键发现与场景启发 |
| --- | --- | --- | --- |
| Huang, Q. (2023). Anti-Feminism: Four strategies for the demonisation and depoliticisation of feminism on Chinese social media. DOI 10.1080/14680777.2022.2129412 | Feminist Media Studies | 话语分析 | 反女权话语用四类策略妖魔化、去政治化女权。可设计“打拳”“田园女权”“境外势力”类攻击。 |
| The platformization of misogyny: Popular media, gender politics, and misogyny in China's state-market nexus (2023). DOI 10.1177/01634437221146905 | Media, Culture & Society | 批判分析 | 平台流量逻辑放大厌女内容。可用于说明场景为何发生在微博式信息流。 |
| The Discursive Construction of Populist and Misogynist Nationalism (2023). DOI 10.1177/20563051231170816 | Social Media + Society | 话语分析 | 民族主义与厌女合流，针对“不爱国”的知识女性。可设计“不生孩子就是不爱国”类言论。 |
| What Is "Rural Feminism"? Popular Antifeminist Discourses in Chinese Social Media (2023). DOI 10.1177/20563051231177952 | Social Media + Society | 计算文本分析 | 反女权话语的主要类型。可提取真实攻击话术。 |
| Why do some women hate feminists? (2023). DOI 10.1080/12259276.2023.2205672 | Asian Journal of Women's Studies（待核） | 质性 | 女性内部对女权的敌意。可设计“你给女性丢脸”类攻击。 |
| Misandry, authorities, and gender politics on Weibo: the 2022 Tangshan restaurant attack (2024). DOI 10.1177/09579265241307390 | Discourse & Society | 话语分析 | 性别暴力事件后的性别对立话语。 |
| Platformed antagonism: Gendered discourses in Chinese social media's fragmented public sphere (2026). DOI 10.1016/j.ajss.2026.100254 | Asian Journal of Social Science（待核） | 话语分析 | 平台化的性别对抗话语。 |
| The viral gender antagonism on social media (2026). DOI 10.1080/1369118x.2026.2686315 | Information, Communication & Society | 实验/调查 | 多模态框架与性别身份影响性别对立内容的传播。 |
| Constructing Gender Antagonism: Moralised Platform Governance in China (2026). DOI 10.17645/mac.12064 | Media and Communication | 平台治理分析 | 平台如何建构性别对立。 |
| "We need a little bit of misandry to balance misogyny": feminist resistant discourse on Chinese social media (2026). DOI 10.1177/09579265261433045 | Discourse & Society | 话语分析 | 女性主义抵抗话语中的反向敌意。 |

### B. 剩女污名与婚恋压力

| 文献 | 期刊 | 类型 | 关键发现与场景启发 |
| --- | --- | --- | --- |
| Courtesy Stigma Management: Social Identity Work among China's "Leftover Women" (2021). DOI 10.1093/jcr/ucab065 | Journal of Consumer Research | 质性 | 剩女如何管理连带污名。可设计年龄羞辱、“没人要”类评论。 |
| Coping With Parental Pressure to Get Married (2021). DOI 10.1177/0192513x211071053 | Journal of Family Issues | 质性 | 父母催婚的压力与应对。可设计“不结婚就是不孝”类评论。 |
| "Leftover Women" or Single by Choice (2020). DOI 10.1177/0192513x20943919 | Journal of Family Issues | 质性 | 单身女性的选择与污名协商。 |
| "Leftover Women" on Social Media in China: A Text Mining Approach (2026). DOI 10.17576/gema-2026-2603-07 | GEMA Online Journal | 文本挖掘 | “KPI 化生活”“弱关系生活”“从被评价到自我恢复”。可设计婚恋市场量化羞辱。 |
| Media representations of "leftover women" in China (2019). DOI 10.1558/genl.36223 | Gender and Language | 话语分析 | 媒体如何表征剩女。 |

### C. 恐婚恐育与生育压力

| 文献 | 期刊 | 类型 | 关键发现与场景启发 |
| --- | --- | --- | --- |
| "Fertility fear" on Chinese social media (2025). DOI 10.1080/10304312.2025.2454456 | Continuum | 话语分析 | 恐育话语规训女性身体。可设计“生孩子毁身体/毁事业”与反向的“不生孩子不完整”。 |
| The marital and fertility sentiment orientation of Chinese women (2024). DOI 10.1371/journal.pone.0296910 | PLOS ONE | NLP 情感分析 | 微博婚育话题负面情绪占主导。可用于挑选高负面情绪议题。 |
| Fertility anxiety vs. anti-fertility anxiety (2025). DOI 10.3389/fpsyg.2025.1636612 | Frontiers in Psychology | 质性 | 生育焦虑与反生育焦虑并存。可设计矛盾态度的场景。 |
| Negative social media exposure and fertility intention (2025). DOI 10.1016/j.paid.2025.113192 | Personality and Individual Differences | 调查 | 负面内容暴露经生育焦虑降低生育意愿，存在性别差异。 |
| Changes in online public opinions associated with three-child policies (2024). DOI 10.1371/journal.pone.0306698 | PLOS ONE | 观察 | 三孩政策舆论变化。 |
| Chinese Women's Concept of Childbirth (2024). DOI 10.2196/50512 | JMIR | 内容分析 | “生孩子对女人意味着什么”的主题。 |
| Reimagining maternity: "Married, child-free" women in Xiaohongshu (2024). DOI 10.1080/10350330.2024.2405512 | Social Semiotics（待核） | 多模态分析 | 已婚不育女性的身份建构。可设计丁克羞辱场景。 |
| Factors impacting fertility anxiety among Chinese young women (2023). DOI 10.1016/j.heliyon.2023.e23715 | Heliyon | 调查 | 婚姻状态与生育焦虑。 |

### D. 网络性别暴力与敌意表达

| 文献 | 期刊 | 类型 | 关键发现与场景启发 |
| --- | --- | --- | --- |
| SWSR: A Chinese dataset and lexicon for online sexism detection (2021). DOI 10.1016/j.osnem.2021.100182 | Online Social Networks and Media | 数据集 | 中文网络性别歧视词表。可直接用于写真实感的有害评论。 |
| Safe spaces for feminist activists online (2025). DOI 10.1057/s41599-025-04802-2 | Humanities and Social Sciences Communications | 访谈 | 网络厌女导致自我审查。 |
| "There are too many women with love brains": domestic violence and victim blaming in China (2025). DOI 10.1332/23986808y2025d000000073 | Journal of Gender-Based Violence（待核） | 质性 | “恋爱脑”羞辱与受害者责备。可设计恋爱羞辱场景。 |
| Counter-discourse production in social media: A feminist CDA of a Weibo post (2023). DOI 10.1177/17504813221150187 | Discourse & Communication | 批评话语分析 | 微博上反话语如何生产。与 counter speech 直接相关。 |

### E. 性别舆论极化

| 文献 | 期刊 | 类型 | 关键发现与场景启发 |
| --- | --- | --- | --- |
| Polarization of public opinions on feminism in China (2025). DOI 10.1057/s41599-025-04635-z | Humanities and Social Sciences Communications | 计算/调查 | 女权舆论的两极分化。 |
| A gender storm in Chinese gaming: the Black Myth: Wukong controversy (2026). DOI 10.1057/s41599-026-08938-7 | Humanities and Social Sciences Communications | 计算 | 性别对立事件的极化过程。 |

## 四、可设计的场景清单

以下场景都可以配一条有害评论和三版 counter speech。数量可以按预测试删减。

1. **剩女羞辱**：30 岁以上未婚女性被说“眼光高”“没人要”“再挑就绝经了”。来源：剩女文献。
2. **父母催婚**：“不结婚就是不孝”“养你这么大，连个家都成不了”。来源：父母压力文献。
3. **生育义务**：已婚女性被婆家要求“必须生儿子”“不生孩子娶你干嘛”。来源：生育压力文献。
4. **恐育话语**：“生孩子毁身材、毁事业，女人生孩子就是亏”。来源：fertility fear 文献。
5. **丁克羞辱**：“结婚不生，自私”“不生孩子的人生不完整”。来源：child-free 文献。
6. **恋爱脑羞辱**：“女人恋爱脑活该被骗”“被家暴肯定是她自己有问题”。来源：victim blaming 文献。
7. **婚恋市场量化**：“月薪多少、有没有房、年龄多大，打分”。来源：剩女文本挖掘文献。
8. **就业婚育歧视**：“招女的先问生不生孩子，打算生的直接刷掉”。来源：项目现有材料。
9. **女权污名**：“打拳”“田园女权”“境外势力挑动男女对立”。来源：反女权文献。
10. **民族主义加性别**：“不生孩子就是不爱国”“女人不为国家生娃就是自私”。来源：民粹厌女民族主义文献。

## 五、可测变量清单

### A. 对 counter speech 的评价

- 可信度：专业、可信、真诚（source credibility）。
- 感知文明性：礼貌、尊重、克制。
- 攻击性感知：敌意、羞辱、攻击。
- 说服力与有效性：有道理、能改变看法、有效。
- 喜欢与支持：愿意点赞、愿意支持这条反驳。

### B. 对议题与目标群体的态度

- 对原有害评论的同意度。
- 对目标群体（女性、未婚女性、丁克女性）的态度。
- 对性别歧视言论的容忍度。
- 性别刻板印象的修正意愿。

### C. 规范感知

- 描述性规范：多数用户是否支持这条反驳、是否接受这种表达方式。
- 指令性规范：社区应该怎样对待这种言论。
- 感知共识：社区在这条评论上的分歧程度。
- 感知社区氛围：敌意、支持、理性。

### D. 情绪反应

- 愤怒。
- 共情与同情。
- 道德义愤。
- 不适与焦虑。

### E. 行为意图

- 给 counter speech 点赞。
- 回复支持 counter speech。
- 举报原有害评论。
- 转发。
- 回避或沉默。

### F. 个体差异与控制变量

- 性别。
- 敌意性别主义与善意性别主义（Ambivalent Sexism Inventory）。
- 性别角色传统度。
- 议题卷入度。
- 社交媒体使用频率。
- 社会赞许性。

## 六、可验证假设模型

### 模型 1：规范信号模型

- 自变量：策略 × 社会支持。
- 中介：感知描述性规范（社区是否支持这条反驳）。
- 因变量：对 counter speech 的支持意图、对议题的态度。
- 假设：高赞抬高“社区支持这条反驳”的感知，进而提高支持意图；极化降低规范清晰度，削弱支持意图。
- 交互：高赞对事实型和共情型的提升更大；高赞也可能让直接回骂获得“被接受的攻击”这种规范许可，表现为评价上升但文明性评价下降。
- 新意：把赞踩从参与指标提升为规范线索，并区分“支持反驳的观点”与“接受攻击性的表达方式”。

### 模型 2：情绪—认知双路径模型

- 自变量：策略。
- 中介：共情、愤怒。
- 因变量：态度改变、偏见修正意愿。
- 调节：基线敌意性别主义。
- 假设：共情型经共情路径降低偏见；直接回骂经愤怒路径引发反噬，对高敌意性别主义者的反噬更强；事实型经认知评估提供规范合法性。
- 新意：同一条 counter speech 可能同时触发共情与愤怒，比较两条路径的相对强度，并检验基线态度的调节。

### 模型 3：极化模糊模型

- 自变量：社会支持（极化、高赞、低赞）。
- 中介：感知规范冲突、不确定性。
- 因变量：干预意图、沉默倾向。
- 调节：议题的法律明确性、性别。
- 假设：极化提高规范冲突感知，降低干预意图；法律明确性高的议题（就业歧视）减弱这一效应。
- 新意：把极化当作独立的规范状态，解释为什么争议大的帖子反而让人沉默。

### 可选模型 4：议题—策略匹配模型

- 自变量：策略 × 议题类型（法律明确、情感自主）。
- 中介：感知适当性、匹配度。
- 因变量：说服力、支持意图。
- 假设：就业歧视场景事实型更有效；婚姻自主和生育场景共情型更有效。
- 新意：策略效果依赖议题的规范基础，法律规范与情感规范不是同一种说服资源。
