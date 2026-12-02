# BookStack wiki

Use this workflow when the user names BookStack and asks to find, read, create or update wiki content such as an ADR, runbook or PRD. This workflow is available in Local Files mode and with any tracker.

- Discover the client's `bookstack` MCP tools. The upstream [BookStack MCP server](https://github.com/ttpears/bookstack-mcp) runs with `npx -y bookstack-mcp` and `BOOKSTACK_BASE_URL`. Publishing also requires `BOOKSTACK_ENABLE_WRITE=true` and a token with write access. Keep credentials in the client.
- For lookup, use `search_pages` or `get_pages` and read the selected page with `get_page`. Use the named book or chapter to disambiguate. For long pages, continue by offset when the result is truncated.
- For publication, use the destination the user named. If it is unclear, list books with `get_books` and chapters with `get_chapters` so the user can choose. Use `create_page` with the book ID, optional chapter ID and Markdown. Check for an exact title match in the destination before creating. Edit an identified existing page with `update_page`, preserving its editor format and unrelated content. For HTML pages, read the raw body before editing.
- When publishing from a repo file, include the source path or link. Keep code-linked ADRs in version control. Report the page URL. BookStack publication is separate from the tracker phases and does not change the tracker configuration.
