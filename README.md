# 岗位 JD 分析师 · Job Description Analyst

一个面向 Codex / AI Agent 的求职分析 Skill。它不把 JD 当关键词清单，而是把岗位还原为业务结果、利益相关者、失败成本、指标取舍和候选人证据。

## 它能做什么

- 把包装过的 JD 翻译成真实日常工作；
- 判断公司为什么愿意为这个岗位付工资；
- 区分硬门槛、偏好项、业务推断和待验证信息；
- 从简历中寻找直接证据、邻近证据、潜力证据和空白项；
- 反推面试题、追问、回答证据和反向核实问题；
- 比较岗位或 offer 的职业资本、真实代价和退出路径。

## 安装

把仓库地址交给支持 Skill 安装的 AI Agent：

```text
请安装这个 Skill：https://github.com/Mifaiyang/job-description-analyst
```

或手动复制到 Codex Skill 目录：

```bash
git clone https://github.com/Mifaiyang/job-description-analyst.git ~/.codex/skills/job-description-analyst
```

## 使用

```text
用 $job-description-analyst 深拆这份 JD：先还原岗位真实工作、业务结果、利益相关者和指标取舍，再列出硬门槛、候选人证据槽位、面试问题与待验证项。
```

如果同时有简历：

```text
用 $job-description-analyst 把我的真实经历映射到这份 JD。请区分直接证据、邻近证据、潜力证据和空白项，不要编数字或扩大职责。
```

## 方法内核

1. 业务结果逆向还原；
2. 完整结果函数；
3. 利益相关者决策系统；
4. 机制证据迁移；
5. 职业资本复利。

这套方法主要蒸馏自 Meritto 美途 73 条公开求职视频，并加入事实核验、证据分级和禁止编造等护栏。仓库只保留蒸馏结果与研究说明，不包含 73 条完整逐字稿或原始媒体文件。

## 质量

- 73 条公开视频全量分析；
- 24 个候选观点经过三重验证；
- 5 个心智模型、8 条启发式、5 组张力、10 条诚实边界；
- 独立 Fidelity 测试：97/100，A 级；
- Skill Creator 结构校验通过。

详细评分见 [FIDELITY.md](FIDELITY.md)。

## 来源与边界

- 岗位、薪资、公司业务和招聘偏好会变化，涉及当前事实时应优先核验公司官方招聘页、官网、财报或公告。
- 博主口述的学员结果、企业内部逻辑和示范数字不作为已验证事实。
- 校园、生活和个人作品只能作为邻近或潜力证据，不能冒充企业级直接经验。
- 本 Skill 不是法律意见、企业内幕数据库或 offer 预测器。

> 方法蒸馏使用 [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill)。
