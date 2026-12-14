# Animated formation of a VMS deposit of Newfoundland

An interactive 3D page that shows how a volcanogenic massive sulfide (VMS) deposit forms, and which signs a prospector looks for.
The repo also holds **geo-lab**, the Claude Code skill that made the page.

![The stockwork and alteration pipe below the sulfide mound](images/vms-newfoundland.png)

I have always struggled to understand the dynamics of geoscience from static papers.
So I found papers on an area known for VMS deposits, fed them to Claude and asked it to animate them.
It helped a lot.

## The page

Download [vms-newfoundland.html](vms-newfoundland.html), open it in Chrome, Edge or Firefox, and press Play.
It is one file and works offline.

It is a teaching model, not a survey of a real deposit.
The Limits tab says what is simplified, and the [sources](topics/vms-newfoundland/sources.md) are listed with page numbers.

## The skill

You need Git, Node.js 22.12 or newer, and [Claude Code](https://claude.com/claude-code).

```bash
git clone https://github.com/EmilSoltau/Animated-formation-of-a-VMS-deposit-of-Newfoundland.git "$HOME/.claude/skills/geo-lab"
```

Start a new Claude Code session and ask, for example, "animate how a porphyry copper deposit forms".
Claude reads open sources, writes the topic, builds the page, and has the science and the pictures reviewed.
A new topic is a long job that uses many tokens.
Check the result against the sources before you rely on it.

## Licence and credit

Code: [MIT](LICENSE). Topic text: [CC BY 4.0](topics/LICENSE). Coastline: Natural Earth, public domain.
Inspired by Andy McDonald's Carbonate Lab. No code, text or images were copied from it.
