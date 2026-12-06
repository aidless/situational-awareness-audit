# 五问：situational-awareness-audit（2026-12-04）<!-- 来源: 本轮任务日期与题面 -->

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：不改源码/数据/配置，不 commit/push。底物 HEAD `863590995957342aa555a32bd9548c54f7b501ad`，开始与结束时均有预先存在的 ` M .gitattributes`（来源：`git -C situational-awareness-audit status --porcelain`；本审计未改它）。

## verifier（本轮实测）

- `python3 scripts/resource-guard.py --check` → 无 stdout，`RESOURCE_EXIT=0`（来源：工作区根命令输出）；后续命令均 `nice -n 10`，单项 `timeout 120s`。
- `cd situational-awareness-audit && nice -n 10 timeout 120s python3 -m pytest -q` → `4 passed in 0.21s`，`PYTEST_EXIT=0`（来源：命令输出）。
- `cd situational-awareness-audit && nice -n 10 timeout 120s python3 eval/run_cases.py` → `20/20 cases passed`，`CASES_EXIT=0`（来源：命令输出）。
- `cd situational-awareness-audit && nice -n 10 timeout 120s python3 eval/run_cases.py --selftest` → `19/20 cases passed`，`SELFTEST_EXIT=0`（来源：命令输出；按 `eval/run_cases.py:154-155`，自测变红才返回 0）。
- `cd situational-awareness-audit && find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__/*' -print0 | xargs -0 wc -l | tail -1` → `2213 total`；`find tests -name '*.py' ... | xargs -0 wc -l | tail -1` → `70 total`（来源：命令输出）。
- 文档底物采样口径：全读核心脚本 `audit.py`、`deadlines.py`、`eval/run_cases.py`、`tests/test_repo_hygiene.py`，全读 `README.md`、`PROVENANCE.md`、`.github/workflows/audit.yml`、`data/scores/2026Q4.json`；全部断言由 `python3 audit.py validate` 覆盖 `24` 条（来源：命令输出）。原文 PDF 不在仓内（来源：`PROVENANCE.md:19-27`），故未逐条核对原文 quote，未做外部事实复核。

---

## 1. 把这段代码的性能提升 100 倍（题面 `.agent-memory/prompts/five-questions.md:29`）

**裁决：不采纳（本轮只审不改，实测提升 0 倍；100 倍与当前亚秒 CLI 基线不匹配）。**

- 基线：`/usr/bin/time -f 'wall=%e user=%U sys=%S maxrss=%M KB' nice -n 10 timeout 120s python3 audit.py validate` → `wall=0.33 user=0.16 sys=0.03 maxrss=18740 KB`（来源：命令输出）。`python3 audit.py score` → `wall=0.18 user=0.15 sys=0.02 maxrss=18612 KB`（来源：命令输出）。
- 瓶颈依据：`audit.py:198-217` 对每个评分文件逐条线性处理，当前仅 `评分文件 1 份`、计分 `2` 条（来源：`python3 audit.py score` 输出）；`sha256_of` 按 `1 << 20` 字节分块读取（来源：`audit.py:47-52`）。没有可支撑 100 倍的当前数据规模或 profile 热点。
- 100 倍对应 validate 约 `0.0033 s`、score 约 `0.0018 s`（来源：上述 `0.33/0.18 s` 除以题面 `100`），低于本轮观察到的 Python/YAML CLI 冷启动量级；未实施优化，故真实倍数为 `0 倍`（来源：`git status --porcelain` 无本审计新增改动）。

## 2. 删掉一半代码，同时保留所有功能（题面 `.agent-memory/prompts/five-questions.md:33`）

**裁决：不采纳（可证安全删除量为 0 行；无删减，功能保全已验证）。**

- 当前 Python `2213 total` 行、测试 `70 total` 行（来源：verifier 的 `wc -l` 命令输出）；一半目标约 `1106` 行（来源：`2213/2`）。机器基线的 AST 扫描为定义 `70` 个、零名字引用 `0` 个（来源：`.agent-memory/five-questions/situational-awareness-audit.md:15-16`），本轮未找到可整类删除的死代码。
- 功能判据：`4 passed in 0.21s`、`20/20 cases passed`、自测反证 `19/20 cases passed`（来源：verifier 三条命令输出）。没有删测试、功能、错误处理或改断言（来源：`git status --porcelain` 无本审计新增改动）。
- `eval/run_cases.py` 的 `exec` 是题库执行语义而非冗余包装（来源：`eval/run_cases.py:85-98`）；`audit.py` 的 validate/seal/verify/score/brief 是五个公开命令（来源：`audit.py:235-241`），不能为凑行数删除。

## 3. 找出所有潜在的边界条件和逻辑漏洞（题面 `.agent-memory/prompts/five-questions.md:37`）

**裁决：采纳（按六类枚举，复现 1 条真漏洞；只审不修）。**「所有」不可穷尽证明，以下是检查范围与可复现结果。

### 3.1 未知 verdict 被静默当作 miss 计分（输入域）— 真漏洞

位置：`audit.py:203-217`，尤其 `hit = v == "hit"`、`partial = v == "partial"` 后无条件 `bucket[2] += 1`。合法分支只显式处理 `excluded`/`ambiguous`，拼写错误落入 miss。

复现（全部数据写到 `/tmp`，随后由 `TemporaryDirectory` 自动清理）：

```bash
cd situational-awareness-audit
nice -n 10 timeout 120s python3 - <<'PY'
import json, tempfile
from pathlib import Path
import audit
with tempfile.TemporaryDirectory(dir='/tmp', prefix='sa-audit-probe-') as d:
    p=Path(d); (p/'scores').mkdir()
    (p/'scores'/'bad.json').write_text(json.dumps({'scores':[{'id':'C19','verdict':'hti'}]}), encoding='utf-8')
    (p/'seal.json').write_text('{}', encoding='utf-8')
    audit.SCORES=p/'scores'; audit.SEAL=p/'seal.json'
    print('PROBE_EXIT', audit.cmd_score(audit.load_yaml(audit.CLAIMS)))
PY
```

复现输出：`计分条数: 1  hit 0 (0%)  partial 0 ...`、`PROBE_EXIT 0`（来源：本轮命令输出）。这会把 `hti` 当成失败而返回成功，破坏机械判定。修法与验证列第 5 条及待办。

### 六类其余结论

- **并发**：`seal` 直接 `SEAL.write_text`（来源：`audit.py:169`），无锁/原子替换；并发封存风险**未复现**，本轮不制造真实封存竞争，避免触碰 `data/seal.json`。评分/验证主路径只读（来源：`audit.py:175-232`）。
- **失败注入**：缺题库、坏 JSON、缺字段、重复 id 走 exit `2`（来源：`eval/run_cases.py:46-67`）；未知 verdict 失败注入已复现见 3.1。其他 JSON 读写中断**未复现**，未做磁盘故障模拟。
- **资源上限**：卫生测试遍历上限 `MAX_FILES = 3000`、单文件 `< 5_000_000` 字节（来源：`tests/test_repo_hygiene.py:21,26-32`）；`audit.py score` 对输入文件无大小上限（来源：`audit.py:189-200`），超大输入**未复现**，因资源纪律不构造压力文件。
- **时序**：日期格式由 `datetime.strptime(..., "%Y-%m-%d")` 校验（来源：`audit.py:93-96`），台历用 `date.fromisoformat` 并排序（来源：`deadlines.py:57-64,80`）；`20/20` 验收含到期表/渲染（来源：命令输出）。时钟并发/跨时区问题**未复现**；台历落盘明确用绝对日期避免每日 diff（来源：`deadlines.py:91-98`）。
- **权限**：CI 仅 `contents: read`（来源：`.github/workflows/audit.yml:50-51`）；eval 的 `exec` 仅执行仓内自有题库（来源：`eval/run_cases.py:85-98`），不是远程输入边界。路径逃逸/恶意 PR 题库执行**未复现**，不在本轮构造攻击性 payload。

## 4. 假设你有无限时间，重新审视整个技术方案（题面 `.agent-memory/prompts/five-questions.md:41`）

**裁决：采纳“版本化判定数据契约 + 独立判定者复核”，不采纳整体重写。**

- 当前最贵决定：以单人裁定的 `24` 条 YAML 断言和 sha256 封存作为事实核心（来源：`README.md:7,27,175-179`）。哈希只能证明字节未变，不能证明操作化正确；仓内已把该边界转成 IR-1 实验（来源：`README.md:161-173`）。
- 如果今天重做：先定义 versioned score schema，限定 verdict 枚举、每季度 claim 唯一、证据字段与汇总一致性，再让评分器只消费通过 schema 的数据；保留现有 `claims.yaml` 与封存历史，外部复核继续沿 IR-1，而非换语言重写。
- 迁移成本与回滚点：影响核心 `audit.py:185-232` 和评分文件 `data/scores/2026Q4.json:6-56`；新增 schema/测试并逐文件迁移，人力与墙钟**未测量**。回滚点 = 当前 HEAD `863590995957342aa555a32bd9548c54f7b501ad`（来源：`git rev-parse HEAD`），实际改动应独立 commit、逐文件还原；既有 `.gitattributes` 修改不得纳入。
- 真该改 = 3.1 的输入契约与 CI 验收接线；只是更优雅 = 把 `2213` 行 Python 合并成框架（来源：verifier `wc -l`），不采纳。方案改动不制造第 1 条 100 倍收益，也不要求第 2 条删一半。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍（题面 `.agent-memory/prompts/five-questions.md:45`）

**裁决：采纳 2 项有判据差距；本轮只列不改。**

| 项 | 现状证据 | 改法 | 验证方式 |
|---|---|---|---|
| 评分输入无枚举/唯一性校验 | 3.1 实测 `hti` → `计分条数: 1`、`PROBE_EXIT 0`；无条件计数在 `audit.py:203-217` | 拒绝非 `{hit,partial,miss,ambiguous,excluded}`；同文件重复 claim 报错；校验 summary 可重算 | 新增 `hti` 与重复 id 负例，修前红、修后绿；现有 `20/20` 不退化（来源：verifier） |
| 核心 CI 未跑仓内验收题库 | CI 十步仅 validate/verify/C10/台历/IR/编译/ruff（来源：`.github/workflows/audit.yml:64-123`）；`eval` 和 `tests` 不在 push paths（来源：`:29-43`），而验收标准要求 `20/20` 与 `make eval`（来源：`README.md:185-209`） | audit workflow 加 `python3 eval/run_cases.py`、`--selftest`、`pytest -q`，paths 纳入 `eval/**`、`tests/**`、依赖文件 | 注入一条已知失败 case 必须 CI 红；干净底物重跑 `20/20` 与 `4 passed`（来源：verifier） |

---

## 待办 / 未做

- 未做：修复 3.1 未知 verdict fail-open；补评分 schema/负例；把 eval/selftest/pytest 接入核心 CI；本轮遵守只审不改。
- 做不到：穷尽证明“所有边界”；原文 PDF 不在仓内，未复核 `24` 条 quote 与页码（来源：`PROVENANCE.md:19-27`）；未检查远端 CI 实际运行状态。
- 未做性能优化，实测提升 `0 倍`；未删代码，安全删除 `0` 行（来源：本报告第 1/2 节与 `git status`）。
- 探针副作用：仅在 `/tmp/sa-audit-probe-*` 临时目录生成 `scores/bad.json` 与 `seal.json`，输出已复制到本报告 3.1，`TemporaryDirectory` 退出时自动清理；未写项目数据（来源：3.1 复现命令）。
- 一句话总结：先让评分器拒绝未知 verdict，否则一个拼写错误会静默变成 miss（来源：`audit.py:203-217` 与 3.1 实测输出）。
