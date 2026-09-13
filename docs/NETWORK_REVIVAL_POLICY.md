# AMLToken Network Revival Policy

## Purpose

This document records the networking policy used by the AMLToken revival.

The objective is to restore peer-to-peer availability while preserving the
historical AMLToken blockchain, consensus rules, transaction history, balances,
and private-key ownership.

No new genesis block, balance migration, historical rewrite, or replacement
ledger is permitted.

## Historical authorized-peer mechanism

Forensic analysis of the original AMLToken-Qt v1.3.0 Linux binary identified:

- `PeerAllowed(CAddress const&, CChainParams const&)`
- `pnSeed6_authorized`
- `pnSeed6_main`

Disassembly shows that the original `PeerAllowed()` implementation converts an
address list stored in chain parameters and tests whether a candidate peer is
present in that list.

The original networking code invokes `PeerAllowed()` from
`CConnman::OpenNetworkConnection()` before continuing through the normal
outbound connection path.

Additional calls exist in peer eviction and message-processing code.

This created a dependency on historical authorized network infrastructure.

## Revival decision

The revival SHALL NOT reproduce the historical requirement that ordinary peers
must pass the `PeerAllowed()` authorization test before establishing a normal
outbound connection.

Revived AMLToken nodes use the standard peer-to-peer connection path inherited
from the recovered Bitcoin Core baseline.

Ordinary compatible AMLToken peers therefore do not require membership in an
operator-controlled authorization list.

This is a networking availability change only.

It does NOT change:

- genesis
- block hashes
- proof of work
- difficulty calculation
- consensus validation
- transaction validity
- historical ownership
- wallet keys
- balances
- historical chain data

## Closed-network validation

A two-node test was performed in an isolated Linux network namespace with no
external default route.

Both reconstructed nodes:

- used the recovered AMLToken mainnet genesis
- connected as ordinary peers over loopback
- completed protocol version 70015 handshakes in both directions
- exchanged standard P2P messages
- required no `PeerAllowed()` or authorized-peer list
- remained at block height 0
- mined no blocks
- touched no historical wallet
- made no public network connection

Evidence file:

`amlcore-peer-handshake-20260913_205259.txt`

SHA256:

`174b2764550ba6b9c9b8d8239aa8b5774b9a42f24cdd295b92ca3486d3ece3ab`

## Seed policy

Historical AMLToken DNS and fixed seed infrastructure has not yet been
recovered sufficiently for faithful reconstruction.

Mainnet seed lists therefore remain deliberately empty at this stage.

Future revival seed nodes may be introduced as clearly documented discovery
infrastructure. They must not become authorization authorities or consensus
participants by privilege.

Direct `-addnode` connections and normal peer discovery must remain possible.

## Production restriction

The revival must not begin mining or extending a replacement production chain
from genesis.

Production operation requires recovery or independent verification of the
legitimate historical AMLToken chain tip.

Until then, networking tests must remain isolated or explicitly non-production.
