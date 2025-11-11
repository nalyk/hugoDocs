# Hugo Documentation

Official documentation for [Hugo](https://gohugo.io/) - the world's fastest static site generator.

## About This Repository

This repository contains the complete documentation for Hugo, covering:

- **Installation & Setup**: Getting Hugo running on your system
- **Content Management**: Creating and organizing content
- **Templates**: Building layouts with Hugo's template system
- **Functions**: 200+ template functions for data manipulation
- **Methods**: Object methods for Pages, Site, Resources, and more
- **Deployment**: Hosting on GitHub Pages, Netlify, Vercel, and other platforms
- **CLI Reference**: Complete command-line interface documentation

## Using with AI Assistants via MCP

This documentation is optimized for use with AI assistants through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) via [GitMCP](https://gitmcp.io/).

### Quick Start with GitMCP

GitMCP enables AI assistants like Cursor, Claude Desktop, and others to access this documentation in real-time, eliminating hallucinations and providing up-to-date information.

**MCP Server URL**: `https://gitmcp.io/{owner}/{repo}`

Replace `{owner}` and `{repo}` with your fork's details, or use the official Hugo docs repository.

### Configuration Examples

#### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hugo-docs": {
      "url": "https://gitmcp.io/{owner}/{repo}"
    }
  }
}
```

#### Claude Desktop

Add to Claude Desktop settings (Settings > Developer > Edit Config):

```json
{
  "mcpServers": {
    "hugo-docs": {
      "command": "npx",
      "args": ["mcp-remote", "https://gitmcp.io/{owner}/{repo}"]
    }
  }
}
```

#### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "hugo-docs": {
      "serverUrl": "https://gitmcp.io/{owner}/{repo}"
    }
  }
}
```

#### VSCode (with MCP Extension)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "hugo-docs": {
      "type": "sse",
      "url": "https://gitmcp.io/{owner}/{repo}"
    }
  }
}
```

#### Cline

Add to `~/Library/Application Support/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "hugo-docs": {
      "url": "https://gitmcp.io/{owner}/{repo}",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Available MCP Tools

Once configured, your AI assistant will have access to these tools:

- **`fetch_hugo-docs_documentation`**: Retrieves primary documentation overview
- **`search_hugo-docs_documentation`**: Searches documentation for specific topics
- **`fetch_url_content`**: Retrieves content from documentation links
- **`search_hugo-docs_code`**: Searches repository code for examples

### Usage Examples

After configuration, simply ask your AI assistant:

- "How do I create a custom taxonomy in Hugo?"
- "Show me examples of using the `where` function"
- "What's the template lookup order for single pages?"
- "How do I deploy Hugo to Netlify?"

The AI will automatically fetch relevant documentation using MCP.

## Documentation Structure

```
hugoDocs/
├── llms.txt                      # AI-optimized documentation map (MCP priority file)
├── README.md                     # This file
├── hugo-docs-map.md              # Comprehensive documentation index
├── about/                        # About Hugo (introduction, features, etc.)
├── commands/                     # CLI command reference
├── configuration/                # Site configuration options
├── content-management/           # Creating and organizing content
├── contribute/                   # Contributing to Hugo
├── functions/                    # Template function reference (200+ functions)
│   ├── collections/              # Collection manipulation functions
│   ├── strings/                  # String functions
│   ├── images/                   # Image processing functions
│   ├── math/                     # Mathematical functions
│   └── ...                       # 30+ function categories
├── getting-started/              # Quick start guides
├── host-and-deploy/              # Deployment guides
├── hugo-modules/                 # Hugo Modules documentation
├── hugo-pipes/                   # Asset pipeline documentation
├── installation/                 # Installation instructions
├── methods/                      # Object method reference
│   ├── page/                     # Page methods
│   ├── site/                     # Site methods
│   ├── resource/                 # Resource methods
│   └── ...                       # Additional method categories
├── quick-reference/              # Cheat sheets and glossary
├── render-hooks/                 # Markdown render hooks
├── shortcodes/                   # Shortcode documentation
├── templates/                    # Template system documentation
├── tools/                        # Third-party tools
└── troubleshooting/              # Common issues and solutions
```

## Documentation Files

This repository contains **962 markdown files** organized hierarchically by topic.

### Key Entry Points

- **[llms.txt](llms.txt)**: AI-optimized documentation map for MCP agents
- **[hugo-docs-map.md](hugo-docs-map.md)**: Complete documentation index
- **[Getting Started](getting-started/_index.md)**: New user guides
- **[Functions Reference](functions/_index.md)**: All template functions
- **[Methods Reference](methods/_index.md)**: All object methods
- **[Templates](templates/_index.md)**: Template system documentation

## How GitMCP Works with This Repository

1. **Documentation Discovery**: GitMCP first checks for `llms.txt` (AI-optimized), then falls back to this README
2. **Intelligent Search**: The `search_documentation` tool searches across all 962 markdown files
3. **Code Examples**: The `search_code` tool finds real implementation examples
4. **Link Following**: Referenced URLs are fetched automatically for complete context

## Contributing

To contribute to Hugo documentation:

1. Fork this repository
2. Make your changes
3. Test with your Hugo installation
4. Submit a pull request

See [contribute/documentation.md](contribute/documentation.md) for detailed guidelines.

## Documentation Quality for MCP

This repository is optimized for MCP/AI agent consumption:

- **Structured frontmatter**: Every doc has title, description, and metadata
- **Clear hierarchy**: Logical organization by topic and function
- **Concise content**: Token-efficient explanations
- **Code examples**: Practical usage demonstrations
- **Cross-references**: Links between related topics

## MCP Badge

Show that your Hugo docs are MCP-enabled:

```markdown
[![Hugo Docs MCP](https://img.shields.io/endpoint?url=https://gitmcp.io/badge/{owner}/{repo})](https://gitmcp.io/{owner}/{repo})
```

## License

Hugo documentation is licensed under the Apache License 2.0.

## Links

- **Hugo Website**: https://gohugo.io/
- **Hugo GitHub**: https://github.com/gohugoio/hugo
- **Hugo Discourse**: https://discourse.gohugo.io/
- **GitMCP**: https://gitmcp.io/
- **MCP Specification**: https://modelcontextprotocol.io/

---

**Built with Hugo** • **Optimized for MCP** • **AI-Ready Documentation**
