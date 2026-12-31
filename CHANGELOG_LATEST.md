# GraphCraft v0.1.1

## What is new

- Fixed: The text is readable whether Windows uses light or dark mode. Before, headings could be pale on white.
- Fixed: The programs start on a Windows without the Visual C++ runtime. Before, they needed `VCRUNTIME140.dll` and did not start on a fresh Windows.
- Fixed: No black console window beside the app.
- MCP server: works with clients on an older protocol version.
- Changed: the sample graph uses invented people. Graphs you already have stay as they are.

## Downloads (Windows x64)

- `graphcraft-0.1.1-setup.exe`: installer for your user account, no admin rights needed.
- `graphcraft-app.exe`: the desktop window.
- `graphcraft-mcp.exe`: command line and MCP server.
- `SHA256SUMS.txt`: checksums.

The files are not code-signed. If Windows SmartScreen warns, choose More info > Run anyway.
