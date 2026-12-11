# Bookstore Counter: Gemini CLI extension

Ask about your bookstore: what sold, slow and dead stock, what to reorder, sections, vendors and returns due.

Ask Gemini CLI about your own [Bookstore Counter](https://mcp.adelyons.com/bookstorecounter) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/bookstore-counter
```

## Connect

1. In the Bookstore Counter app, open **Settings (the stock card) → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth bookstorecounter`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `sales_summary`, `slow_movers`, `find_titles`, `reorder_list`, `sections_summary`, `vendor_summary`, `returns_due`, `set_shelf_talker`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/bookstorecounter/mcp`.
Step-by-step setup: https://mcp.adelyons.com/bookstorecounter#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
