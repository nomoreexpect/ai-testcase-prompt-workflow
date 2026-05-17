# AI Testcase Prompt Workflow

一套用于生成真实业务测试用例的 AI Prompt 工作流。它通过结构化上下文、多模型交叉评审、量化打分、分歧仲裁和缺陷反哺，让大模型生成的测试用例更贴近真实业务，并尽量达到“可直接执行、可验证、可追溯”。

## 适用场景

- 从需求文档、用户故事、验收标准生成测试用例
- 建立 AI 辅助测试设计流程
- 对 AI 生成用例做质量评审和评分
- 将历史缺陷、线上逃逸缺陷反哺到回归用例
- 为测试管理平台准备结构化 JSON 用例数据

## 项目结构

```text
.
├─ README.md
├─ docs/
│  └─ ai-testcase-prompt-workflow.md
├─ prompts/
│  ├─ 01-requirement-analysis.md
│  ├─ 02-testcase-generation.md
│  ├─ 03-schema-validation.md
│  ├─ 04-review.md
│  ├─ 05-scoring.md
│  ├─ 06-arbitration.md
│  ├─ 07-defect-feedback.md
│  └─ 08-android-device-differential-testing.md
├─ schemas/
│  └─ testcase.schema.json
├─ examples/
│  ├─ context-package.example.md
│  ├─ testcase.example.json
│  ├─ android-device-matrix.example.md
│  └─ android-testcase.example.json
├─ .gitignore
└─ LICENSE
```

## 快速开始

1. 准备上下文包，可参考 [examples/context-package.example.md](examples/context-package.example.md)。
2. 使用 [prompts/01-requirement-analysis.md](prompts/01-requirement-analysis.md) 将原始需求拆成业务场景。
3. 使用 [prompts/02-testcase-generation.md](prompts/02-testcase-generation.md) 生成结构化测试用例。
4. 使用 [schemas/testcase.schema.json](schemas/testcase.schema.json) 或 [prompts/03-schema-validation.md](prompts/03-schema-validation.md) 校验格式。
5. 使用评审、评分、仲裁和缺陷反哺 prompt 形成质量闭环。

完整方法论见 [docs/ai-testcase-prompt-workflow.md](docs/ai-testcase-prompt-workflow.md)。

## Android 设备差异化测试

如果要针对 Android 设备做兼容性和差异化测试，建议在通用业务用例生成后追加一轮 Android 专用生成：

1. 准备 Android 设备矩阵，可参考 [examples/android-device-matrix.example.md](examples/android-device-matrix.example.md)。
2. 使用 [prompts/08-android-device-differential-testing.md](prompts/08-android-device-differential-testing.md) 生成 Android 差异化补充用例。
3. 将输出与通用用例按 `requirementId`、`scenarioId` 和 `androidDifference` 去重合并。
4. 对支付、登录、权限、上传、推送、定位等高风险链路进行人工复核。

详细说明见 [docs/android-device-testing-prompt-optimization.md](docs/android-device-testing-prompt-optimization.md)，示例用例见 [examples/android-testcase.example.json](examples/android-testcase.example.json)。

## 推荐流程

```text
需求与知识准备
  -> 需求结构化解读
  -> 用例生成
  -> 结构化格式校验
  -> 用例质检
  -> 多维评分
  -> 分歧仲裁
  -> 去重合并与补全
  -> 人工抽检
  -> 缺陷回流与提示词优化
```

## 用例质量标准

一条高质量 AI 生成测试用例至少应满足：

- 有明确的 `requirementId` 和 `scenarioId`
- 前置条件具体、可构造
- 步骤原子化，每一步只做一个操作
- 预期结果有明确断言点
- 测试数据给出具体值
- 能标注设计方法、风险标签和追溯信息
- 不依赖其他用例执行顺序

Android 差异化用例还应补充：

- `deviceContext`：品牌、型号、Android 版本、ROM、屏幕、网络、权限和系统状态
- `androidDifference`：该用例覆盖的 Android 差异风险
- `tags`：Android 版本、厂商 ROM、权限状态、人工验证等标签

## License

MIT
