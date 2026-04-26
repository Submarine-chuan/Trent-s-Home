## Skill Advisor Skill建议者

根据用户的Prompt，推荐合适的已安装Skill，然后来处理该请求。<br>
`skill-advisor` is a lightweight Codex/Claude Code skill that recommends which installed skill should handle a raw user request.
It is designed as a pure reasoning skill: no scripts, no local dependencies, and no hard-coded skill catalog. It adapts to the skills visible in the current environment.

## What It Does

- 自动判断用户请求是否需要技能处理，以及需要单个或多个技能协同处理。
- 清晰说明推荐每个技能的理由。
- 为每个推荐的技能附带简短功能说明。
- 当需要多个技能时，给出推荐的调用顺序。
- 若当前无法读取已安装技能列表，会主动请求获取 `/skills` 命令的输出信息。
- Recommends whether a request needs no skill, one skill, or multiple skills.
- Explains why each skill is recommended.
- Includes a short summary for every recommended skill.
- Suggests the order when multiple skills should be used.
- Asks for the current `/skills` output when the installed skill catalog is not visible.

## Files

- `skill-advisor/SKILL.md`: the skill instructions.技能的核心指令文件。
- `skill-advisor/agents/openai.yaml`: UI metadata for skill lists and chips.用于技能列表和UI标签的元数据配置文件。

## Usage

Install the `skill-advisor` folder into your Codex skills directory, then ask for skill routing, for example:

```text
帮我推荐处理这个请求的技能：我想合并并压缩一个PDF文件。<br>
Which skill should handle this request: I want to merge and compress a PDF.

```
