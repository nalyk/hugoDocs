# Hugo Documentation Map

Complete hierarchical index of Hugo documentation. This map provides AI agents and developers with a comprehensive overview of all available documentation.

**Total Documentation Files**: 962 markdown files
**Last Updated**: 2025-11-11
**Organization**: Hierarchical by topic and function

---

## Table of Contents

1. [About Hugo](#about-hugo)
2. [Getting Started](#getting-started)
3. [Installation](#installation)
4. [Content Management](#content-management)
5. [Templates](#templates)
6. [Functions Reference](#functions-reference)
7. [Methods Reference](#methods-reference)
8. [Configuration](#configuration)
9. [CLI Commands](#cli-commands)
10. [Hugo Modules](#hugo-modules)
11. [Hugo Pipes](#hugo-pipes)
12. [Shortcodes](#shortcodes)
13. [Render Hooks](#render-hooks)
14. [Deployment](#deployment)
15. [Quick Reference](#quick-reference)
16. [Contributing](#contributing)
17. [Troubleshooting](#troubleshooting)
18. [Showcase](#showcase)
19. [Tools](#tools)
20. [News](#news)

---

## About Hugo

**Location**: `about/`

Core information about Hugo's purpose, features, and architecture.

- `introduction.md` - What Hugo is and why use it
- `features.md` - Key features and capabilities
- `benefits.md` - Advantages of using Hugo
- `security.md` - Security model and best practices
- `license.md` - Hugo licensing information

---

## Getting Started

**Location**: `getting-started/`

New user guides and quick start tutorials.

- `_index.md` - Getting started overview
- `quick-start.md` - Build your first site in minutes
- `directory-structure.md` - Understanding Hugo's project layout
- `configuration.md` - Basic configuration
- `usage.md` - Using Hugo commands
- `external-learning-resources/` - Tutorials, courses, and community resources

---

## Installation

**Location**: `installation/`

Platform-specific installation instructions.

- `_index.md` - Installation overview
- Platform-specific guides for Linux, macOS, Windows
- Docker installation
- Package manager installation (Homebrew, Chocolatey, apt, etc.)
- Building from source

---

## Content Management

**Location**: `content-management/`

Creating, organizing, and managing content.

### Core Content Topics

- `_index.md` - Content management overview
- `archetypes.md` - Content templates and scaffolding
- `front-matter.md` - Metadata for content files
- `page-bundles.md` - Organizing resources with content
- `page-resources.md` - Working with page-specific resources
- `sections.md` - Content organization into sections
- `taxonomies.md` - Categories, tags, and custom taxonomies
- `menus.md` - Navigation and menu systems
- `urls.md` - URL configuration and management

### Advanced Content Features

- `multilingual.md` - Multi-language site support
- `related-content.md` - Related posts and content
- `summaries.md` - Content summaries and excerpts
- `formats.md` - Content format support (Markdown, HTML, AsciiDoc, etc.)
- `content-adapters.md` - Custom content format adapters
- `build-options.md` - Content build configuration
- `comments.md` - Comment system integration
- `diagrams.md` - Diagram rendering (Mermaid, PlantUML, etc.)
- `mathematics.md` - Math notation rendering (KaTeX, MathJax)
- `syntax-highlighting.md` - Code syntax highlighting
- `markdown-attributes.md` - Custom Markdown attributes
- `data-sources.md` - External data integration
- `shortcodes.md` - Using shortcodes in content

### Subdirectories

- `image-processing/` - Image manipulation and optimization
- `organization/` - Content organization strategies

---

## Templates

**Location**: `templates/`

Hugo's template system and layout creation.

### Template Fundamentals

- `_index.md` - Template system overview
- `introduction.md` - Template basics
- `lookup-order.md` - How Hugo finds templates
- `base.md` - Base templates and blocks
- `lists.md` - List page templates
- `single-page-templates.md` - Single content page templates
- `homepage.md` - Homepage template
- `section-templates.md` - Section templates
- `taxonomy-templates.md` - Taxonomy and term templates
- `partials.md` - Reusable template components
- `404.md` - Custom 404 error page

### Advanced Templates

- `data-templates.md` - Using data in templates
- `output-formats.md` - JSON, AMP, RSS, and custom formats
- `custom-output-formats.md` - Creating custom output formats
- `pagination.md` - Paginating list pages
- `menu-templates.md` - Menu navigation templates
- `sitemap-template.md` - XML sitemap generation
- `robots-txt.md` - robots.txt generation
- `rss.md` - RSS feed templates
- `embedded.md` - Embedded templates (Twitter, YouTube, etc.)
- `alternatives.md` - Template alternatives and conditions

---

## Functions Reference

**Location**: `functions/`

All 200+ Hugo template functions organized by category.

### Function Categories

#### `cast/` - Type Conversion
Convert between data types (string, int, float, etc.)

#### `collections/` - Collection Manipulation
- Dictionary creation and manipulation
- Slice operations
- Filtering with `where`
- Grouping with `group`
- Sorting and ordering
- Union, intersect, complement operations

#### `compare/` - Comparison Operations
- Equality and inequality
- Conditional logic
- Default values

#### `crypto/` - Cryptographic Functions
- Hashing (MD5, SHA1, SHA256, HMAC)
- Encryption utilities

#### `css/` - CSS Processing
- SCSS/SASS compilation
- PostCSS integration
- CSS minification

#### `data/` - Data Handling
- Data file parsing (JSON, YAML, TOML, CSV, XML)
- Remote data fetching

#### `debug/` - Debugging Tools
- Variable dumping
- Timer and profiling
- Warning and error logging

#### `diagrams/` - Diagram Generation
- Mermaid diagrams
- PlantUML diagrams
- Graphviz support

#### `encoding/` - Encoding/Decoding
- Base64 encoding/decoding
- JSON marshaling/unmarshaling
- URL encoding

#### `fmt/` - Formatting
- String formatting
- Printf-style formatting
- Number formatting

#### `global/` - Global Functions
- Site-wide functions
- Hugo environment info

#### `go-template/` - Go Template Functions
- Native Go template functions
- Template execution control

#### `hash/` - Hashing Functions
- File hashing
- String hashing
- FNV, MD5, SHA variants

#### `hugo/` - Hugo Information
- Version information
- Environment detection
- Build information
- Generator meta tags

#### `images/` - Image Processing
- Resize, fit, fill operations
- Cropping and filtering
- Format conversion
- Exif data extraction
- Image color manipulation
- Overlay and watermarking

#### `inflect/` - String Inflection
- Pluralization/singularization
- Humanization
- Title case conversion

#### `js/` - JavaScript Processing
- JavaScript bundling
- Minification
- Tree shaking
- Source maps

#### `lang/` - Internationalization
- Translation functions
- Language utilities
- Locale formatting

#### `math/` - Mathematical Operations
- Arithmetic operations
- Min, max, modulo
- Rounding and ceiling
- Random numbers
- Logarithms and powers

#### `openapi3/` - OpenAPI Support
- OpenAPI 3.0 specification parsing
- API documentation generation

#### `os/` - Operating System
- Environment variables
- File system operations
- File reading
- Directory listing

#### `partials/` - Partial Templates
- Include partials
- Cached partials
- Return values from partials

#### `path/` - Path Manipulation
- Path joining and splitting
- Base and directory names
- Extension handling
- Path cleaning

#### `reflect/` - Reflection
- Type checking
- Value inspection
- Kind determination

#### `resources/` - Resource Pipeline
- Asset processing
- Resource fingerprinting
- Minification
- Bundling and concatenation
- PostCSS, Babel, ToCSS
- Resource copying and getting

#### `safe/` - Safe String Output
- HTML safety
- CSS safety
- JavaScript safety
- URL safety

#### `strings/` - String Manipulation
- Case conversion (upper, lower, title)
- Trimming and padding
- Substring operations
- Replacement and substitution
- Regular expressions
- String splitting and joining
- Contains, prefix, suffix checking
- Repeat and counting

#### `templates/` - Template Functions
- Template existence checking
- Defer template execution

#### `time/` - Date and Time
- Time formatting and parsing
- Duration calculations
- Time zones
- Now, Unix time
- Date arithmetic

#### `transform/` - Content Transformation
- Markdown to HTML
- Syntax highlighting
- HTML manipulation
- XML/JSON transformation
- Emojify text
- Plainify (strip HTML)
- Markdownify/RenderString

#### `urls/` - URL Handling
- URL construction
- Absolute/relative URLs
- Ref and RelRef (cross-references)
- URL parsing
- Query parameters
- Anchor generation

---

## Methods Reference

**Location**: `methods/`

Object methods available on Hugo's data types.

### Method Categories

#### `page/` - Page Methods
Methods available on Page objects (100+ methods):
- Content access (`.Content`, `.Summary`, `.Plain`)
- Metadata (`.Title`, `.Description`, `.Date`, `.Params`)
- Page relationships (`.Parent`, `.Ancestors`, `.Siblings`)
- Taxonomy (`.GetTerms`, `.Param`)
- Resources (`.Resources`, `.Resources.ByType`)
- Rendering (`.Render`, `.RenderString`)
- Translations (`.Translations`, `.TranslationKey`)
- File info (`.File`, `.Path`, `.Permalink`)
- Sections and types (`.Section`, `.Type`, `.Kind`)
- Pagination (`.Paginate`, `.Paginator`)
- Output formats (`.OutputFormats`, `.AlternativeOutputFormats`)

#### `site/` - Site Methods
Methods available on Site object:
- Global site config (`.Title`, `.BaseURL`, `.Params`)
- Content collections (`.Pages`, `.RegularPages`, `.Sections`)
- Taxonomies (`.Taxonomies`)
- Menus (`.Menus`)
- Languages (`.Languages`, `.Language`)
- Data (`.Data`)
- Build info (`.LastChange`, `.BuildDrafts`)
- Home page (`.Home`)
- Site parameters (`.Params`)

#### `pages/` - Pages Methods
Methods for collections of pages:
- Filtering (`.ByTitle`, `.ByDate`, `.ByPublishDate`)
- Grouping (`.GroupBy`, `.GroupByDate`, `.GroupByParam`)
- Limiting (`.Limit`)
- Reversing (`.Reverse`)
- Shuffling (`.Shuffle`)
- Related content (`.Related`)

#### `resource/` - Resource Methods
Methods for resource objects (images, files, etc.):
- Resource info (`.Name`, `.Title`, `.Permalink`)
- Content (`.Content`, `.MediaType`)
- Resource transformation (`.Resize`, `.Fit`, `.Fill`)
- Fingerprinting (`.Fingerprint`)
- Minification (`.Minify`)
- Parameters (`.Params`)

#### `taxonomy/` - Taxonomy Methods
Methods for working with taxonomies:
- Term access (`.Get`)
- Counting (`.Count`)
- Ordering (`.Alphabetical`, `.ByCount`)
- Taxonomy pages (`.Pages`)

#### `menu-entry/` - Menu Entry Methods
Methods available on menu items:
- Menu properties (`.Name`, `.URL`, `.Weight`)
- Hierarchy (`.Parent`, `.Children`, `.HasChildren`)
- Active state (`.IsMenuCurrent`, `.HasMenuCurrent`)
- Page references (`.Page`)

#### `menu/` - Menu Methods
Methods for menu collections:
- Menu traversal
- Active menu detection

#### `pager/` - Pager Methods
Methods for pagination:
- Page numbers (`.PageNumber`, `.TotalPages`)
- Navigation (`.First`, `.Last`, `.Next`, `.Prev`)
- Page lists (`.Pagers`)
- Numbering (`.PageSize`, `.TotalNumberOfElements`)

#### `time/` - Time Methods
Methods for time objects:
- Formatting (`.Format`, `.UTC`)
- Comparison (`.After`, `.Before`, `.Equal`)
- Arithmetic (`.Add`, `.Sub`)
- Components (`.Year`, `.Month`, `.Day`, `.Hour`, etc.)
- Unix time (`.Unix`)

#### `duration/` - Duration Methods
Methods for duration objects:
- Time span representation
- Duration arithmetic
- Formatting

#### `shortcode/` - Shortcode Methods
Methods available in shortcodes:
- Parameters (`.Get`, `.Params`)
- Content (`.Inner`)
- Position (`.Position`, `.Page`)
- Naming (`.Name`)

---

## Configuration

**Location**: `configuration/`

Site configuration and settings.

- `_index.md` - Configuration overview
- Core configuration (Hugo.toml, Hugo.yaml, Hugo.json)
- Module configuration
- Menu configuration
- Output formats configuration
- Taxonomy configuration
- Media types
- Privacy settings
- Security settings
- Markup configuration (Markdown, Goldmark, etc.)
- Server configuration
- Build configuration
- Caching configuration

---

## CLI Commands

**Location**: `commands/`

Complete command-line interface reference.

### Core Commands

- `hugo.md` - Build your site
- `hugo_server.md` - Run development server with live reload
- `hugo_new.md` - Create new content, sites, and themes
- `hugo_deploy.md` - Deploy your site
- `hugo_mod.md` - Module management
- `hugo_config.md` - Print site configuration
- `hugo_env.md` - Print Hugo version and environment info
- `hugo_gen.md` - Generate documentation and utilities
- `hugo_list.md` - List content
- `hugo_convert.md` - Convert content formats

### Additional Commands

- `hugo_benchmark.md` - Benchmark build performance
- `hugo_completion.md` - Generate shell completion scripts
- `hugo_import.md` - Import from other systems
- `hugo_version.md` - Print version information

---

## Hugo Modules

**Location**: `hugo-modules/`

Hugo Modules for sharing content, themes, and components.

- `_index.md` - Modules overview
- Module configuration
- Theme components as modules
- Module imports and dependencies
- Private modules
- Module workspaces
- Vendoring modules

---

## Hugo Pipes

**Location**: `hugo-pipes/`

Asset processing pipeline.

- `_index.md` - Hugo Pipes overview
- SCSS/SASS processing
- PostCSS integration
- JavaScript bundling (ESBuild)
- Babel integration
- Fingerprinting and SRI
- Minification
- Resource concatenation
- Image processing integration

---

## Shortcodes

**Location**: `shortcodes/`

Built-in and custom shortcodes.

### Built-in Shortcodes

- `_index.md` - Shortcodes overview
- `figure.md` - Images with captions
- `gist.md` - GitHub Gists
- `highlight.md` - Syntax highlighting
- `instagram.md` - Instagram embeds
- `param.md` - Access page parameters
- `ref-relref.md` - Cross-references
- `twitter.md` - Twitter embeds
- `vimeo.md` - Vimeo embeds
- `youtube.md` - YouTube embeds

### Creating Shortcodes

- Custom shortcode development
- Shortcode parameters
- Inner content handling
- Positional vs. named parameters

---

## Render Hooks

**Location**: `render-hooks/`

Customize Markdown rendering.

- `_index.md` - Render hooks overview
- Link render hooks
- Image render hooks
- Heading render hooks
- Code block render hooks
- Custom render hook development

---

## Deployment

**Location**: `host-and-deploy/`

Hosting and deployment guides.

### Deployment Platforms

- `_index.md` - Deployment overview
- `host-on-github-pages.md` - GitHub Pages deployment
- `host-on-netlify.md` - Netlify deployment
- `host-on-vercel.md` - Vercel deployment
- `host-on-cloudflare.md` - Cloudflare Pages deployment
- `host-on-aws-amplify.md` - AWS Amplify deployment
- `host-on-render.md` - Render deployment

### Additional Platforms

- AWS (S3, CloudFront)
- Azure Static Web Apps
- DigitalOcean
- Firebase
- GitLab Pages
- Scaleway
- And many more...

---

## Quick Reference

**Location**: `quick-reference/`

Cheat sheets and quick lookups.

- `_index.md` - Quick reference overview
- `glossary/` - Hugo terminology and definitions
- Variables reference
- Function quick lookup
- Method quick lookup
- Template syntax reference

---

## Contributing

**Location**: `contribute/`

How to contribute to Hugo.

- `_index.md` - Contributing overview
- `development.md` - Setting up development environment
- `documentation.md` - Contributing to Hugo docs
- `code-of-conduct.md` - Community guidelines
- `bug-reports.md` - Reporting bugs
- `feature-requests.md` - Requesting features
- Testing guidelines
- Pull request process

---

## Troubleshooting

**Location**: `troubleshooting/`

Common issues and solutions.

- `_index.md` - Troubleshooting overview
- `audit/` - Site auditing tools
- Common build errors
- Template debugging
- Content issues
- Deployment problems
- Performance optimization
- FAQ

---

## Showcase

**Location**: `showcase/`

Real-world Hugo sites and examples.

- `_index.md` - Showcase overview
- Corporate and business sites
- Documentation sites
- Blogs and personal sites
- Portfolio sites
- Government and nonprofit sites
- E-commerce sites

---

## Tools

**Location**: `tools/`

Third-party Hugo tools and integrations.

- `_index.md` - Tools overview
- Editor plugins (VS Code, Sublime, Vim, etc.)
- Deployment tools
- Migration tools
- Search integrations
- Analytics integrations
- CMS integrations (Netlify CMS, Forestry, etc.)
- Form handling services

---

## News

**Location**: `news/`

Hugo release notes and updates.

- `_index.md` - News overview
- Release announcements
- Breaking changes
- Migration guides
- What's new in each version

---

## Common Shared Content

**Location**: `_common/`

Reusable content snippets and shared documentation.

- Installation instructions (shared across pages)
- Common configuration examples
- Frequently referenced patterns
- Shared method documentation
- Shared function documentation

---

## Documentation Quality Indicators

### MCP Optimization

- ✅ **llms.txt present**: AI-optimized documentation map
- ✅ **README.md**: Human and MCP-friendly entry point
- ✅ **Structured frontmatter**: Every doc has metadata
- ✅ **Clear hierarchy**: Logical topic organization
- ✅ **Cross-references**: Internal linking between topics
- ✅ **Code examples**: Practical demonstrations
- ✅ **Consistent formatting**: Standardized structure

### Coverage

- **Total Files**: 962 markdown files
- **Function Documentation**: 200+ functions across 30+ categories
- **Method Documentation**: 100+ methods across 11 object types
- **Deployment Guides**: 15+ platform-specific guides
- **CLI Reference**: Complete command documentation
- **Template System**: Comprehensive template documentation

---

## Navigation Tips for AI Agents

1. **Start with llms.txt**: Provides curated overview of key topics
2. **Use search tools**: Leverage MCP's `search_documentation` for specific queries
3. **Follow hierarchies**: Documentation is organized topic → category → specific docs
4. **Check cross-references**: Related topics are linked throughout
5. **Consult this map**: Use as comprehensive reference when exploring

---

## File Naming Conventions

- `_index.md` - Section index/overview pages
- CamelCase for function/method names (e.g., `HasPrefix.md`)
- Lowercase with hyphens for topics (e.g., `page-bundles.md`)
- Descriptive names reflecting content purpose

---

## Related Resources

- **Hugo Website**: https://gohugo.io/
- **Hugo GitHub**: https://github.com/gohugoio/hugo
- **Hugo Discourse**: https://discourse.gohugo.io/
- **Hugo Documentation**: This repository

---

**Last Updated**: 2025-11-11
**Documentation Version**: Latest
**Format**: Markdown with frontmatter
**MCP Status**: Optimized and ready
