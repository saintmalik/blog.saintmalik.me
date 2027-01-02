---
slug: local-first-no-endpoint-online
title: "I moved NGX stock and Mutual Funds tracker off the public internet"
authors: Abdulmalik
date: 2027-01-02
image: /bgimg/local-first-no-endpoint-online-cover.webp
tags: [security, privacy, flutter, dart, mobile, local-first, wireguard, mitmproxy]
keywords:
  - local first portfolio tracker
  - Flutter portfolio app
  - mobile phone sideload Flutter
  - Cloudflare Access portfolio
  - WireGuard mitmproxy traffic capture
  - HTTP Toolkit Flutter traffic not captured
  - Flutter dart io proxy
  - encrypted local ledger
description: "I distrusted a public URL guarding my holdings, so I moved my portfolio tracker from a Cloudflare Worker PWA into a local Flutter app on my mobile phone. I pull NGX stocks and mutual funds directly from the provider apps, captured the mobile app traffic with WireGuard and mitmproxy, and encrypted the ledger on the device."
faq:
  - question: "Why move a personal portfolio tracker off the internet?"
    answer: >-
      A public URL, even behind Cloudflare Access, is still a URL. It is a
      boundary someone or some automated agent can probe. Keeping the ledger
      on the mobile phone removes the server, the worker URL, and the cloud copy.
  - question: "Why Flutter and not JavaScript?"
    answer: >-
      I work in the JavaScript ecosystem, so React Native was the easy choice.
      But that ecosystem feels cursed with supply-chain threats. Flutter compiles
      Dart to native code, has a consistent rendering and network stack, and
      avoids the extra JavaScript runtime and bridge. For a small privacy-first
      app, fewer moving parts mattered more than familiarity.
  - question: "Why did HTTP Toolkit not capture the brokerage app's traffic?"
    answer: >-
      The brokerage app is built with Flutter. Flutter's dart:io HttpClient opens
      its own sockets and does not honour the mobile phone's system HTTP proxy,
      so only the native SDKs were captured through the Wi-Fi proxy. A WireGuard
      tunnel routes all IP traffic through the Mac at layer three, which catches
      Flutter requests too.
  - question: "Can copied ledger files be decrypted?"
    answer: >-
      Not without the data key in Keychain or Keystore. The ledger files are
      AES-256-GCM ciphertext. A cable copy is unreadable without the key. An
      unlocked mobile phone or a compromised operating system can still expose
      data while the app is open, so the lock is a boundary, not magic.
---

I have been tracking my NGX stocks and mutual funds in a small web app. It started as a static page, then became a PWA on a Cloudflare Worker, and I put Cloudflare Access in front of it. That felt safe enough for a personal app.

Then I stopped trusting that model.

A URL is still a URL. Cloudflare Access protects the door, but the room still exists on the internet. In a fast-moving AI world where crawlers, scanners, and agent swarms hit everything all at once, leaving my portfolio behind a Worker URL started to feel like leaving a copy of my statement on a cloud shelf and hoping nobody finds the shelf. The app also depended on a Worker deployment, a browser, a server-side store, and a network connection. I wanted less surface, not more.

So I moved the whole thing off the internet and onto my mobile phone.

<!--truncate-->

## The mobile phone is the data store now

The new app is a Flutter app that lives on the mobile phone. There is no Worker. There is no public URL. There is no online copy of my holdings waiting behind a login wall for someone or something to probe.

The app keeps the ledger in encrypted on-device files. It talks directly to the provider apps that hold my NGX stocks and mutual funds. I deleted the web version, the Worker, the Express server, the JS files, and the root data folder. The Flutter app is the whole product now.

That also means I can build and boot it on my mobile phone directly from the Mac without App Store review, TestFlight, or any of that distribution theatre. Connect the mobile phone, sign the app with my development profile, and run it. It is my mobile phone, my app, my data.

## Why Flutter and not JavaScript?

I spend most of my working life in the JavaScript ecosystem. React Native would have been the obvious choice. I went with Flutter anyway.

That ecosystem feels cursed with supply-chain threats. Every install pulls a tree of packages, scripts run at install time, and the tooling changes constantly. For an app that is supposed to keep my money records away from the internet, I did not want a large JavaScript runtime and bridge between my logic and the platform.

A few reasons Flutter won:

- Dart compiles to native code. There is no JavaScript bridge between my logic and the platform.
- Flutter owns its rendering and its widget layer. The layout code behaves the same way across platforms.
- It has a consistent HTTP/TLS stack, which became very important once I started pulling provider data directly.
- Fewer runtimes means fewer moving parts. For a personal security-conscious app, that matters more than ecosystem familiarity.

I am not saying Flutter is automatically more secure. I am saying I understood this app better as a small native binary with one runtime than as a webview plus a JS bundle plus a heterogenous set of dependencies. The Dart code is small, the dependency list is short, and the app has one job.

## Pulling the real holdings instead of typing totals

The old version asked me to paste totals from the provider apps. That was fine for a web page, but it was still me doing the work. The new app talks to the provider apps directly.

### Mutual fund platform

The mutual fund platform exposes a login flow that returns an access token and a refresh token. With the bearer token, the app fetches the managed portfolios. It sums the underlying assets in each portfolio and converts the values from kobo to naira. This caught me once: the API returns values in kobo, so a total that looked huge was off by a factor of one hundred. I fixed the parser to convert to naira.

The app stores the login and refresh tokens on the device and logs in again when needed.

### Stock brokerage app

The stock brokerage app is a Flutter app, and its API is a mobile-style API. Login takes a phone number and password, then asks for an email or WhatsApp code. After verification it returns a short-lived access token and a long-lived refresh token. The access token is used for the JSON responses that hold the brokerage balance, the NGX stocks, the US stocks, and the wallet.

The app stores both tokens in Keychain or Keystore and refreshes the access token automatically. If the refresh token itself expires, the app asks for the phone number, password, and one-time code again. The NGX holdings are written back into the stock rows with the exact quantities and cost basis from the brokerage, not a stale manual copy.

## The brokerage traffic capture problem

This part took the longest, and it is the most interesting.

I started with HTTP Toolkit on the Mac. I set the mobile phone's Wi-Fi proxy to the Mac, installed the CA certificate, trusted it, and browsed. I saw network calls from the brokerage app's native SDKs: analytics, messaging, crash reporting, and update SDKs. I did not see the brokerage app's main API calls.

Why? The brokerage app is Flutter.

Flutter's `dart:io` HTTP client opens its own sockets and does not use the mobile phone's system HTTP proxy by default. The proxy setting catches CFNetwork requests from the native SDKs. It does not catch the Dart HTTP client that Flutter uses for the app's own API calls. So HTTP Toolkit was working. It just was not sitting in the path of the Flutter traffic.

I fixed that with WireGuard.

I ran mitmproxy in WireGuard mode. The Mac listened on a UDP port and gave the mobile phone a WireGuard config. I opened that as a VPN tunnel on the mobile phone. WireGuard is a layer-three tunnel: every IP packet from the mobile phone goes through the Mac before it reaches the internet, no matter which HTTP client opened the socket. The tunnel also pushed DNS to the Mac, so names resolved in the capture too. The mobile phone already trusted the mitmproxy CA from the earlier setup.

Once the tunnel was up, the Flutter API calls appeared. That is how I saw the real request shapes, headers, the login challenge, the one-time code flow, and the refresh response. It also showed me why HTTP Toolkit missed them in the first place.

The lesson is simple: a Wi-Fi HTTP proxy catches apps that respect the system proxy. WireGuard catches everything at the IP layer.

## Security on the device

The point of moving off the internet was to reduce exposure, so I did not want the local version to be a plain JSON file sitting in the app sandbox.

Here is what the app does now:

- Ledger files are encrypted with AES-256-GCM before they touch disk. That covers holdings, cached prices, and settings.
- The data key is stored in Keychain on iOS and in Keystore-backed encrypted storage on Android. The key is not stored beside the ciphertext.
- The PIN is never stored. The app stores a salt and a PBKDF2-HMAC-SHA256 hash with a high iteration count. The PIN unlocks the app, and biometrics can be enabled after the PIN exists.
- Unlock fails closed. If decryption fails, the app does not render balances. If the PIN is wrong, it stays on the lock screen.
- Provider credentials and tokens live in Keychain or Keystore, not in the encrypted ledger files.
- iOS excludes the ledger files from backups. Android sets `allowBackup=false` and backup rules that exclude app files.
- Android sets `FLAG_SECURE` so screenshots and the recents preview do not keep ledger screens around.
- The app does not call a Cost server. Network calls go to the provider apps over HTTPS.

Can a copied file be decrypted? Not without the key in Keychain or Keystore. A cable copy of the app's ledger files is ciphertext.

Can the mobile phone decrypt it? Yes, while unlocked. That is the tradeoff. If someone has my unlocked mobile phone, they can open the app. If the operating system is compromised, it can read the app's memory while the app is open. The lock and encryption protect the data at rest and after a cable copy. They are not a promise against a fully compromised device. I am fine with that tradeoff because it is explicit.

## What is gone

The old setup had a Worker URL, a Cloudflare Access policy, a server-side store, a browser localStorage copy, a service worker cache, and a bunch of JavaScript. It also had a cloud deploy to maintain.

Now the app is a Flutter binary on my mobile phone. The accounts are connected locally. The holdings are pulled from the provider apps. The ledger stays encrypted on the device. There is no public URL hanging around waiting for the next crawler, scanner, or AI agent to find it. There is no cloud copy to leak if the Worker account or the Access policy has a bad day.

I still use the internet to talk to the providers. I just do not leave the data behind when I close the app.

That is the whole point of local-first. The network is a source, not a storage layer.
