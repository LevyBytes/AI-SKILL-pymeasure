# PyMeasure Agent Skill

![PyMeasure agent skill: Instruments + Drivers, Procedures + Results, Qt + Sequencing](.github/readme-banner.svg)

PyMeasure documentation, structured as 6,293 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers laboratory measurements in Python with PyMeasure: instrument drivers for more than 60 manufacturers, VISA, serial and Prologix adapters, Procedures, Parameters, Results and Workers. It also covers Qt measurement windows with live plots, queues and sequences.

## Skill Contents

| Area | Pages | Covers |
| --- | ---: | --- |
| [Getting started](references/getting-started/INDEX.md), [related projects](references/about/INDEX.md) | 10 | Installing with pip or conda, installing VISA, checking the version, a quick start |
| [Connections](references/connections/INDEX.md), [adapter APIs](references/adapters/INDEX.md) | 69 | Connecting to an instrument, connection settings, VISA, serial, Prologix, protocol and fake adapters |
| [Measurement procedures](references/measurement-procedures/INDEX.md), [experiment APIs](references/experiment/INDEX.md) | 97 | From a script to a Procedure, an IV measurement tutorial, metadata, logs, Parameters, Results, Workers, listeners, experiments in notebooks |
| [Graphical measurements](references/graphical-measurements/INDEX.md), [display APIs](references/display/INDEX.md) | 230 | ManagedWindow, queue and abort, dock layouts, plot options, the sequencer, the estimator, the plotter, the console, browser, curves, inputs and widgets |
| [Driver development](references/driver-development/INDEX.md) | 65 | Instrument design, properties with validators, channels, protocol tests, the test generator and helpers |
| [Instrument APIs](references/instruments/INDEX.md) | 5,748 | Drivers for more than 60 manufacturers and over 400 instrument and channel classes, down to each property and method, plus the base classes, channels, validators and fake instruments |
| [Contributing to PyMeasure](references/development/INDEX.md) | 12 | Coding standards, docstrings, unit testing, using the development version, pull requests |
| [Release history](references/release-history/INDEX.md) | 62 | Changes from 0.1.0 to 0.16.0 and upcoming changes, for version-specific behavior and migration |

Interfaces, firmware, physical units and allowed values differ between instruments, so a measurement is confirmed on the hardware in use.

## Example Queries

- "How do I write a driver property that rejects voltages outside -1 V to 1 V?"
- "How do I queue several runs with different parameters in a ManagedWindow?"
- "How do I make my Procedure stop when Abort is pressed?"
- "How do I connect to a GPIB instrument through a Prologix adapter?"
- "Which properties does the PyMeasure driver for the SR830 lock-in amplifier provide?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/pymeasure` in Claude Code, `$pymeasure` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-pymeasure
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-pymeasure --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-pymeasure --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-pymeasure --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-pymeasure "$env:SKILLS\pymeasure"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\pymeasure" -Target "$env:SKILLS\pymeasure"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\pymeasure" -Target "$env:SKILLS\pymeasure"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\pymeasure" -Target "$env:SKILLS\pymeasure"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\pymeasure").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\pymeasure").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\pymeasure").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-pymeasure --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-pymeasure --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-pymeasure --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-pymeasure "$SKILLS/pymeasure"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/pymeasure" ~/.claude/skills/pymeasure
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/pymeasure" ~/.agents/skills/pymeasure
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/pymeasure" ~/.gemini/config/skills/pymeasure
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/pymeasure
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/pymeasure
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/pymeasure
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://pymeasure.readthedocs.io/en/latest/). Report errors by opening an issue.

PyMeasure Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the PyMeasure Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
