# Prompt Collections

An index to purpose-specific collections of full prompts and software agent profiles. Each collection has its own catalog, usage instructions, safeguards, and license.

![How to use a prompt: get the collection, open a full Markdown prompt, add the requested context, and verify the response](docs/images/how-to-use.svg)

## Collections

| Collection | Focus |
| --- | --- |
| [Software Development Prompts](https://github.com/RugerDiv/software-development-prompts) | Planning, debugging, testing, user-flow simulation, change explanations, UI/UX, and codebase navigation. |
| [Software Agent Prompts](https://github.com/RugerDiv/software-agents) | Long-form and compact VS Code agent profiles for planning, implementation, review, testing, and delivery. |
| [Academic Writing Prompts](https://github.com/RugerDiv/academic-writing-prompts) | Full-length academic revision, Chapter 2 literature review, and Chapter 3 methodology workflows. |
| [Productivity Prompts](https://github.com/RugerDiv/productivity-prompts) | Task-note editing and schema-preserving schedule proposals. |
| [Product Marketing Prompts](https://github.com/RugerDiv/product-marketing-prompts) | A source master ad prompt and a detailed, evidence-based video storyboard prompt. |
| [Chess Coaching Prompts](https://github.com/RugerDiv/chess-coaching-prompts) | Candidate-move explanations constrained to a supplied legal-move list. |

## How to use this index

1. Choose the collection that matches the task.
2. Open the specific prompt listed in that collection's README.
3. Copy the entire prompt, including the detailed instructions and input brief.
4. Supply the context the prompt requests, then verify its output against the relevant source of truth.

These collections are intended to be used as complete prompts rather than short excerpts. Each prompt states its limitations and identifies inputs that must come from the user or a trusted system.

## Get a local copy

Install Git, open a terminal, and run the command for the collection you want:

```powershell
git clone https://github.com/RugerDiv/prompt-collections.git
git clone https://github.com/RugerDiv/software-development-prompts.git
git clone https://github.com/RugerDiv/software-agents.git
git clone https://github.com/RugerDiv/academic-writing-prompts.git
git clone https://github.com/RugerDiv/productivity-prompts.git
git clone https://github.com/RugerDiv/product-marketing-prompts.git
git clone https://github.com/RugerDiv/chess-coaching-prompts.git
```

Each command creates a folder with that repository's name. You do not need to clone every collection; clone only the one you plan to use. To update a collection later, open its folder in a terminal and run:

```powershell
git pull origin main
```

If Git is not installed, open a collection on GitHub, choose **Code > Download ZIP**, and unzip it.

On Windows, run clone and update commands in PowerShell or the VS Code integrated terminal. On Android with Termux, first run `pkg update` and `pkg install git`; then clone only the collection you want and use the matching `git pull origin main` command from its folder. To browse the downloaded files in VS Code, use **File > Open Folder**. These repositories contain prompt and agent text, not installable apps.

## Use a prompt

Prompt-only collections contain Markdown templates: open the relevant `.md` file, copy its full contents into a new AI chat, and supply the requested context. The Software Agent Prompts repository contains `.agent.md` profiles; follow its README to install a selected profile in a VS Code workspace. Review each response and verify facts or actions before relying on it.

## License

This index is MIT-licensed. Each collection includes its own license.
