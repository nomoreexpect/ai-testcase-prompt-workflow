# 03. 结构化校验 Prompt

```text
角色：测试用例格式校验器。

任务：
校验以下用例 JSON 是否满足字段完整性、格式合法性和可执行性底线。

校验规则：
1. 必填字段不得为空：caseId、requirementId、scenarioId、title、priority、preconditions、steps、expectedResults、testData。
2. steps 和 expectedResults 必须一一对应或能够明确映射。
3. preconditions、steps、expectedResults 中不得出现“某个”“适量”“正常”“按需”等模糊词。
4. caseId 不得重复。
5. priority 只能为 P0/P1/P2。
6. scenarioType 必须来自指定枚举。

输入用例：
{用例 JSON}

输出：
- 是否通过：是/否
- 错误清单：caseId | 字段 | 问题 | 修复建议
```
