# Bookstore Counter

The `bookstorecounter` MCP server (https://mcp.adelyons.com/bookstorecounter/mcp) reads the user's own Bookstore Counter data, read-only:
Ask about your bookstore: what sold, slow and dead stock, what to reorder, sections, vendors and returns due.
Use its tools (`sales_summary`, `slow_movers`, `find_titles`, `reorder_list`, `sections_summary`, `vendor_summary`, `returns_due`, `set_shelf_talker`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Bookstore Counter app (Settings (the stock card) → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/bookstorecounter.
