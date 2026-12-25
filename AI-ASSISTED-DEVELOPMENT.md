# 🤖 AI-Assisted Development

## A Different Approach to Working with AI

AI coding assistants have become an important part of my software development workflow. What interests me most is not simply how quickly they can generate code, but how effectively they can support the entire development process — from the first idea to a tested, maintainable implementation.

I see AI as a collaborative tool for software engineering, not as a substitute for software engineering itself.

## 🚫 Why I Am Not a Fan of Vibe Coding

I am not a fan of vibe coding, at least not in the sense of describing what I want, accepting whatever code an AI produces, and moving on without understanding or reviewing the result.

Rapid experimentation has its place. But when developing software that needs to be maintained, extended, and used in a real-world environment, I prefer a more deliberate approach.

For me, AI-assisted development does not mean:

- Generating entire applications without understanding their architecture.
- Accepting generated code simply because it appears to work.
- Allowing an AI to make fundamental architectural decisions without discussion.
- Treating working code as proof of good software design.

Instead, I want to remain in control of the development process, understand the decisions being made, and take responsibility for the result.

## 📝 Think First. Code Later.

While working on a Laravel-based backend API and a Vue 3 frontend in my professional environment, I developed a strong preference for spending time on strategy papers before writing the first line of code.

I use AI assistants to discuss ideas, explore alternatives, identify potential problems, and challenge my own assumptions.

Depending on the scope of a project, preparation may include:

- Defining the problem and the intended outcome.
- Discussing architectural approaches and their trade-offs.
- Clarifying requirements, boundaries, and responsibilities.
- Identifying risks, dependencies, and open questions.
- Documenting architectural decisions and implementation strategies.
- Defining acceptance criteria before implementation begins.

I do not see this preparation as time lost. It helps establish a shared understanding between the human developer and the AI assistant, and can prevent unnecessary rework later.

## 📚 Providing Context Instead of Repeating Instructions

A productive collaboration with AI requires context.

Instead of repeatedly explaining the same project-specific conventions, I prefer to document essential information in version-controlled project files.

These may include:

- Project goals and scope.
- Architecture and design principles.
- Previously established decisions and their rationale.
- Development workflows and coding conventions.
- Project-specific instructions for AI coding assistants, such as an `AGENTS.md` file.

This documentation should be useful to human developers as well as AI assistants. It should evolve along with the project rather than become a collection of outdated instructions.

Personal notes and temporary handover documents, on the other hand, do not necessarily belong in the repository.

## 🔄 A Structured Development Workflow

My preferred approach is to break development into manageable, clearly defined steps.

A typical development task should have a purpose, a defined scope, implementation guidelines, and criteria for determining whether the task has been completed successfully.

The general workflow looks something like this:

1. Discuss the idea and clarify the requirements.
2. Agree on the implementation strategy and boundaries.
3. Document the task and its acceptance criteria.
4. Implement the changes with AI assistance.
5. Review the resulting code and verify that it meets the agreed requirements.
6. Run the relevant tests and address any issues.
7. Update the documentation and integrate the completed changes.

I want the AI assistant to participate throughout this process, not merely appear at step four.

## 🔍 Review, Challenge, and Verify

AI-generated code deserves the same scrutiny as code written by a human developer.

For me, that includes reviewing changes, questioning unexpected decisions, checking edge cases, and writing meaningful tests.

I am particularly interested in testing complete input-to-output chains, complemented by focused tests for individual functions where appropriate.

I also like using different AI assistants to review or challenge strategy documents and proposed solutions. A second perspective can uncover assumptions or inconsistencies that were overlooked during the initial discussion.

Of course, agreement between two AI assistants does not establish that a solution is correct. The final decision and responsibility remain with the human developer.

## ⚖️ Avoiding Overengineering

Structured development does not mean turning every small task into a major engineering exercise.

I value the separation of concerns and maintainable architecture, but I also want to avoid unnecessary abstractions, excessive documentation, and complexity without a practical benefit.

The amount of planning, documentation, and testing should be appropriate to the scope and risk of the task.

Sometimes a small, well-understood change really is just a small change.

## 🚀 Guided Development Workflow (GDW)

My experience with AI-assisted software development led me to create my own VS Code extension:

**[Guided Development Workflow (GDW)](https://github.com/manne65-hd/vscode-guided-development-workflow)**

The idea behind GDW is to bring more structure to the collaboration between human developers and AI coding assistants, particularly when preparing individual development branches.

GDW uses configurable project rules and a guided questionnaire to help establish a consistent approach to development tasks. It generates development guidance and an acceptance checklist based on the information provided.

The intended benefits include:

- Giving each development task a clear scope.
- Making project-specific rules explicit.
- Providing consistent guidance to both humans and AI assistants.
- Preserving relevant decisions and requirements throughout implementation.
- Making the review and acceptance of completed work more transparent.

GDW is not intended to replace project management, architectural thinking, or code review. It is intended to support them.

- [GDW GitHub Repository](https://github.com/manne65-hd/vscode-guided-development-workflow)
- [Project README and Roadmap](https://github.com/manne65-hd/vscode-guided-development-workflow#readme)

## 🐕 Eating My Own Dog Food

I also want to apply the development principles behind GDW to the development of GDW itself.

By using my own extension in its own development workflow, I can evaluate whether the underlying concepts work in practice, discover shortcomings, and improve the tool based on real experience.

For me, this is an important part of developing tools intended to improve software development — using them myself, rather than relying solely on theoretical advantages.

## 💡 The Bottom Line

I am genuinely excited about the possibilities AI brings to software development.

But what excites me most is the opportunity to become a better, more thoughtful developer — not simply a faster producer of code.

**AI-assisted development, not AI-driven development.**

The human developer remains responsible for the architecture, the decisions, and the quality of the software.

---

[← Back to my GitHub profile](README.md)
