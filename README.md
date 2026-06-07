# Consulting Visual

> A Codex / agent **skill** for premium strategy-consulting visuals.

**Consulting Visual** is a skill for creating premium strategy-consulting visuals: report covers, PPT covers, social covers, executive infographics, methodology diagrams, flowcharts, and matrix-style analysis pages.

It emphasizes typography-led composition, restrained business aesthetics, visual metaphors, clean information hierarchy, and boardroom-ready layouts. Built as a Codex skill — and because `SKILL.md` is a standard agent-skill manifest, it drops into any agent that loads skills.

## Examples

Every visual below is produced by the skill as code-rendered HTML/CSS/SVG — so the text stays pixel-sharp, including Chinese. Six use cases, six business metaphors, all five aspect ratios.

<table>
  <tr>
    <td colspan="2" align="center">
      <img src="examples/03-social-banner.png" width="100%" alt="Social banner — path metaphor"><br>
      <sub><b>Social / X banner</b> &nbsp;·&nbsp; 5:2 &nbsp;·&nbsp; 中 / EN &nbsp;·&nbsp; &ldquo;path&rdquo; metaphor</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="examples/01-ppt-cover.png" width="100%" alt="PPT cover — layered architecture"><br>
      <sub><b>PPT cover</b> &nbsp;·&nbsp; 16:9 &nbsp;·&nbsp; EN &nbsp;·&nbsp; layered architecture</sub>
    </td>
    <td width="50%">
      <img src="examples/05-methodology-funnel.png" width="100%" alt="Methodology — conversion funnel"><br>
      <sub><b>Methodology diagram</b> &nbsp;·&nbsp; 16:9 &nbsp;·&nbsp; EN &nbsp;·&nbsp; conversion funnel</sub>
    </td>
  </tr>
  <tr>
    <td>
      <img src="examples/02-report-cover.png" width="100%" alt="Report cover — staircase ascent"><br>
      <sub><b>Business report cover</b> &nbsp;·&nbsp; 3:4 &nbsp;·&nbsp; 中文 &nbsp;·&nbsp; staircase ascent</sub>
    </td>
    <td>
      <img src="examples/04-infographic-flywheel.png" width="100%" alt="Infographic — growth flywheel"><br>
      <sub><b>Consulting infographic</b> &nbsp;·&nbsp; 4:5 &nbsp;·&nbsp; 中文 &nbsp;·&nbsp; growth flywheel</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="examples/06-matrix-analysis.png" width="62%" alt="Matrix — 2x2 prioritization"><br>
      <sub><b>Analysis page</b> &nbsp;·&nbsp; 1:1 &nbsp;·&nbsp; 中文 &nbsp;·&nbsp; 2×2 prioritization matrix</sub>
    </td>
  </tr>
</table>

## What It Does

- Turns a theme into a structured consulting-style visual direction.
- Separates cover logic from infographic and analysis-page logic.
- Extracts a compact title system for long themes.
- Rebuilds the main title as part of the visual structure.
- Chooses a single business metaphor such as a path, matrix, funnel, flywheel, threshold, window, or architecture.
- Keeps layouts clean, restrained, and commercially legible.

## Install

Clone the repo and copy it into your Codex skills directory as `consulting-visual`:

```bash
git clone https://github.com/richaizhen/consulting-visual-skill.git
mkdir -p ~/.agents/skills
cp -R consulting-visual-skill ~/.agents/skills/consulting-visual
```

Restart Codex or open a new thread if the skill does not appear immediately.

## Usage

Invoke it explicitly:

```text
$consulting-visual PPT cover: AI-native operating model, 16:9, English
```

Chinese example:

```text
$consulting-visual PPT封面：AI原生组织，16:9，中文
```

Infographic example:

```text
$consulting-visual 咨询信息图：SaaS客户留存体系，4:5，中文
```

You can also use natural language. The agent can invoke the skill implicitly when your request matches its description.

## Input Fields

- Theme or main title
- Optional subtitle
- Aspect ratio: `5:2`, `16:9`, `4:5`, `3:4`, or `1:1`
- Language: Chinese, English, or mixed
- Use case: cover, PPT cover, business report cover, portfolio cover, social cover, infographic, consulting analysis page, methodology diagram, flowchart, or matrix
- Optional industry, audience, usage context, mood, or banned elements

## Author

**Richard Zhen**

- ConeLab — <https://conelab.ai/>
- GitHub — <https://github.com/richaizhen>
- X — <https://x.com/richaizhen>

## License

[MIT](LICENSE) © 2026 Richard Zhen
