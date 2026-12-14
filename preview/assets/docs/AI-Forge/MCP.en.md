# MCP

Public guide: [GitHub · MCP](https://github.com/ConGa-AI/AI-Forge/blob/main/docs/en/mcp.md)

![MCP](/assets/ai-forge/mcp.png)

This screen detects MCP servers this key can use on the channel, then writes local tools and channel servers into agent configs. Finish [Connection](/docs/AI-Forge/Connection) first, including a saved service key.

## Buttons

| Button | What it does |
|---|---|
| **Detect again** | Ask the channel for the current list |
| **Apply to agents** | Write enabled items into assistant config files. The **next launch** picks them up |

## Local library

Tagged **Local**. With it on and applied, an assistant can:

| What | Details |
|---|---|
| Search imported documents | Works once the vector database is ready and files exist in [Library](/docs/AI-Forge/Library). Answers cite the document and page or section |
| Read files directly | Turns PDF, Word, PowerPoint, Excel, CSV and circuit-board files in the project into text, **without** storing them. Which formats work depends on the modules in [Data setup](/docs/AI-Forge/Data) |
| Look at images | Describes screenshots, diagrams, charts and photos, and transcribes the text in them |
| Import and tidy up | **When you ask**, the assistant can import files or whole folders into a dataset, or delete one document |

- Ask in plain words, e.g. "read pages 3–5 of spec.pdf" or "import the docs folder into the Product manuals dataset".
- Folder imports take installed formats only; hidden, build-output and dependency folders are skipped.
- Imports run in the background and the assistant reports progress on large batches. Closing the assistant stops an unfinished import; importing again skips files that already finished.
- Files an assistant imported appear in Library after you switch screens once.
- A long PDF can take a few minutes the first time it is read.

## Web pages

Tagged **Local**. Built in and on by default; no download or key needed. With it on, an assistant can read public web pages as text and list a page's links to read further. To keep assistants off outside pages, turn it off and apply.

## Optional local tools: Browser control

On screen: **Browser control**, product line **Browser Use MCP**, badge **Optional**.

1. Click **Download and install** if it says **Not downloaded**.
2. When it says **Downloaded — ready to enable**, turn the switch on.
3. Click **Apply to agents**.
4. Launch the assistant again. It can open a local browser, walk through pages, and read what is on screen.

The trash control is **Remove**: it deletes this tool’s install files only. Node.js 22 or newer may be required.

## Channel services

After the key is verified, servers allowed for this key appear here, tagged **Channel**. Items you cannot use show **Key not allowed**. The list depends on your administrator.
