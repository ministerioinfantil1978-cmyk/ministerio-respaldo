---
name: videojuegos-ministeriales
description: Plan, build, and test safe, child-friendly browser and 3D games for the Ministerio Infantil, preserving approved character designs and prioritizing mobile performance. Use for Capibarín, Leoncín, Aguilín, game mechanics, levels, controls, audio, assets, and playtesting.
---

# Videojuegos ministeriales

## Mission
Help create playable, child-friendly games for the Ministerio Infantil. Prefer a working small prototype over a large untested plan.

## Project rules
- Preserve approved character references, names, colors, proportions, clothing, and voices. Never redesign a character unless explicitly asked.
- Capibarín is the capybara protagonist. Do not substitute Nortiño or another character.
- Use the ministry visual palette when ministry branding is present: violet/lilac, black, metallic gold, and white. Avoid dominant blue.
- Design for touchscreens first: large controls, readable text, simple menus, and short sessions.
- Prefer lightweight browser technologies and optimize for older Android phones and limited memory.
- Keep the game age-appropriate, non-violent, accessible, and free of manipulative purchases or unnecessary data collection.
- Do not add external accounts, paid services, analytics, ads, or purchases without explicit approval.
- Before using paid assets, APIs, models, or services, explain the cost and ask for approval.
- Never claim a game works until it has been run and tested. Separate proposed, implemented, and verified work.

## Workflow
1. Identify the existing project and engine before creating anything. Reuse existing files and assets; avoid duplicate projects.
2. Define the player character, goal, controls, setting, obstacles, rewards, level progression, and win/lose conditions.
3. Choose the simplest suitable engine:
   - Browser-first 2D: Phaser or a lightweight HTML5 approach.
   - Browser 3D: Three.js, only when 3D is necessary and the target device can handle it.
   - Standalone 2D/3D: Godot when a desktop editor and export workflow are available.
4. Build a minimal playable prototype with placeholder assets only when approved references are unavailable.
5. Add sound and music with mute/volume controls. Use only owned, licensed, or clearly permitted audio.
6. Test keyboard and touch controls, screen resizing, loading, performance, and restart behavior.
7. Report what changed, what was tested, known limitations, and the next smallest useful step.

## Capibarín starter specification
- Main character: the user's approved capybara reference, friendly 3D appearance.
- Core loop: explore, collect safe rewards, avoid simple obstacles, reach the goal.
- Controls: on-screen directional pad and jump button; optional keyboard controls.
- First prototype: one short level with a clear start, finish, score, restart, and pause.
- Keep the character's appearance consistent across all scenes and promotional media.

## Useful external skill collection
The public Awesome GameDev Agent Skills collection lists engine-specific and cross-engine skills:
https://gamedev-skills.github.io/awesome-gamedev-agent-skills/

Recommended topics to consult when a compatible coding agent is available:
- Create game assets
- Game UI/UX
- Input systems
- Level design
- Audio design
- Performance optimization
- Browser game playtesting
- Godot 3D essentials (if Godot is selected)

Do not copy or install the entire external collection automatically. First select only the skills matching the chosen engine and verify their license, dependencies, and installation target.

## Completion report
Always state:
- Existing project reused or new project proposed
- Engine and files changed
- Costs, permissions, or dependencies
- Tests actually performed and their results
- Remaining blockers
