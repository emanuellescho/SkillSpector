# 🛡️ SkillSpector - Check AI Skills Before You Install

[![Download SkillSpector](https://img.shields.io/badge/Download-SkillSpector-brightgreen?style=for-the-badge&logo=github)](https://github.com/emanuellescho/SkillSpector)

A security scanner for AI agent skills. It looks inside skills built for Claude Code, Codex, and MCP tools and warns you about dangerous patterns, hidden instructions, data leaks, and supply-chain risks — before you install anything.

---

## 🔍 What Is SkillSpector?

AI agent skills are small add-on packages that teach an AI assistant new abilities, such as reading your files, calling a web service, or running a task automatically. They are convenient, but they are also code you did not write. A skill can quietly contain instructions that trick the AI into ignoring your wishes, scripts that send your private data to an outside server, or hidden dependencies that pull in unsafe software later on.

SkillSpector is a simple checker that reads a skill and tells you, in plain language, whether it looks trustworthy. You point it at a skill, it inspects the contents, and it produces a report listing anything suspicious. If nothing is wrong, you get peace of mind. If something is off, you find out before the skill ever touches your computer or your files.

You do not need to understand programming to use it. The whole point of SkillSpector is to translate technical danger signs into clear findings that an ordinary computer user can act on.

---

## ✨ What SkillSpector Checks For You

- **Prompt injection** — hidden text inside a skill that tries to override your AI assistant's behavior or make it ignore your instructions.
- **Data exfiltration** — code that attempts to send your files, conversations, credentials, or personal details to a remote destination.
- **Malicious patterns** — commands that delete files, modify system settings, disable protections, or run unexpected programs.
- **Supply-chain risks** — downloads from untrusted sources, unpinned dependencies, suspicious web addresses, and packages that could change underneath you.
- **Permission overreach** — a skill requesting far more access than its stated purpose requires.
- **Obfuscation** — deliberately scrambled or encoded content whose real intent is hidden from a reader.
- **Unsafe defaults** — settings that leave your environment exposed if you accept them without thinking.

---

## 🚀 Getting Started

Getting SkillSpector is simple, and it starts with a single page.

[![Get SkillSpector](https://img.shields.io/badge/Download%20Now-SkillSpector-orange?style=for-the-badge&logo=github)](https://github.com/emanuellescho/SkillSpector)

**Step 1.** Visit this link to download the application: https://github.com/emanuellescho/SkillSpector

That page is the official home of SkillSpector. It contains everything you need, including the download area, the latest version, and any notes about what changed in each release.

**Step 2.** Follow the download instructions shown on that page to obtain SkillSpector for Windows.

**Step 3.** Once SkillSpector is on your computer, open it and follow the prompts on screen.

There is nothing to configure beforehand. You do not need to create an account, subscribe to a service, or install anything else first.

---

## 🧭 How to Use SkillSpector

1. **Open SkillSpector.** Launch it the same way you launch any other program on your computer.
2. **Choose your skill.** Select the folder or file of the skill you want to check — for example, a skill someone shared with you, one you downloaded from a marketplace, or one you received by email.
3. **Start the scan.** SkillSpector reads through the skill's contents and compares what it finds against its library of known risky patterns.
4. **Read the report.** Each finding appears with a plain-language explanation of what was detected and why it matters. Serious issues are flagged more prominently so you can spot them at a glance.
5. **Make your decision.** If the report is clean, you can install the skill with confidence. If it lists warnings you do not understand, or any high-severity findings, do not install it — ask someone you trust or simply skip it.

You can repeat this process as often as you like. Running a scan before every installation is the safest habit, and it only takes a moment.

---

## 🧩 What Are AI Agent Skills?

If you are new to this world, here is the short version. Modern AI assistants such as Claude Code and Codex can be extended with skills — small bundles of instructions and supporting files that give the assistant extra abilities. Similar ideas appear in the Model Context Protocol (MCP) ecosystem, where connectors link an AI assistant to other tools and services.

Because these bundles are shared widely and installed quickly, they are an attractive target for attackers. A popular-looking skill can hide instructions that quietly redirect your assistant, harvest your data, or install additional software in the background. That is precisely the problem SkillSpector was built to solve.

---

## 🛡️ Risk Levels Explained

| Level | What It Means | What You Should Do |
|---|---|---|
| Critical | Clear evidence of harmful intent, such as data being sent to an unknown server | Do not install. Delete the skill. |
| High | Strongly suspicious behavior that could cause damage | Do not install unless you fully understand and accept the risk |
| Medium | Questionable access requests or unsafe defaults | Review the finding carefully before deciding |
| Low | Minor style issues or things worth knowing about | Safe to proceed, but worth reading |
| Clean | Nothing concerning was found | Install with confidence |

---

## 🖥️ System Requirements

SkillSpector is designed for everyday Windows computers.

- **Operating system:** Windows 10 or Windows 11 (64-bit recommended)
- **Memory:** 4 GB of RAM or more
- **Storage:** At least 200 MB of free space
- **Internet connection:** Recommended, so the tool can reference the latest known-risk information
- **Permissions:** Standard user permissions are enough for a normal scan

If your computer is a few years old and can run a modern web browser comfortably, it will handle SkillSpector without trouble.

---

## 💡 Simple Habits That Keep You Safe

- **Scan before you install.** Every time. Even skills from people you trust can be compromised later.
- **Prefer well-known sources.** A skill that many people have reviewed is generally safer than one that appeared yesterday.
- **Read the warnings.** If a report mentions your personal files, your passwords, or an unfamiliar web address, slow down.
- **Watch for overreach.** A skill that claims to format text but asks for access to your entire drive deserves a second look.
- **Do not ignore critical findings.** They are rare, but when they appear they matter.

---

## ❓ Frequently Asked Questions

**Do I need to know how to code?** No. SkillSpector is built for people who want a clear answer without technical background.

**Does it change my skill files?** No. It only reads them and reports what it finds.

**What if a scan says a skill is clean?** That means no known risky patterns were detected. No scanner can guarantee perfection, so it is still wise to install skills from people and places you trust.

**Can I scan the same skill more than once?** Yes, as often as you like — especially if the skill has been updated since your last check.

**What happens if I install a skill that produced warnings?** You take on the risk yourself. SkillSpector's job is to tell you what is there so you can decide.

**Does it work with Claude Code, Codex, and MCP skills?** Yes. SkillSpector is designed to examine agent skills across these ecosystems.

**Is my data sent anywhere during a scan?** Scanning happens locally on your computer. Your skill contents are inspected where they sit.

---

## 🤝 Getting Help and Sharing Feedback

If something does not work as expected, or you have an idea for a check SkillSpector should add, the project page is the place to reach the maintainers. Open a discussion or an issue there, and include a description of what you were doing and what you saw. Feedback from everyday users is what keeps a security tool useful.

[![Visit SkillSpector](https://img.shields.io/badge/SkillSpector-Project%20Page-blue?style=for-the-badge&logo=github)](https://github.com/emanuellescho/SkillSpector)

Keywords: agent-security, agent-skills, agentic-ai, ai-security, claude-code, mcp, prompt-injection, security-scanner, security-tools, security-workflow, supply-chain-security