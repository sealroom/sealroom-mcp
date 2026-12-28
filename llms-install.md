# Installing the Sealroom MCP server

Sealroom is a hosted remote MCP server. There is nothing to clone, build or run.

1. The user needs a Sealroom team on the Business plan or higher.
2. Add the server by URL:

   ```json
   {
     "mcpServers": {
       "sealroom": { "url": "https://mcp.sealroom.com/mcp" }
     }
   }
   ```

3. On first use the client opens a browser to sign in to Sealroom with OAuth.
   Clients without OAuth can send an API key as an `Authorization: Bearer sr_...` header.
4. Verify by calling `me_get`. It returns the team, role and scopes.

Docs: https://sealroom.com/docs/developer/mcp
