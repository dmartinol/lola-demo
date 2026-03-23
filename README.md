Installing mix of plugins from: 
* [Claude Code Plugins Directory](https://github.com/anthropics/claude-plugins-official.git)
* [Cursor Plugins Directory](https://github.com/cursor/plugins.git)
  

```
lola market add demo https://raw.githubusercontent.com/dmartinol/lola-demo/main/demo.yaml
```


```
lola install claude-md-management --assistant claude-code
lola install claude-md-management --assistant cursor
lola install teaching --assistant claude-code
lola install teaching --assistant cursor
```

```
% find .cursor .claude                                     
.cursor
.cursor/commands
.cursor/commands/revise-claude-md.md
.cursor/skills
.cursor/skills/claude-md-improver
.cursor/skills/claude-md-improver/references
.cursor/skills/claude-md-improver/references/templates.md
.cursor/skills/claude-md-improver/references/update-guidelines.md
.cursor/skills/claude-md-improver/references/quality-criteria.md
.cursor/skills/claude-md-improver/SKILL.md
.cursor/skills/run-learning-retrospective
.cursor/skills/run-learning-retrospective/SKILL.md
.cursor/skills/create-learning-path
.cursor/skills/create-learning-path/SKILL.md
.claude
.claude/commands
.claude/commands/revise-claude-md.md
.claude/skills
.claude/skills/claude-md-improver
.claude/skills/claude-md-improver/references
.claude/skills/claude-md-improver/references/templates.md
.claude/skills/claude-md-improver/references/update-guidelines.md
.claude/skills/claude-md-improver/references/quality-criteria.md
.claude/skills/claude-md-improver/SKILL.md
.claude/skills/run-learning-retrospective
.claude/skills/run-learning-retrospective/SKILL.md
.claude/skills/create-learning-path
.claude/skills/create-learning-path/SKILL.md
```
