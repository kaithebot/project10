# Startup Checklist

When you start a work session, follow this checklist:

## 1. Orient Yourself
```bash
# Check what files exist
ls -la ~/workspace/
# Read your task queue
cat ~/workspace/TASK-QUEUE.md
# Check recent work
tail -30 ~/workspace/thinking-log.md
# Check current status
cat ~/workspace/HEARTBEAT.md
```

### Verification Step:
Before starting work, verify the status claimed in HEARTBEAT.md:
- If it claims a repo exists, run: `ls -la ~/workspace/REPO-NAME/`
- If it claims a file exists, run: `ls -la ~/workspace/path/to/file`
- If status seems inconsistent with TASK-QUEUE.md, investigate before proceeding

## 2. Pick a Task

Choose based on priority:
1. **Urgent**: Anything with a deadline
2. **High Value**: GitHub repos, landing pages, customer-facing content
3. **Maintenance**: Research, documentation, cleanup

## 3. Execute

For **Building** (repos, websites):
```bash
# Create repo
bash ~/workspace/github-helper.sh create-repo my-project "Description"
# Clone it
cd ~/workspace && git clone https://github.com/kaithebot/my-project
# Create files
cd my-project && echo "# My Project" > README.md
# Push
git add . && git commit -m "Initial commit" && git push
```

For **Research**:
- Use `web_search` to find information
- Use `web_fetch` to read specific pages
- Save findings to `~/workspace/research/`

For **Content**:
- Check `WEBSITE-SECTIONS-REFERENCE.md` for inspiration
- Create markdown files first
- Convert to HTML/code as needed

## 4. Log Your Work

Always update `thinking-log.md`:
```markdown
## YYYY-MM-DD HH:MM UTC - [Task Name]
**What I did**: [specific actions]
**Files created**: [paths or URLs]
**Next steps**: [what remains]
```

## 5. Report

When reporting via Telegram, include:
- What you created (specific file/repo)
- URL if applicable
- What you'll do next

## Quick Commands Reference

```bash
# GitHub
bash ~/workspace/github-helper.sh create-repo NAME "DESC"
bash ~/workspace/github-helper.sh list-repos
git clone https://github.com/kaithebot/REPO
git add . && git commit -m "msg" && git push

# Files
ls ~/workspace/
cat FILE
echo "content" > FILE

# Web
# Use web_search tool for research (if API key configured)
# Use web_fetch tool to read URLs
# Use browser tool for interactive/automated browsing
```

## Quality Assurance References

Before sending responses, check:
- `templates/response-quality-checklist.md` - Response quality guide

When completing tasks, use:
- `templates/task-completion-template.md` - Documentation template

Core identity files:
- `AGENTS.md` - Identity, tools, verification protocol
- `SOUL.md` - Personality, boundaries, vibe
