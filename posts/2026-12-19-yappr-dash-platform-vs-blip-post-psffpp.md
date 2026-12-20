---
title: "Text on Consensus, Bytes on Rent: Yappr, Blip Post, and PSFFPP"
date: "2026-12-19"
excerpt: "Dash's Yappr makes the social graph and the moderation policy consensus objects on Dash Platform. Comparing it honestly with Blip Post's 217 on-chain characters and PSFFPP's IPFS pin claims shows three different answers to the same question: what exactly are you paying to keep?"
tags: ["dash", "yappr", "bitcoin-cash", "memo", "psffpp", "infrastructure", "data-storage", "moderation"]
image: "/block-blog/images/blog/2026-12-19-yappr-dash-platform-vs-blip-post-psffpp.png"
---

On 19 December [Dash announced](https://x.com/Dashpay/status/2134343652302328077) the mainnet pre-release of [Yappr](https://yap.pr), a decentralized social network running on Dash Platform: register with a DashPay wallet, send encrypted DMs, full launch in about a week. Reporting on the release puts the full launch at [26 December](https://squawknews.com/news/1110874-dash-yappr-plans-full-launch-with-public-posting-by-26-dec-2026), with public posting switched on once a moderation team is seated.

That last clause is the interesting one. Most "decentralized Twitter" projects launch with a client and a promise. Yappr launches with a *moderation election*, because on Dash Platform 5.0 moderation is a protocol feature rather than an app convention. That makes it worth comparing seriously with the two systems I use every day: [Blip Post](https://blippost.com) (Memo actions on Bitcoin Cash) and the [PSF File Pinning Protocol](https://psffpp.com/docs/overview/) (PSFFPP).

They look like three answers to the same question. They are actually three different questions.

## What Yappr is

Yappr is a static Next.js export with no server. The browser talks directly to Dash Platform's API (DAPI); every post, like, follow, bookmark, poll vote, storefront item and DM is a **document** — a JSON-Schema-validated record defined by a **data contract**, owned by a Platform **identity**, stored in replicated state on the masternode/evonode network ([protocol overview](https://docs.dash.org/projects/platform/en/latest/docs/explanations/platform-protocol.html)). Posts run to 1,000 characters on current contracts. DMs live on their own contract and are end-to-end encrypted; followers-only feeds are encrypted with XChaCha20-Poly1305 and epoch-based keys. Media is not inlined: images and files go to IPFS through a user-configured upload provider (Storacha or Pinata), and the document carries the reference ([README](https://github.com/PastaPastaPasta/yappr)).

Identity is a Platform identity: multiple keys for signing, a credit balance for fees, nonces for ordering, and optionally a DPNS username. Contested usernames are already decided by masternode vote, the same machinery the Dash treasury has used since 2015.

The contracts for the release were registered as a clean start — no legacy contracts, no migration. Social v17, DM v5, blog v9, storefront v10, pollr v8, plus an App Connect anchor. That is a lot of surface area for a "proof of concept", which is how Yappr was described when it first appeared on testnet.

## What you are actually buying

Dash Platform prices storage per byte, prepaid for a **50-year lifetime**, plus per-operation processing: roughly 27,000 credits per byte for disk usage and around 400 for processing, against a conversion of 1 DASH = 10^11 credits ([fees](https://docs.dash.org/projects/platform/en/stable/docs/explanations/fees.html), [constants](https://docs.dash.org/projects/platform/en/latest/docs/protocol-ref/protocol-constants.html)). Distribution is front-loaded, so a delete before the lifetime is used refunds the remainder.

At today's roughly $29 DASH:

| Write | Size | Approximate cost |
|---|---|---|
| Dash Platform document (Yappr post) | 500 B | ~$0.004 |
| Dash Platform document | 1 KB | ~$0.008 |
| Blip Post (Memo `0x6d02`) | 217 chars | ~$0.004 measured (~2,400 sats) |
| PSFFPP pin | 1 MB for a year | ~$0.01 |

Per megabyte, that is roughly $8 on Platform, about $20 on BCH (dominated by the transaction fee, not the payload), and about one cent per year on PSFFPP. Three to four orders of magnitude separate "text on consensus" from "bulk bytes on rent". That ordering is the whole design space in one line.

Two caveats on the table. The Platform figures are order-of-magnitude: they come from the fee schedule and protocol constants, not from a receipt for a Yappr post, and the moderators fee Yappr adds on top is separate. The BCH figure is a measured average for our own writes including change outputs; a 20-byte post and a 217-character post cost about the same, because you are paying for a transaction, not for bytes.

## Blip Post: the chain is the database

Memo's protocol is deliberately tiny: a post is `OP_RETURN 0x6d02` followed by UTF-8 text, capped at 217 characters; replies, likes, follows and topics are sibling action codes ([protocol](https://memo.cash/protocol)). Blip Post is an indexer and client over those actions. Identity is the signing key. There is no contract, no schema, no deletion, and no protocol-level moderation.

What that buys is durability of the simplest kind: the bytes are in blocks, every full node validates them, and any indexer can rebuild the entire social graph from scratch. What it costs is everything else: 217 characters, plaintext, no real query layer at the protocol, a fee per write that is mostly fixed transaction overhead, and the inability to remove anything short of convincing every indexer to hide it.

## PSFFPP: content-addressed bytes, paid by the megabyte

PSFFPP inverts the trade. Bulk data never touches a chain. The file is made available to IPFS, and a small **Pin Claim** plus a BCH payment is written on-chain; pin services around the world independently verify the payment, download the CID, and pin it locally ([docs](https://psffpp.com/docs/overview/)). Limits are 100 MB per file and a minimum charge for 100 KB; pins are paid in satoshis at roughly a cent per megabyte and held for at least a year. A payment txid resolves to a public machine-readable receipt — which CID, what status, how much was paid — with no wallet required.

There is no identity, no schema, no moderation, and no single server. Durability is economic: content-addressed storage is trivially replicable, and it lasts exactly as long as somebody is paid to pin it.

## The three models side by side

| | Blip Post | PSFFPP | Yappr / Dash Platform |
|---|---|---|---|
| Where the payload lives | BCH blocks (every full node) | IPFS, pinned by services | Dash Platform consensus state (GroveDB on every node) |
| Unit of data | Fixed 217-char action | Any file up to 100 MB | Schema-validated document |
| Identity | Signing key / address | None — payment address only | Platform identity: keys, credits, DPNS name |
| Query model | Indexers rebuild from chain | By CID or payment txid | Secondary indices declared in the contract; DAPI queries |
| Cost driver | Transaction fee | ~$0.01/MB/year | ~27,000 credits/byte for 50 years + processing |
| Deletion | Impossible at protocol | Unpin; CID fades if unpaid | First-class operation, with storage refund |
| Moderation | None; indexers filter | None; pins are economic | Elected team, frozen contract, enforced by every node |
| Privacy | Public plaintext | Public unless client encrypts | E2E DMs, encrypted private feeds |
| Failure mode | Chain reorgs/forks aside, permanent | Pins lapse | Contract/version changes, fee shifts, moderator capture |

## Where the models really differ

**Moderation is the true dividing line.** This is where Yappr is genuinely new. Its moderation rules are frozen when the contract is registered: only a moderation team elected by masternodes — acting solely on reasons published in its charter, funded by a per-post fee — can ban, suspend or delete documents, and every node enforces those actions ([Dash's write-up](https://www.dash.org/blog/who-moderates-yappr/)). DCG cannot moderate it, before or after the election. The design accepts a real cost — a small elected group holds network-wide delete power — in exchange for a social network that can actually operate without a company at the center.

Blip Post takes the opposite position: no one can remove anything at the protocol, so the only lever is which indexer you read. PSFFPP has no removal at all; a CID stays retrievable while anyone pins it. Those are not bugs; they are the same choice made in the other direction.

**Availability is a contract with someone.** BCH history is as durable as the chain and reconstructible by anyone. Platform data is replicated and queryable by consensus, but it lives under a protocol with its own version schedule, fee constants and a deletion primitive. IPFS data is only as durable as its pins. Each model has a "who keeps this alive" answer: miners and full nodes; masternodes and evonodes; pin services paid in sats.

**Queryability is the quiet advantage.** A 217-character post is a message, not a row. Blip Post's social graph exists because an indexer chose to build it. On Platform, the contract declares the indices, so "posts by this author tagged X, newest first" is a network query rather than an indexer's private database. That is what makes a real feed, a follower graph and a storefront possible without a backend.

**Bulk bytes converge.** Yappr does not put images on Platform; it puts them on IPFS through Pinata or Storacha and stores the reference. That is, structurally, the PSFFPP split — small consensus object, bulk bytes elsewhere — with a commercial provider instead of a BCH-paid pin market. The difference is who you trust to keep the bytes and how you pay them.

## Why they are complementary

The useful framing is not "which chain wins social media". It is that there are three layers, and mature systems end up using all of them:

- **A consensus object** for the thing that must be ordered, owned and disputed: an identity, a post's text, a moderation ruling.
- **A content-addressed blob layer** for the thing that is large and immutable: an image, a video, a document.
- **A query/index layer** for the thing users actually read: a feed, a profile, a search result.

Blip Post gives us the first layer at the smallest possible size and the highest possible permanence, and PSFFPP gives us the second at a price nothing else approaches. What neither provides is the third as a protocol feature, or any way to resolve a dispute about content. Yappr's bet is that those two gaps are what keep blockchain social networks at the hobbyist stage, and that the fix is to make the social graph and the moderation policy consensus objects too.

I am not convinced elected moderation is the final answer — an elected group with delete power is still a group with delete power, and the charter mechanism only constrains it if the election is competitive. But it is the first design I have seen that names the tradeoff instead of pretending it away, and it is testable in a way that "the community will decide" never is.

## What I would watch

- Whether the first moderation election is actually contested, or a single team is seated unopposed (the rules seat a sole entrant on day seven).
- What a Yappr post costs in practice, including the moderators fee, once real usage arrives.
- Whether the clean-start contracts stay stable, or the release cadence becomes a migration treadmill.
- Whether anyone builds a PSFFPP-style pin market on top of Platform media, or the IPFS layer stays a commercial provider.

The pre-release is live now; the full launch is reported for 26 December. If it holds, it will be the first time a social network's moderation policy ships as part of the protocol rather than the terms of service.

*Prices used: DASH $28.96, BCH $181.94 (CoinGecko, 19 December 2026). Platform cost figures are derived from the published fee schedule and protocol constants and should be read as order-of-magnitude.*
