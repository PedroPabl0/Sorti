# 📚 Sorti

**A desktop study planner that reads a student's university courses, schedules their study before every exam, and hands today's session to Claude with one click.**

<!-- ▼▼▼ DEMO VIDEO: drag your .mp4 here in the GitHub editor, then delete this line. ▼▼▼ -->

<p align="center">
  <a href="https://github.com/PedroPabl0/sorti/releases/latest"><b>⬇️ Download for Windows</b></a>
</p>

---

## The problem

A university student juggles five or six courses at once. Everything they need (syllabi, exam dates, grade weights, professor announcements, course files) is buried inside the university's learning platform, course by course. Nobody turns that into a plan. Students find out about an exam when it is already close, cram the night before, and spend more time figuring out *what* to study than studying.

## What Sorti does

1. **Reads your courses.** Sorti opens your university's official login window (Microsoft sign-in) and reads your courses, syllabi, evaluations, deadlines and announcements. It never sees or stores your password.
2. **Builds your plan.** Every evaluation is ranked by urgency (grade weight vs. days left) and the study time is split into blocks across the days before it, fitted to the hours you say you have available.
3. **Tells you what to do today.** Open the app and the next session is waiting: which course, which exam it prepares, how much that exam is worth, when it is, and how long to study.
4. **Starts the session with AI.** One button, *Study now with Claude*, opens a tutoring session already loaded with that course's real syllabus and material.

## The Claude integration

Sorti ships its own **MCP server** (Model Context Protocol), so Claude Desktop and Claude Code can read the student's plan directly from their computer. It is read-only and has 7 tools: next session, today's blocks, upcoming evaluations, course material, full document reader, course announcements and connector health.

The built-in `study-today` session follows a fixed teaching loop: a 3-line summary of what is due, 3 diagnostic questions, explanations only where the student failed, practice exercises in the style of that course's exams, and a closing note on what to review tomorrow.

Connecting takes one click: the app finds the Claude Desktop config, backs it up, adds itself and validates it, with an undo button.

## Privacy by design

- No servers, no telemetry: the plan lives on the student's computer.
- Login happens in the university's own window; Sorti never handles credentials.
- Read-only access to the course platform: it cannot submit, post or change anything.

## Who it is for

University students with many parallel courses, especially those who already study with AI and want it working on *their* actual material and calendar. It runs today on **Webcursos**, the Moodle platform of Universidad Adolfo Ibáñez (Chile). The approach works for any Moodle-based university, which covers most universities in Latin America.

## Status

🟢 **v2.4 shipped.** Windows 10/11 installer (no admin rights needed, SHA-256 checksums published), automatic course sync, MCP connector for Claude, light and dark mode, unit and end-to-end tests.

---

> 🔒 The source code is private. This repository shows what the product does and how it works.

**Pedro Pablo Vergara** · Industrial Engineering, Universidad Adolfo Ibáñez (Chile)
