# asdf-skill-audit-mcp

[asdf](https://asdf-vm.com/) and [mise](https://mise.jdx.dev/) plugin for
[skill-audit](https://github.com/eltociear/skill-audit-mcp), which checks agent skills, plugins and
MCP servers for malicious code before you install them.

```bash
# asdf
asdf plugin add skill-audit-mcp https://github.com/eltociear/asdf-skill-audit-mcp.git
asdf install skill-audit-mcp latest

# mise
mise use --global asdf:eltociear/asdf-skill-audit-mcp@latest
```

Then:

```bash
skill-audit-mcp --github owner/repo   # check a skill before installing it
skill-audit-mcp --installed           # check what is already on this machine
skill-audit-mcp                       # no arguments: run as an MCP server on stdio
```

Needs `bash`, `curl`, `tar`, `git` and Python 3.8 or later.

## License

[CC0](LICENSE)
