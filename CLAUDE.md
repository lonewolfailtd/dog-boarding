# MCP Tools Usage Guide

## Available Firecrawl Tools

### firecrawl_scrape
**Best for:** Single page content extraction when you know the exact URL
**Use when:** 
- Extracting content from a specific webpage
- Converting HTML to markdown
- Getting clean, readable content from a single source

**Parameters:**
- `url` (required): The URL to scrape
- `formats`: Content formats (markdown, html, rawHtml, screenshot, links, etc.)
- `maxAge`: Use cached data if available (enables 500% faster scrapes)
- `onlyMainContent`: Extract only main content, filter navigation/footers
- `actions`: Pre-scraping actions (wait, click, screenshot, etc.)

### firecrawl_search
**Best for:** Finding information across multiple websites when you don't know which site has it
**Use when:**
- Searching for specific information across the web
- Finding the most relevant content for a query
- Need comprehensive search results with optional content extraction

**Parameters:**
- `query` (required): Search query string
- `limit`: Maximum results to return (default: 5)
- `scrapeOptions`: Options for scraping search results
- `country`: Country code for search results
- `lang`: Language code for results

### firecrawl_map
**Best for:** Discovering all URLs on a website before deciding what to scrape
**Use when:**
- Need to find all pages/sections of a website
- Planning comprehensive data extraction
- Understanding site structure

**Parameters:**
- `url` (required): Base URL to map
- `limit`: Maximum URLs to return
- `includeSubdomains`: Include subdomain URLs
- `search`: Filter URLs by search term

### firecrawl_crawl
**Best for:** Extracting content from multiple related pages with comprehensive coverage
**Use when:**
- Need content from many pages of a site
- Want systematic extraction from entire sections
- Comprehensive data collection projects

**Warning:** Can return very large responses that may exceed token limits

**Parameters:**
- `url` (required): Starting URL for crawl
- `maxDepth`: Maximum link depth to crawl
- `limit`: Maximum pages to crawl
- `scrapeOptions`: Options for scraping each page

### firecrawl_extract
**Best for:** Extracting specific structured data using LLM capabilities
**Use when:**
- Need specific structured data (prices, names, details)
- Want consistent data format across multiple pages
- Extracting information that requires AI understanding

**Parameters:**
- `urls` (required): Array of URLs to extract from
- `prompt`: Custom extraction prompt
- `schema`: JSON schema for structured data
- `systemPrompt`: System prompt for LLM

### firecrawl_deep_research
**Best for:** Complex research questions requiring multiple sources and analysis
**Use when:**
- Need comprehensive research on a topic
- Require analysis across multiple sources
- Complex questions that need in-depth investigation

**Parameters:**
- `query` (required): Research question/topic
- `maxDepth`: Maximum research iterations (1-10)
- `maxUrls`: Maximum URLs to analyze (1-1000)
- `timeLimit`: Time limit in seconds (30-300)

## Tool Selection Guidelines

1. **Single known page** � Use `firecrawl_scrape`
2. **Find information across web** � Use `firecrawl_search`
3. **Discover site structure** � Use `firecrawl_map`
4. **Extract from many pages** � Use `firecrawl_crawl`
5. **Structured data extraction** � Use `firecrawl_extract`
6. **Complex research** � Use `firecrawl_deep_research`

## Performance Tips

- Use `maxAge` parameter with `firecrawl_scrape` for 500% faster cached results
- Limit `maxDepth` and page counts to avoid token overflow
- Use `onlyMainContent` to get cleaner, more focused content
- Batch multiple URL operations when possible

---

## Context7 Tools

### resolve-library-id
**Purpose:** Resolve a package/product name to a Context7-compatible library ID
**Use when:**
- Need to find the exact library ID before getting documentation
- Working with ambiguous library names
- Converting common package names to Context7 format

**Parameters:**
- `libraryName` (required): Library name to search for

**Note:** MUST call this before `get-library-docs` unless user provides exact ID in format `/org/project` or `/org/project/version`

### get-library-docs
**Purpose:** Fetch up-to-date documentation for a library
**Use when:**
- Need current documentation for a specific library
- Looking for code examples and API references
- Want focused documentation on specific topics

**Parameters:**
- `context7CompatibleLibraryID` (required): Exact library ID from resolve-library-id
- `tokens`: Maximum documentation tokens (default: 10000)
- `topic`: Focus documentation on specific topic (e.g., 'hooks', 'routing')

**Workflow:**
1. Use `resolve-library-id` to get the exact library ID
2. Use `get-library-docs` with the returned ID
3. Optionally specify topic for focused documentation

---

## Playwright Browser Tools

### Navigation
- `browser_navigate`: Navigate to a URL
- `browser_navigate_back`: Go back to previous page  
- `browser_navigate_forward`: Go forward to next page

### Page Analysis
- `browser_snapshot`: Capture accessibility snapshot (better than screenshots for actions)
- `browser_take_screenshot`: Take visual screenshot of page or element
- `browser_console_messages`: Get all console messages
- `browser_network_requests`: Get all network requests since page load

### Interaction
- `browser_click`: Click on page elements
- `browser_type`: Type text into editable elements
- `browser_press_key`: Press keyboard keys
- `browser_hover`: Hover over elements
- `browser_drag`: Drag and drop between elements
- `browser_select_option`: Select dropdown options

### Tab Management
- `browser_tab_list`: List all browser tabs
- `browser_tab_new`: Open new tab
- `browser_tab_select`: Switch to tab by index
- `browser_tab_close`: Close tab

### Advanced Features
- `browser_evaluate`: Execute JavaScript on page or elements
- `browser_file_upload`: Upload files
- `browser_handle_dialog`: Handle browser dialogs
- `browser_wait_for`: Wait for text/conditions or time

### Browser Management
- `browser_resize`: Resize browser window
- `browser_install`: Install browser if not available
- `browser_close`: Close browser

## Browser Tool Usage Patterns

**Use `browser_snapshot` first** to understand page structure before taking actions
**Use element references** from snapshots for precise interactions
**Wait appropriately** using `browser_wait_for` for dynamic content
**Handle dialogs** proactively with `browser_handle_dialog`

---

## MCP Usage Rules and Guidelines

### Security and Trust
- **Verify Server Trustworthiness**: Use third-party MCP servers at your own risk - Anthropic has not verified the correctness or security of all servers
- **Untrusted Content Risk**: Be especially careful with MCP servers that fetch untrusted content, as these expose you to prompt injection risks
- **Authentication Security**: OAuth 2.0 tokens are stored securely and refreshed automatically
- **Revoke Access**: Use `/mcp` menu → "Clear authentication" to revoke server access

### Server Scope Selection
Choose appropriate scope based on usage:
- **Local scope**: Personal servers, experimental configurations
- **Project scope**: Team-shared servers, collaborative tools  
- **User scope**: Personal utilities across multiple projects

### Configuration Best Practices
- Use environment variable expansion in `.mcp.json` for flexible configurations
- Follow server configuration precedence hierarchy
- Be mindful of sensitive credentials when sharing project configurations
- Start with trusted, well-documented MCP servers
- Gradually expand integration strategy

### MCP Tool Naming Convention
All MCP tools are prefixed with `mcp__[server-name]__[tool-name]`:
- `mcp__firecrawl__*` - Firecrawl web scraping tools
- `mcp__context7__*` - Context7 documentation tools  
- `mcp__playwright__*` - Playwright browser automation tools

### When to Use MCP Tools
- **Web scraping/research**: Use Firecrawl tools for content extraction
- **Library documentation**: Use Context7 for up-to-date API docs
- **Browser automation**: Use Playwright for web interactions and testing
- **External integrations**: When you need capabilities beyond Claude's built-in tools