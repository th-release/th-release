<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="cth.release: native apps, network infrastructure, developer tools" src="assets/header-light.svg" width="100%">
</picture>

Open source at [null-variable](https://github.com/null-variable), mostly in Rust, Go, and TypeScript.

## What I can build

- **Backend and APIs**: authentication and permissions, admin features, file uploads, database design and migrations<br><sub>Java, Spring Boot, NestJS, Express, Go</sub>
- **Infrastructure and networking**: reverse proxies, load balancing, TLS, container and server management tools<br><sub>Go, Rust, Docker, Kubernetes, nginx</sub>
- **Desktop apps**: native apps for macOS, Windows, and Linux, including document editors and terminals<br><sub>Rust, Go</sub>
- **Web frontends**: web apps and admin consoles<br><sub>TypeScript, React, Next.js</sub>
- **AI tooling**: MCP servers, AI agent integration, and permission controls<br><sub>Rust, MCP</sub>
- **Audio plugins**: VST3, CLAP, and Audio Unit plugins, and the tools to make them<br><sub>TypeScript, React, C++</sub>
- **Blockchain**: smart contracts, chaincode, app chains, and chain data sync<br><sub>Solidity, Hyperledger Fabric, Cosmos</sub>

## Ready to try

### [Proxelo](https://github.com/null-variable/proxelo) &nbsp; <sub>Go, Rust</sub>

A web server, reverse proxy, and load balancer that speaks nginx's semantics, with an API and a web console.

- Imports an existing nginx or Caddy config and reports how each directive was converted.
- Shows a diff of every change, dry-runs it in the real proxy engine, and rolls it back unless you confirm.
- Applies changes without a reload, and keeps serving when the control plane is down.

### [React2AP](https://github.com/null-variable/React2AP) &nbsp; <sub>TypeScript, C++</sub>

Audio plugins from TypeScript and React. Declare the sound as a chain of blocks, draw the screen in React, and get VST3, CLAP, and Audio Unit plugins.

- Comes with 50+ ready-made blocks, including filters, reverb, oscillators, and a sampler.
- Needs no C++ compiler unless you write your own blocks.
- Starts with `npm create react2ap my-plugin`.

### [spring-boot-base](https://github.com/th-release/spring-boot-base) &nbsp; <sub>Java</sub>

A Spring Boot starter with the parts most backends need already in place.

- Refresh token rotation, account lockout, and optional TOTP.
- Audit logs, masking of sensitive data in logs, and file upload checks.
- Flyway migrations, standard error responses, and Actuator health checks.

## In development

### [vexo-consensus](https://github.com/vexo-network/vexo-consensus) &nbsp; <sub>Go</sub>

A modular consensus framework for building independent Proof-of-Stake networks. Co-developed with [anonymous-utils](https://github.com/anonymous-utils).

- HotStuff-style BFT core with quorum certificates and three-chain finality.
- Slashing, validator management, and light-client verification.
- EVM execution through go-ethereum, plus IBC primitives.

### [go-pui](https://github.com/gosuda/go-pui) &nbsp; <sub>Go</sub>

A GPU-accelerated UI framework for native desktop apps in Go, with no webview. A [GoSuda](https://github.com/gosuda) project with a design based on Zed's GPUI.

- Draws with Metal on macOS, Vulkan on Linux, and Direct3D 12 on Windows.
- Builds views from Go structs, with flexbox and grid layout.
- Needs no cgo or C toolchain to build.

### [null-term](https://github.com/null-variable/null-term) &nbsp; <sub>Rust</sub>

A terminal that renders straight to the GPU, with no WebView or Electron.

- Runs CLI agents such as Claude Code and Codex in panes, and tells you when they need you.
- Has a built-in MCP server, so agents can read panes and run commands under your permission policy.
- Puts SSH and Teleport hosts next to an SFTP and FTP file panel.

### [docs-binder](https://github.com/null-variable/docs-binder) &nbsp; <sub>Rust</sub>

A light document app for macOS, Windows, and Linux. It edits docx, hwpx, and xlsx and opens pdf today, with hwp, pptx, and Markdown on the way.

- Saves only what you changed, so the rest of the file stays as it was.
- Lets AI work on open documents through MCP, with changes you can review first.

---

[Email](mailto:cth.release@gmail.com) &nbsp;·&nbsp; [Instagram](https://www.instagram.com/cth.release) &nbsp;·&nbsp; Discord `cth.release`

![th-release-pet](https://github.com/th-release/th-release/assets/84012697/4fa7e4d6-3531-4d7d-867a-79b5d64cec19)
