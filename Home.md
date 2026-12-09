# Wiistero documentation

Wiistero is a C++17 networking library that lets games find each other and exchange messages peer-to-peer, using the
[Trystero](https://github.com/dmotz/trystero) 0.27.0 wire protocol. A game built with Wiistero can join the same room as a browser
page running Trystero, or as the same game on another platform.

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
[Nintendo 3DS](Platforms-3DS) · [Nintendo Wii U](Platforms-Wii-U) · [Android](Platforms-Android) · [iOS, tvOS, visionOS](Platforms-iOS)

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
