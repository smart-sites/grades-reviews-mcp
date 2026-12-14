# Installing the Grades.com Reviews MCP (for AI agents)

The Grades.com Reviews MCP is a hosted, remote MCP server. Do not clone, build or run anything from this repository.

1. Add a remote MCP server named `grades` with the URL `https://mcp.grades.com/mcp` and the Streamable HTTP transport.
2. Sign-in is OAuth 2.1 with PKCE and dynamic client registration. The first call answers `401` with a
   `WWW-Authenticate` header that points to `https://mcp.grades.com/.well-known/oauth-protected-resource`. Open the
   sign-in in the user's browser; the user signs in to Grades.com and chooses which businesses to share.
3. If the client cannot do OAuth, ask the user to create a secret API key in their Grades.com dashboard under
   Reviews MCP & API (https://my.grades.com/connect) and send it as `Authorization: Bearer <key>`. Never write the key
   into a file that is committed to source control.
4. Check the connection by asking which reviews still need a reply.

The user needs a Grades.com account (every plan includes the Reviews MCP; new accounts get a 14-day free trial of Pro).
Tools that only read are marked read-only and tools that change something (posting a reply, sending a review request)
are marked as such: ask the user before running those. A reply is posted only after the user confirms it.

Documentation: https://www.grades.com/product/reviews-mcp
