# Roblox Luau Forge

A Liquid Glass generator for practical Roblox server-side Luau modules.

## Templates

- **DataStore wrapper** — key validation, retry/backoff logic, safe defaults, UpdateAsync writes, optional player-save helper
- **Remote guard** — RemoteFunction creation, payload validation, size limits, per-player cooldowns, safe error responses
- **Rate limiter** — reusable fixed-window limiter with automatic expired-bucket cleanup

Everything runs client-side and generates plain Luau you can copy or download as a .lua file.

## Demo

GitHub Pages: https://fugitivebreach.github.io/roblox-luau-forge/

## Local use

Open index.html directly or serve the folder:

    python3 -m http.server 8080

Then visit http://localhost:8080.

## License

MIT
