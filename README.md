# Live Theme Preview

A local tool for solo developers who build websites with a coding assistant. Try a new look on the site you are building. Keep the look you choose as the shared theme for the site.

## First version

Start with a React site that uses Material UI. The panel offers two starting looks and plain-language controls for color, font, and corner rounding. The developer can try the choices on their own pages as the site runs.

Material UI requires its theme provider to sit above the components it styles. Use that connection to preview changes while the site runs. [Material UI theming](https://mui.com/material-ui/customization/theming/#theme-provider)

Use a copyable setup prompt to connect the panel to a supported site. This step is our design. The supplier does not make it mandatory.

The reference site will have a home page and a working booking form with sample data. It will use real Material UI components. The planned demo runs locally and adds no paid service. The coding assistant uses the developer’s existing access. The project owner approves new spending and public sharing.

## Project stages

### 1. Prove live changes on a real page · Small

- [ ] Connect one corner-rounding slider to the shared theme in the reference site.
- [ ] Verify that buttons and fields update on both pages without a page refresh. Check that the form retains the text already entered.

### 2. Help a developer choose a look · Medium

- [ ] Add two coordinated starting looks and controls for color, font, and corner rounding.
- [ ] Let the developer switch between the current look and a draft. Verify that the same draft stays active across both pages.
- [ ] Discard a draft and verify that the saved theme returns. Check that the production build excludes the preview panel.
- [ ] Check the buttons and form at desktop and phone widths. Verify keyboard access and text contrast.

### 3. Save the choice through a coding assistant · Medium

- [ ] Give Codex or Claude Code the setup prompt from a clean copy of the reference site, before the panel is installed.
- [ ] Verify that the prompt finds the shared Material UI theme and connects the local preview. Check that it identifies unsupported setups.
- [ ] Export the exact values the developer chose and a short instruction to update the shared theme.
- [ ] Ask the coding assistant to apply the draft. Reload both pages and confirm that they use the saved look. Record any individual styles that still take precedence.
- [ ] Time from submitting the prompt to seeing the first change on a supported, already-running site. The proposed target is under one minute.

### 4. Make the setup reusable · Larger

- [ ] Test the same setup on a second Material UI project. Record any setup changes it needs.
- [ ] Package the setup as an installable skill after it works reliably. A skill gives the coding tool reusable instructions for connecting the panel. [Codex skills](https://learn.chatgpt.com/docs/build-skills) · [Claude Code skills](https://code.claude.com/docs/en/skills)

Stage 3 is the portfolio milestone. It proves the journey from a live preview to a saved theme on two pages. Stage 4 tests whether other developers can repeat that result.

## Benchmarks and risk

Tweakcn is the product reference for previewing theme changes on a running site. Compare the new workflow with asking a coding assistant to restyle the same Material UI site. Measure setup time and the time to compare two looks and keep one. [Tweakcn live preview](https://tweakcn.com/editor/theme?p=custom) · [MUI theme builders](https://mui.com/material-ui/customization/theming/#theme-builder)

Individual component styles can take precedence over the shared theme. The first browser check should show which controls respond to a shared change. The save check should identify exceptions in the pages tested. [Material UI style precedence](https://mui.com/material-ui/customization/theme-components/#specificity)

## Delivery record

- **Delivery owner** — Codex owns setup, integration, and verification of the demo. The project owner approves changes to scope.
- **Current stage** — Project plan reviewed. Implementation starts at stage 1.
- **Evidence to collect** — Record the visible change in the running site and the saved result after reload. Keep the setup timing and any style exceptions here.
- **Next action** — Create the reference site and test the rounding change on its two pages.
