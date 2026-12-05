# Source Access and Tool Fallback

Start with the owning source. Use tools available in the current client and switch when the access or evidence type calls for it. MCP (Model Context Protocol) servers are optional.

| Needed evidence | Prefer | Fallback |
|---|---|---|
| Repository code, license or release | Local checkout or GitHub connector. Record path and commit or tag where relevant. | GitHub CLI/API or upstream source pages. Check host rate limits and credentials. |
| Library APIs for a specific version | Official versioned docs and source. Context7 can help locate examples for an exact library and version. | Linked source, tagged docs or the package’s shipped reference. |
| Public pages and discovery | Built-in search and canonical page fetch. | An available extract provider such as Exa, Firecrawl or Tavily. Treat snippets and mirrors as discovery or secondary evidence. |
| Visual or scripted page | A browser for rendered screenshots and interaction. | Official demos, a supplied screenshot or an official static representation. Record the mode used. |

Inspect the error to separate page rendering, authentication, network access and provider quota. A provider may share account limits across tools. Try an appropriate independent route for stable failures and record the source, access limit and evidence actually obtained. Check official repositories, release channels or registries before drawing consequential negative conclusions.

Setup references: [GitHub MCP](https://github.com/github/github-mcp-server), [Context7 MCP](https://github.com/upstash/context7).
