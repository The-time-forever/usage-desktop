# Usage Desktop

Usage Desktop is a Windows desktop app for tracking token usage and estimated costs across AI coding agents. It uses [ccusage](https://github.com/ccusage/ccusage) to read local usage logs and turns the results into charts and reports.

## Download for Windows

The [Windows x64 release](https://github.com/The-time-forever/usage-desktop/releases/tag/ccusage-electron-v1.0.0) includes two options. Both bundle the ccusage command-line tool.

| Download | How to use it |
| --- | --- |
| `ccusage-1.0.0-x64-installer.exe` | Run the installer and open the app from the Start menu. |
| `ccusage-1.0.0-x64-portable.exe` | Run the executable directly. |

## Your first report

1. Open **Dashboard** to see token totals, estimated costs, and recent activity.
2. Open **Reports**, select an agent and date range, enable **Output as JSON**, then click **Generate Report**. Use **Export Output** to save the report.
3. If an agent shows no data, open **Agents**, click **Test Adapter**, and check the [ccusage adapter setup guide](https://ccusage.com/guide/).

## What you can do

- Compare daily, weekly, and monthly usage in charts and see active days in a heatmap.
- Inspect individual sessions or usage blocks and copy the CLI command for a report.
- Check supported agents such as Claude Code, Codex, and OpenCode from the **Agents** page.
- Use the bundled ccusage binary or select your own in **Settings**.

## Source and contributions

The [Electron app documentation](apps/ccusage-electron/README.md) covers development and packaging. See the [contribution guide](CONTRIBUTING.md) for repository conventions.

## License

[MIT](LICENSE). Usage Desktop builds on [ccusage](https://github.com/ccusage/ccusage), the open-source engine that parses and aggregates usage data.
