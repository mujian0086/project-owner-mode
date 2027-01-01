# Project Owner Mode

**Take over a stalled or drifting project cleanly.** An [Agent Skill](https://agentskills.io/) that keeps earlier requirements intact, drops failing approaches, and checks the real deliverable before handing it back.

In long projects, assistants tend to lose track of earlier constraints, keep patching a dead-end approach, stall on a single blocker, or hand back a status summary instead of checked output. Project Owner Mode reframes the task around one question—*if you were responsible from day one, what would you keep, stop, or change?*—and guides four concrete steps.

- **Recover the whole request**

  Read the original goal, later corrections, current permissions, work in flight, and actual output. Apply changes only where they supersede an earlier requirement, and treat proposed methods as hypotheses.
- **Focus on the biggest gap**

  Drop a low-value approach without dropping the requirement it served, keep work with the component that owns it, and reuse valid evidence instead of repeating settled checks.
- **Keep unblocked work moving**

  Pause only what a local blocker affects while continuing independent work in scope, honor global pauses immediately, and never infer permission to spend, publish, change assignments, or resume paused work.
- **Close the loop**

  Collect actual deliverables, check the changed behavior through the intended entry point, keep pending review distinct from approval, and hand over both the artifact and an honest account of any remaining gaps.

## Use it

Place the `project-owner-mode` folder in a skill directory supported by your assistant. Keep `SKILL.md` directly inside it. If you cloned this repository into a folder with a different name, use `project-owner-mode` as the installed folder name.

Try asking “Take over the stalled release. Keep the offline requirement, use the revised layout, and bring back a build I can open.”

Suppose a catalog needs to display illustrations from a design tool. The catalog team can finish importing and displaying the files while the design team decides how to edit them. Building a second editor in the catalog would delay the requested result.

For a one-line fix, just make the fix. For a review, give a recommendation and stop. This skill provides guidance. Scheduling, background wakeups, access control, and independent reviewers depend on the host.

## How it fits

Use Explorer to find alternatives, Smart Decision to choose a path under uncertainty, and Less Work to cut unnecessary steps on an agreed path. Each is optional. Project Owner Mode keeps responsibility for the outcome and handoff.

## Sources and rights

This is an original revision of our project takeover instructions. We studied [skill-replan](https://github.com/vanvanni/skill-replan), [agent-harness](https://github.com/0xenzyme/agent-harness), [Owner Decisions](https://github.com/nyxandro/owner-decisions-skill), [GitLab's DRI practice](https://handbook.gitlab.com/handbook/people-group/directly-responsible-individuals/), and [Shape Up](https://basecamp.com/shapeup/2.2-chapter-08). No third-party code or skill files are bundled. Each source retains its own terms. Project Owner Mode is available under the [MIT License](LICENSE).

## 中文说明

**接手卡住或跑偏的项目，保住原有需求，交回核对过的成品。** 这是一个面向项目接手与重审的 [Agent Skill](https://agentskills.io/)。

项目拉长后，AI 助手常会丢掉早期约束、顺着走不通的方案继续修补、被单个阻塞拖停全局，或只交回进展汇报而不是核对过的成品。Project Owner Mode 让助手站在“从第一天就对结果负责”的视角，先判断哪些该留、哪些该停、哪些该改，再按四步推进。

- **找回完整要求**

  通读原始目标、后续纠正、现有授权、进行中的工作与实际产出。新决定只覆盖它真正替代的部分，保留其余需求与明确决策，把既有做法当作可替换的假设。
- **盯住最大缺口**

  放弃低价值或走不通的路线，但不放弃它原本服务的需求。把改动留在归属组件内，复用已有有效证据，不重复验证已确认的结论。
- **继续推进未受阻的工作**

  局部受阻只暂停受影响部分，范围内可独立推进的继续做。遇到全局暂停立即停手。不自行推定支出、发布、调整分工或恢复暂停工作的权限。
- **核对实物并完成交接**

  收回真实交付物，亲自通过目标入口核对改动效果。区分“待评审”和“已通过”。交付成品与关键证据，并交代每个真实缺口的原因、是否值得继续，以及谁在什么条件下能接下一步。

把含有 `SKILL.md` 的 `project-owner-mode` 目录放入客户端支持的技能目录。可以这样说：“接手这次交付，保留离线能力，按新布局给我可打开的版本。”

探索者找路，聪明决策选路，Less Work 精简步骤，负责人对交付负责。按需选用。普通小修直接做，只要求评审时止于建议。技能不提供后台调度，也不授予操作权限。参考来源见上，未打包第三方代码或技能文件，本技能采用 [MIT 许可证](LICENSE)。
