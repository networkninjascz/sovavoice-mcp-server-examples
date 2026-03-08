# SovaVoice MCP Server — Usage Guide

Connect the SovaVoice Speech-to-Text service to Claude, Cursor, or any MCP-compatible AI assistant. Once configured, you can transcribe audio by simply asking your AI assistant — no code required.

**Prerequisites:** An API key — see the [Getting Started guide](../sovavoice-auth-examples) to create one.

---

## Step 1 — Configure your AI client

Pick your client and add the SovaVoice MCP server to its config.

### Claude Desktop

Edit `claude_desktop_config.json`:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "sovavoice-stt": {
      "type": "http",
      "url": "https://mcp.sovavoice.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Cursor

Edit `.cursor/mcp.json` in your project root (or globally in `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "sovavoice-stt": {
      "type": "http",
      "url": "https://mcp.sovavoice.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

> Replace `YOUR_API_KEY` with your actual API key (`stt_live_...`).

Restart your client after saving the config.

---

## Step 2 — Verify the connection

Ask your AI assistant:

> *"Can you check what SovaVoice transcription tools are available?"*

You should see a list of available tools. If not, double-check your API key and URL.

---

## Step 3 — Transcribe audio

Just ask your assistant naturally. Examples:

> *"Transcribe this file: /Users/me/recordings/meeting.mp3"*

> *"Please transcribe the audio at https://example.com/podcast.mp3"*

> *"Transcribe meeting.mp3 and give me word-level timestamps."*

> *"Transcribe interview.wav and format the output as an SRT subtitle file."*

The assistant handles the upload, polling, and result formatting automatically.

---

## Available tools

The MCP server exposes the following tools (used automatically by your AI assistant):

| Tool | Description |
|------|-------------|
| `create_upload_session` | Prepare an upload slot for a local audio file |
| `wait_for_upload` | Wait until the uploaded file is queued for processing |
| `transcribe_url` | Submit a public URL directly (no upload needed) |
| `wait_for_result` | Poll until transcription is complete |
| `get_job_status` | Check the current status of a job |
| `get_transcription_result` | Fetch the full result for a completed job |
| `cancel_job` | Cancel a pending or processing job |

You don't need to call these tools directly — just describe what you want.

---

## Workflows

### Local file

The assistant will:
1. Call `create_upload_session` — get upload instructions
2. Upload the file via the provided curl command
3. Call `wait_for_upload` — wait for the job to be created
4. Call `wait_for_result` — wait for transcription to finish
5. Return the text to you

### URL

The assistant will:
1. Call `transcribe_url` with the URL
2. Call `wait_for_result`
3. Return the text to you

---

## Authentication

Your API key is sent as `Authorization: Bearer YOUR_API_KEY` with every request to the MCP server. The MCP server authenticates with the STT backend on your behalf.

You can also use a JWT access token (from the [auth service](../sovavoice-auth-examples)) instead of a direct API key — useful for OAuth-based integrations.

---

## Config file references

Ready-to-use config snippets are in the [`configs/`](configs/) folder:

| File | For |
|------|-----|
| `configs/claude_desktop_config.json` | Claude Desktop |
| `configs/cursor_mcp.json` | Cursor IDE |
