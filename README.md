# MailmanAPI for Gemini CLI

Send postal mail from Gemini CLI: letters, USPS Certified Mail and postcards. You check every page and pay by card. No account.

## Install

```sh
gemini extensions install https://github.com/mailmanapi/gemini-cli-extension
gemini mcp list
```

Look for `mailmanapi` at `https://mailmanapi.com/mcp` (Streamable HTTP).
No key is required for quotes or drafts.

## Optional API key

Set `MAILMANAPI_KEY` in your environment before starting Gemini CLI.
Merge this entry into `~/.gemini/settings.json` to override the extension's connection.
Keep the placeholder as written.

```json
{
  "mcpServers": {
    "mailmanapi": {
      "httpUrl": "https://mailmanapi.com/mcp",
      "headers": {
        "Authorization": "Bearer ${MAILMANAPI_KEY}"
      }
    }
  }
}
```

Restart Gemini CLI. To return to keyless access, remove the `mailmanapi` override and restart.

[Developer documentation](https://mailmanapi.com/developers)

## Uninstall

Remove the optional override if present, then run the uninstall command.

```sh
gemini extensions uninstall mailmanapi
```
