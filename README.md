# DroneBundle Airspace MCP Server

Can I fly my drone here? A free, remote MCP server that lets Claude, ChatGPT, Gemini, Cursor or any AI assistant check whether a drone can fly at a place. It covers drone zones in the US, the UK, Japan, Taiwan, Australia, New Zealand and 21 European countries, live NOTAMs in over 100 more countries, and fires seen by satellite anywhere in the world.

No account, API key or sign-in. Add the URL to your assistant and ask.

| | |
|---|---|
| **Server URL** | `https://api.dronebundle.com/v1/airspace/mcp` |
| **Transport** | Streamable HTTP (JSON responses, stateless) |
| **Sign-in** | None |
| **Tools** | 1: `check_airspace` |
| **Limit** | 1,000 calls every 5 minutes per address ([contact us](https://dronebundle.com/contact) for more) |
| **Price** | Free |

It gives the same answer as the [free drone airspace map](https://dronebundle.com/drone-airspace-map) and the [Check Airspace API](https://dronebundle.com/docs/api-reference/airspace/check-airspace).

## What you can ask

- Can I fly my drone at the Eiffel Tower?
- Is Central Park in New York a no-fly zone for drones?
- Can I fly near Heathrow next Saturday at 3pm?
- What is the altitude limit for drones at 37.7749, -122.4194?
- Can I fly a drone in Yosemite Valley?
- Can I fly at the Washington Monument tomorrow?

## What it answers

- **Verdict:** clear, caution, authorization needed or no-fly
- **Altitude limit** at the spot, in feet and meters
- **Zones** at the spot with their rules: restricted and prohibited areas, controlled airspace, LAANC grids, TFRs, national parks and local bans
- **Nearby** airports and heliports, with distance and direction
- **A map link** to the spot on the free DroneBundle airspace map

## Add it to your assistant

**Claude:** open [DroneBundle Airspace in Claude's connector directory](https://claude.ai/directory/dronebundle-airspace) and add it. There is nothing to sign in to.

**ChatGPT:** add a custom MCP connector with the server URL and no authentication.

**Claude Code:**

```bash
claude mcp add --transport http dronebundle-airspace https://api.dronebundle.com/v1/airspace/mcp
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/DroneBundle/dronebundle-airspace-mcp
```

**Cursor:** add it to `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "dronebundle-airspace": { "url": "https://api.dronebundle.com/v1/airspace/mcp" }
  }
}
```

**VS Code with GitHub Copilot:** add it to `.mcp.json` in your project folder, or to `~/.copilot/mcp-config.json` for every project.

```json
{
  "mcpServers": {
    "dronebundle-airspace": { "type": "http", "url": "https://api.dronebundle.com/v1/airspace/mcp" }
  }
}
```

**Other clients:** any client that supports remote MCP servers over Streamable HTTP works with the server URL.

## The check_airspace tool

| Argument | Type | Description |
|---|---|---|
| `lat` | number | Latitude in decimal degrees, from -90 to 90 |
| `lng` | number | Longitude in decimal degrees, from -180 to 180 |
| `place` | string | A place name or address, instead of `lat` and `lng` |
| `at` | string | When the flight is planned, from 24 hours ago to 30 days ahead. Without an offset it is local time at the spot; a date alone means noon. Leave it out to check now. |

The result has a short written answer (verdict, altitude limit, zones, what is nearby, map link) and the full answer in `structuredContent`. The tool is marked `readOnlyHint: true`.

```bash
curl -X POST https://api.dronebundle.com/v1/airspace/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_airspace","arguments":{"place":"Eiffel Tower, Paris"}}}'
```

## What is sent

Your assistant sends the place or coordinates, and the time if you give one, to `api.dronebundle.com`. No DroneBundle code runs on your computer.

## Countries

Drone zones from official sources: United States, United Kingdom, Japan, Taiwan, Australia, New Zealand, and 21 European countries.

- **NOTAMs** in over 100 more countries, including Italy, Canada, Brazil, India and South Korea: temporary restricted areas, other drone operations, fireworks, cranes and more. Where only NOTAMs are covered, the answer is never "clear".
- **National parks** in Canada, Italy, Chile, Argentina and South Africa, with each country's rule for flying in them.
- **Airports and heliports** nearby, almost everywhere.
- **Fires** seen by NASA satellites in the last 24 hours, anywhere in the world.

A spot with none of these comes back as not covered, so the assistant can say so.

## Important

This is a planning aid, not a flight authorization. Always check NOTAMs and your national aviation authority before every flight.

## Links

- [Free drone airspace map](https://dronebundle.com/drone-airspace-map)
- [Airspace MCP server docs](https://dronebundle.com/docs/api-reference/airspace/airspace-mcp-server)
- [Check Airspace API](https://dronebundle.com/docs/api-reference/airspace/check-airspace)
- [DroneBundle MCP server](https://github.com/DroneBundle/dronebundle-mcp): connect your assistant to a DroneBundle workspace (jobs, flights, pilots), which includes this check
- [Glama](https://glama.ai/mcp/connectors/com.dronebundle/airspace) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.dronebundle/airspace) (`com.dronebundle/airspace`)
- [Privacy policy](https://dronebundle.com/privacy) · [Support](https://dronebundle.com/support)

This repository documents the hosted server. The server itself runs on [DroneBundle](https://dronebundle.com)'s infrastructure.
