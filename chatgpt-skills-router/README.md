# ChatGPT Skills Router — Quick Start

This folder contains a portable ChatGPT-oriented adaptation of Matt Pocock's `ask-matt` concept, extended to discover the user's Dynamics CRM skills and future local/uploaded skills.

## Files

- `CHATGPT_SKILLS_ROUTER.md` — routing policy and execution rules.
- `SKILL_REGISTRY.md` — verified catalogue of skill sources and exact source paths.
- Original Matt Pocock files remain in Matt's repository and are not copied or modified here.
- User's Dynamics CRM skill files remain in the existing plugin directory and are not modified here.

## Use in ChatGPT

1. Create or open a ChatGPT Project.
2. Add `CHATGPT_SKILLS_ROUTER.md` and `SKILL_REGISTRY.md` as Project files.
3. Add this instruction to the Project instructions:

   > For engineering and planning requests, consult CHATGPT_SKILLS_ROUTER.md and SKILL_REGISTRY.md first. Discover the relevant source skills, read their exact SKILL.md instructions when accessible, preserve source attribution, and do not claim execution without evidence. Follow the user's approved scope and ask before external or repository changes.

4. Start a request with:

   ```text
   Use the Skills Router.
   Classify this request, identify the relevant skills from all registered sources,
   verify the source instructions, explain the workflow, and proceed within the
   approved scope. Do not invent facts or schema details.
   ```

## Important product limitation

These files do not install a native ChatGPT Skill, create a global slash command, or guarantee automatic use in every chat. They are portable instructions for a Project or conversation. Account features and file limits depend on the ChatGPT plan and current product availability.

## Updating the registry

When adding a skill:
1. Provide its complete `SKILL.md` or an accessible source path.
2. Verify the content and provenance.
3. Add a new entry to `SKILL_REGISTRY.md`.
4. Keep original skill files unchanged unless editing is explicitly requested.
