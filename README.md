# Project Owner Mode

A small [Agent Skill](https://agentskills.io/) for taking over an unfinished project. It helps an assistant remember what the user still needs, abandon an unproductive approach, and bring back the finished work.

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

接手项目或反复偏离目标时，先找回原始要求、最新决定、现有授权和实际成果。改路线时保留原需求。一项受阻，继续其他可以独立推进的工作。收回实物后，交代还差什么、值不值得继续、谁能在什么条件下接手。

把含有 `SKILL.md` 的 `project-owner-mode` 目录放入客户端支持的技能目录。可以这样说：“接手这次交付，保留离线能力，按新布局给我可打开的版本。”

探索者找路，聪明决策选路，Less Work 精简步骤，负责人对交付负责。按需选用。普通小修直接做，只要求评审时止于建议。技能不提供后台调度，也不授予操作权限。参考来源见上，未打包第三方代码或技能文件，本技能采用 [MIT 许可证](LICENSE)。
