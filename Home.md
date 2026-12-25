# Wiistero documentation

Wiistero is a C++17 networking library that lets games find each other and exchange messages peer-to-peer, using the
[Trystero](https://github.com/dmotz/trystero) 0.27.0 wire protocol. A game built with Wiistero can join the same room as a browser
page running Trystero, or as the same game on another platform.

### Why does this exist?

In November of 2026, I was developing a game on Phaser, and was using Trystero. Initially the scope of the game was just web, but it quickly grew to the point I wanted to publish to more hardware. I developed Wiistero as a native-code alternative to Trystero for non-JavaScript games. This allowed me to port my game (through tedious rewrites) to homebrew consoles like the 3DS and Wii, while maintaining compatibility with the existing Phaser version of my game. Wiistero was built with this interoperability and a minimal footprint in mind.

Often times, indie developers are unable to afford the excessive costs of maintaining authoritative servers for multiplayer functionality, or simply want to develop a game with multiplayer that outlasts them as a developer. In the past, using peer-to-peer multiplayer has been mostly restricted to those using JavaScript-powered game engines, and porting multiplayer functionality to devices without JavaScript support becomes impossible.

Wiistero solves this by making serverless multiplayer widely available for native games; implementing WebRTC-backed P2P. Games powered by P2P can outlast their developers, relying on free and public infrastructure (like STUN/TURN servers) to function almost indefinitely. At the same time, the lack of server infrastructure for games can heavily reduce costs for developers of including multiplayer functionality, in some cases, to zero.

## Getting started

1. [Installation](Getting-Started-Installation): pre-built packs, building from source, local builds
2. [Quick start](Getting-Started-Quick-Start): connect two programs in about 30 lines
3. [Build your first game](Getting-Started-First-Game): a step-by-step tutorial that ends with a shared multiplayer arena
4. [Examples](Getting-Started-Examples): the example programs and short recipes (lobbies, file transfer, request/response)
5. [Building Wiistero from source](Getting-Started-Building-From-Source): presets, options, running the tests

## Guides

* [Concepts](Guides-Concepts): clients, rooms, peers, users, actions, signaling and the `update()` loop
* [Actions and messaging](Guides-Actions): payloads, targeting, metadata, large transfers, request/response
* [Signaling strategies](Guides-Signaling): Nostr, MQTT, ws-relay, Supabase, Torrent, Firebase and custom backends
* [Identity and security](Guides-Security): user identities, room passwords, TLS, what is encrypted
* [Browser interoperability](Guides-Browser-Interop): playing against Trystero in a web page
* [Tuning for performance and memory](Guides-Tuning): resource limits, threading, costs of passwords
* [Troubleshooting](Guides-Troubleshooting)

## Platforms

[Platform overview and support matrix](Platforms), then the page for your target:
[Desktop (Windows, Linux, macOS)](Platforms-Desktop) · [Windows UWP](Platforms-UWP) · [Nintendo Wii](Platforms-Wii) ·
[Nintendo 3DS](Platforms-3DS) · [Nintendo Wii U](Platforms-Wii-U) · [PlayStation Vita](Platforms-Vita) · [Nintendo DS (experimental)](Platforms-NDS) · [Android](Platforms-Android) · [iOS, tvOS, visionOS](Platforms-iOS)

## Reference

* [API reference](Reference-API): every public class, struct and function
* [Configuration reference](Reference-Configuration): every `WiisteroConfig` field and its default
* [Packs](Reference-Packs): what a pre-built pack contains, target IDs, the manifest
* [Versioning](Reference-Versioning): what `0.27.0r5` means and how releases are ordered
* [Protocol](Reference-Protocol-Overview): the wire formats, byte by byte, with the Trystero source each comes from, and the
  [compatibility](Reference-Protocol-Compatibility) list

## For platform developers

[Adding a platform](Platform-Development): the Platform SPI, platform modules, testing a port with the hardware test kit,
and publishing packs from your own repository.

* [The Platform SPI](Platform-Development-SPI)
* [The platform module build contract (`platform.cmake`)](Platform-Development-Module-Reference)
* [Testing a platform](Platform-Development-Testing)
* [Publishing a platform](Platform-Development-Publishing)

## For SDK developers

[Writing an SDK for a game engine or another language](SDK-Development): wrapping the library, threading and event
models, choosing the right pack per build target, and what is planned for the C ABI.

## Project

[Roadmap](Roadmap) · [License](https://github.com/faqro/wiistero/blob/main/LICENSE)
