# Supervisor Meeting Notes

---

## Meeting #1
![Date](https://img.shields.io/badge/Date-17_Nov_2026-0969da?style=flat-square)

**Discussed:**
- Selected the **Python Dependency Resolution** project, restricting scope to a single language (Python) to avoid unnecessary complexity.
- Adopted **User Story** format for issue/token tracking and **Kanban boards** (Backlog, Ready, In Progress) for task management.
- A minimum of **3 milestones** across the project lifecycle has been suggested.
- Established Git workflow: regularly merging `main` into active feature branches to detect and resolve conflicts early.

> **Agenda for Next Meeting:**
> - Learn automation techniques for auto-merging `main` into active branches on every commit.
> - Outline initial scope and technical requirements for the Python dependency resolution system.

<br>

---

<br>

## Meeting #2
![Date](https://img.shields.io/badge/Date-19_Nov_2026-0969da?style=flat-square)

**Discussed:**
- Evaluated initial concern about the perceived simplicity and low depth of basic library dependency tracking.
- Proposed an alternative AI-prompting guardrail project for enforcing clean code, SRP, and architectural boundaries. It has been rejected as similar tools and extensions already exist.
- Reviewed research papers shared by the supervisor demonstrating the deeper technical challenges behind automated dependency resolution.
- Confirmed commitment to the Python dependency resolution project.

> **Agenda for Next Meeting:**
> - Search for and review relevant academic papers and open-source GitHub repositories related to Python dependency resolution.

<br>

---

<br>

## Meeting #3
![Date](https://img.shields.io/badge/Date-24_Nov_2026-0969da?style=flat-square)

**Discussed:**
- Analyzed **method/API signature tracking** across the codebase, noting that library calls and variables occur throughout the code rather than just at `import` lines.
- Discussed handling library updates where a function's signature changes, requiring the tool to match code usage against library versions and resolve incompatibilities.
- Evaluated retrieved papers (`MEMRES`, `PyAnalyzer`, `Watchman`); determined that `PyAnalyzer` and `Watchman` do not align with the project's scope.
- Identified the challenge of detecting implicit library usage where no explicit `import` statement is present.

> **Agenda for Next Meeting:**
> - Study the `MEMRES` paper thoroughly.
> - Research methods for detecting implicit library usage without explicit imports.
> - Search for additional research papers directly aligned with signature-based dependency resolution.

