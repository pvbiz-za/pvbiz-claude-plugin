# Security policy

## Reporting a vulnerability

Email **security@pvbiz.co.za** with a description, the steps to reproduce it and the impact you
expect. Please do not open a public issue for a security problem.

We acknowledge reports within two business days (South African time) and keep you updated until
the issue is resolved. We do not take legal action against good-faith research that avoids
privacy violations, data destruction and service disruption, and that gives us reasonable time to
fix the issue before disclosure.

## Scope

- This plugin (its manifest, MCP configuration and skill).
- The PVBiz MCP server at `https://mcp.pvbiz.co.za/mcp` and its sign-in flow.

Out of scope: denial-of-service tests, social engineering, and issues in Claude Code or other
third-party software (report those to their vendors).

## How the plugin handles access

- The plugin holds no credentials. Claude Code signs in through PVBiz's own OAuth page in your
  browser, and PVBiz never asks for a password or API key in a chat.
- Every tool is read-only and limited to what the signed-in PVBiz user can see.
- An Organisation Admin can switch AI access off for the whole organisation, see every call in the
  access log, and revoke any connection.
