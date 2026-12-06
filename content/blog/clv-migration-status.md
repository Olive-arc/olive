---
slug: clv-migration-status
title: "CLV bridge status: OCLV and the OLV migration explained"
description: "Olive bridges CLV into OCLV at 1:1, then offers an OCLV to OLV migration. Here is the current status and what holders should verify before acting."
cluster: migration
type: task
target_query: "clv bridge status"
answer: "Olive bridges CLV into OCLV at 1:1 on Ethereum and BNB Smart Chain. OLV and OCLV are BEP-20 contracts on BNB Smart Chain. OCLV is not tradeable and is not listed on Trade. It can be migrated to OLV through the approved migration at 5 OCLV = 1 OLV before any applicable fee. OLV is tradeable only when Olive enables Trade. Current migration terms are shown in the app."
published: "2026-11-19"
updated: "2026-11-24"
internal_links: ["/blog/clv-to-olv-migration/", "/blog/clv-migration-guide/", "/blog/clv-migration-official-links/"]
sources: ["https://docs.clv.org/", "https://olivefinance.org/"]
disclaimer: financial
---

Status checked 23 November 2026.

This CLV bridge status page explains the CLV to OCLV bridge and the OCLV to OLV migration.

This page tracks the current Olive bridge and migration direction. The app is the authority on live availability and terms.

CLV → OCLV is a 1:1 bridge. OCLV → OLV is a 5:1 migration before any applicable fee. OLV is the native platform token, and OCLV is not listed on Trade.

## Current target

The bridge target is **OCLV**, Olive's representation of CLV.

OLV is Olive's native platform token. It is the output of the OCLV → OLV migration, not the bridge destination.

## Assets with a public path

| Asset | Networks | Status |
| --- | --- | --- |
| CLV | Ethereum, BNB Smart Chain | Initial framework case |
| LUX | Solana | Added; separate LUX bridge and migration path |

## What to verify

- the asset and accepted networks in the app
- the current terms shown in the app
- the official links page
- the scam warning

## What not to rely on

- a rate from a screenshot or post
- a link from a direct message
- an old page that says the destination is OLV
- any claim that LUX uses the CLV bridge

## Related pages

- [CLV to OCLV bridge guide](/blog/clv-to-olv-migration/)
- [Migration map](/blog/clv-migration-guide/)
- [Official links](/blog/clv-migration-official-links/)

## Frequently asked questions

### Is OCLV tradeable?

No. OCLV is not listed on Trade. It can only be migrated to OLV through the approved migration at 5 OCLV = 1 OLV before any applicable fee.

### Does Olive support LUX?

Yes. LUX has been added and uses its own bridge path. Read the [LUX bridge and migration page](/blog/lux-to-olv-migration/).

### What should I check before I send?

Check the asset, the current migration terms and the official links page. If anything differs from the app, stop.

### Where are the current terms?

In the app. The app shows the current migration terms before confirmation.
