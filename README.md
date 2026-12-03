# SimpleListen remote MCP plugin

This repository contains the listing and installation files for the hosted MCP server.

SimpleListen turns finished reading material into narrated audio. Send an article, forwarded newsletter, notes, or a completed response from a connected assistant. Listen in the web player or use a personal podcast feed in a compatible player. It preserves the full content by default and supports an OAuth-protected remote MCP connection.

## Connect

Add `https://simplelisten.com/mcp` as a remote Streamable HTTP server. Complete OAuth in a compatible client to use account tools.

Try this prompt after connecting.

> Send this finished research answer to my SimpleListen feed, keeping its detail and original language.

[Setup](https://simplelisten.com/listen-to-chatgpt) · [Privacy](https://simplelisten.com/privacy) · [Product website](https://simplelisten.com/)

## Connect with Kiro

[Add SimpleListen to Kiro](https://kiro.dev/launch/mcp/add?name=simplelisten&config=%7B%22url%22%3A%22https%3A%2F%2Fsimplelisten.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D), then sign in to authorize access.

For support, email [hey@simplelisten.com](mailto:hey@simplelisten.com).

## Gemini CLI

```sh
gemini extensions install https://github.com/CreafexLab/simplelisten-mcp-plugin
```

In Gemini CLI, run `/mcp auth simplelisten` to sign in to your SimpleListen account.
