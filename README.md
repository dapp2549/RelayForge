# RelayForge

RelayForge is a Windows desktop app for working with AI agents on local projects. Choose which folders an agent can use, follow its commands, and review file changes in one place.

**[Download for Windows x64](https://github.com/dapp2549/RelayForge/releases/latest)** · [Install and verify](docs/release-verification.md) · [Upgrade from 0.2.2](docs/release-verification.md#upgrade-from-022-to-030)

On the latest stable release page, open **Assets** and download the Windows x64 `.exe` and `SHA256SUMS.txt`. The **Source code** archives contain this repository's documentation, not the app.

## Your first project

1. **Choose a folder.** Select **Register Project**, pick your project folder, and review its workspace permissions. Start with **Normal Access**.
2. **Give the agent a small task.** Check that your AI client has selected the right workspace. Try asking it to find where a setting is defined and explain how it works before making any changes.
3. **Follow the work.** Open the Task to see the Work Plan and activity. If a question appears beside the workspace, open the Task to answer it. Skipping leaves the question pending.
4. **Review the result.** Compare changes in **Task Review** using Unified or Split view. For a long-running command, check the process status and latest output in **Background Task** logs. Review the visible log for private information before sharing an export.

**Normal Access** asks you to confirm actions covered by the normal policy. **Full Access** skips those prompts for otherwise permitted actions. It uses your Windows account's file and network permissions and can reach outside the workspace. Blocked commands and tool rules still apply.

## Compatibility

| Area | [RelayForge 0.3.0](https://github.com/dapp2549/RelayForge/releases/tag/v0.3.0) |
| --- | --- |
| Desktop | Windows x64 installer. The release notes do not specify a minimum Windows version. |
| Other platforms | No native Windows ARM64, macOS, or Linux installer in this release. |
| Interface | English and Thai. |
| AI clients | RelayForge provides file, search, Git, and process tools through the Model Context Protocol (MCP). The release notes do not list tested clients or versions. |

## Documentation

- [Install, verify, or update RelayForge](docs/release-verification.md)
- [Connect MCP servers](docs/mcp-connections.md)
- [Data and privacy](docs/data-and-privacy.md)
- [Get help or report a bug](SUPPORT.md)
- [Report a security issue](SECURITY.md)
- [All releases and release notes](https://github.com/dapp2549/RelayForge/releases)

This repository hosts user documentation and release downloads. The application source is maintained in a separate private repository.

## Contact

Use [GitHub Issues](https://github.com/dapp2549/RelayForge/issues) for bugs, feature requests, and questions. For private reports, email [dappnutchanon@gmail.com](mailto:dappnutchanon@gmail.com).
