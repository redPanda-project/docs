# Wire Command & Proto Registry

> Registry of every byte that acts as a command on the Redpanda wire, plus the protobuf
> definitions carried inside those frames.
>
> **`redpandaj` is the source of truth.** The table block at the end of this document is
> generated inside the `redpandaj` repository from `im.redpanda.core.Command`,
> `im.redpanda.routing.FlaschenpostV2` and `src/main/proto/*.proto`, and a JUnit test there
> fails the build when code and registry diverge. Do not edit the generated block by hand —
> see [Regenerating](#regenerating).
>
> Introduced for the DDD architecture review of 2026-08-31 (§6 P0, remediation (a) of
> `protocol-opus.md` §5: *"no wire-command registry in `docs`"*). Adding this document changed no
> wire semantics.

## Why this exists

Before this registry the protocol contract existed only as constants: the command bytes lived in
`Command.java`, the garlic layer commands in `FlaschenpostV2.java`, and the light client mirrored
both by hand in Dart — two of them as bare integer literals. There was no place where the whole
byte space could be read at once, and nothing that noticed when one side moved. The registry does
not remove the mirrors, but it gives them a single checkable reference.

## How to read the tables

There are two distinct command spaces, and a byte value means nothing without knowing which one it
belongs to:

* **Top-level commands** (`Command.java`) are the first byte of a frame on a peer connection.
  Most payload-carrying commands are framed `[cmd][len:4][payload]`; handshake and liveness
  commands carry a fixed-size or empty payload; the updater *answer* commands have their own
  shapes — `[cmd][8 timestamp]` for `10`/`14` and `[cmd][8 timestamp][4 len][64 signature][data]`
  for `12`/`16` (`InboundCommandProcessor.handleUpdateAnswerContent`). After
  `ACTIVATE_ENCRYPTION` the framing continues inside the AES-GCM stream.
* **Garlic layer commands** (`FlaschenpostV2.java`) are the first byte of the *decrypted plaintext
  of one garlic layer*, i.e. they only ever appear inside a `FLASCHENPOST_V2` (142) packet. Their
  values `0x01`–`0x06` deliberately overlap with top-level values and are unrelated to them.

Gaps in the top-level range are historical: `4` was never assigned, and `17`–`119`, `123`–`129`,
`131`–`140`, `143`–`149` are free. Unknown commands are **not** safely skippable by existing light
clients (the Dart read loop discards a single byte and then desyncs), so a new command may only be
sent to a peer that has announced it understands it — this is why `OUTBOUND_NOTIFY` is opt-in
behind `OUTBOUND_SUBSCRIBE_REQ`.

### Top-level command groups

| Range | Meaning |
| --- | --- |
| 1–3 | Handshake: node id exchange (`REQUEST_PUBLIC_KEY` / `SEND_PUBLIC_KEY`) and the switch to the encrypted framed stream (`ACTIVATE_ENCRYPTION`). |
| 5–6 | Liveness (`PING` / `PONG`). |
| 7–8 | Peer list exchange (`RequestPeerList` / `SendPeerList`). |
| 9–12 | P2P auto-updater for the node jar: timestamp and content request/answer. |
| 13–16 | Same updater protocol for the Android artifact. |
| 120–122 | Kademlia DHT: store, get, get-answer. |
| 130 | `JOB_ACK` — acknowledges a DHT job. |
| 141 | MS01 mailbox deposit (`FLASCHENPOST_PUT`); MS02 builds reliable delivery on top of it. |
| 142 | MS04 fixed-size (2048 byte) multi-hop garlic packet — carries the garlic layer commands below. |
| 150–155 | MS01 Outbound Handle (OH) service: register, fetch, revoke. |
| 156–157 | MS02 ack-fetch — delete-after-acknowledge for fetched mail items. |
| 158 | MS02b opt-in deposit response (`FLASCHENPOST_PUT_RES`), only sent to clients that asked for it. |
| 159–161 | T38 Connection-Notify: opt-in subscribe/notify over the existing peer connection. |

The MS06 routing ACK (R-ACK) has **no** top-level command of its own: it is requested inside the
garlic layer (`CMD_DELIVER_ACKED`) or via `FlaschenpostPut.return_path`, and travels back as a
`RoutingAck` message.

### Garlic layer commands

| Command | Meaning |
| --- | --- |
| `CMD_FORWARD` (0x01) | Relay: peel one layer and rebuild a fresh 2048-byte packet for the next hop. |
| `CMD_DELIVER` (0x02) | Final hop: deposit the payload into the local OH mailbox. |
| `CMD_DELIVER_TAGGED` (0x03) | MS05 reverse garlic: `CMD_DELIVER` plus a 16-byte session tag stored on the mail item. |
| `CMD_DELIVER_ACKED` (0x04) | MS06: deliver and send a `RoutingAck` back along the contained return path. |
| `CMD_RECORD_STORE` (0x05) | T43 channel rendezvous: store a signed record in the DHT (see `channel_rendezvous_dht.md`). |
| `CMD_RECORD_LOOKUP` (0x06) | T43 channel rendezvous: look a record up and answer via the return path. |

### Proto files

| File | Content |
| --- | --- |
| `commands.proto` | Node-to-node payloads of the original protocol: peer list entries, the Kademlia DHT messages, `JobAck`, the MS02 `FlaschenpostPut` deposit and the `PandaMessage` envelope. |
| `outbound.proto` | Outbound Handle service v1: register/fetch/ack-fetch/revoke/subscribe/notify request-response pairs, the `MailItem` payload, `RoutingAck`, the `OhNodeRecord` announced in the DHT for mailbox discovery (with the owner's encrypted proof, `owner_proof`), and the shared `Status` enum (including `OH_ID_MISMATCH` for a mailbox id that is not derived from its auth key). See [MS02b](milestones/ms02b_oh_discovery_forwarding.md#decisions-2026-12-22). |

## Known drift sources

The registry is checked against redpandaj only. Everything below mirrors these values by hand and
is **not** covered by the check:

| Where | What |
| --- | --- |
| `redpanda-mobile` `packages/redpanda_light_client/lib/src/network/active_peer.dart` | Private `_cmd*` constants mirroring only the subset of top-level commands the read loop dispatches on — `10`–`12`, `14`–`16`, `154`–`156` and `159` have no constant here. |
| `redpanda-mobile` `packages/redpanda_light_client/lib/src/client/redpanda_light_client.dart` | `156` (`OUTBOUND_ACK_FETCH_REQ`) and `159` (`OUTBOUND_SUBSCRIBE_REQ`) appear as bare integer literals in the signing-byte builders and the send calls. |
| `redpanda-mobile` `packages/redpanda_light_client/lib/src/garlic/garlic_builder.dart` | `cmdForward`…`cmdRecordLookup` mirror the garlic layer commands. |
| `redpanda-mobile` `packages/redpanda_light_client/protos/commands.proto` | A stale copy of the redpandaj proto (task **T107** replaces it with a vendored, CI-checked copy). |

Closing the Dart side is deliberately out of scope here: T107 makes the redpandaj protos the single
proto source for the Dart client; the command-byte mirrors stay hand-maintained until a follow-up
task addresses them.

## Regenerating

In a `redpandaj` checkout:

```bash
mvn -q compile
java -cp target/classes im.redpanda.core.WireRegistry
```

This rewrites `src/main/resources/wire-registry.md` (in that checkout). Copy the resulting file
verbatim into the generated block below (between the `BEGIN`/`END` markers) and commit both
repositories. The docs CI (`scripts/check_wire_registry.sh`) fails while the block differs from
the file on redpandaj `main`.

`im.redpanda.core.WireRegistryTest` compares the checked-in file against the code on every
`mvn test`, so a changed command byte, a renamed constant, a new command or a new/renamed proto
definition turns the redpandaj build red until the registry is regenerated.

## Generated registry

<!-- BEGIN GENERATED BLOCK — verbatim copy of redpandaj/src/main/resources/wire-registry.md -->
<!-- Redpanda wire registry - GENERATED FILE, do not edit by hand.
     Sources: im.redpanda.core.Command, im.redpanda.routing.FlaschenpostV2,
     im.redpanda.transport.v24.FrameTypeV24, im.redpanda.transport.v24.CommandV24,
     src/main/proto/*.proto
     Regenerate: mvn -q compile && java -cp target/classes im.redpanda.core.WireRegistry
     Verified by: im.redpanda.core.WireRegistryTest -->

## Top-level commands (`im.redpanda.core.Command`)

First byte of every frame on a peer connection.

| Constant | Dec | Hex |
| --- | ---: | --- |
| `REQUEST_PUBLIC_KEY` | 1 | `0x01` |
| `SEND_PUBLIC_KEY` | 2 | `0x02` |
| `ACTIVATE_ENCRYPTION` | 3 | `0x03` |
| `PING` | 5 | `0x05` |
| `PONG` | 6 | `0x06` |
| `REQUEST_PEERLIST` | 7 | `0x07` |
| `SEND_PEERLIST` | 8 | `0x08` |
| `UPDATE_REQUEST_TIMESTAMP` | 9 | `0x09` |
| `UPDATE_ANSWER_TIMESTAMP` | 10 | `0x0A` |
| `UPDATE_REQUEST_CONTENT` | 11 | `0x0B` |
| `UPDATE_ANSWER_CONTENT` | 12 | `0x0C` |
| `ANDROID_UPDATE_REQUEST_TIMESTAMP` | 13 | `0x0D` |
| `ANDROID_UPDATE_ANSWER_TIMESTAMP` | 14 | `0x0E` |
| `ANDROID_UPDATE_REQUEST_CONTENT` | 15 | `0x0F` |
| `ANDROID_UPDATE_ANSWER_CONTENT` | 16 | `0x10` |
| `UPDATE_V2_OFFER` | 17 | `0x11` |
| `UPDATE_V2_REQUEST` | 18 | `0x12` |
| `UPDATE_V2_ANSWER` | 19 | `0x13` |
| `KADEMLIA_STORE` | 120 | `0x78` |
| `KADEMLIA_GET` | 121 | `0x79` |
| `KADEMLIA_GET_ANSWER` | 122 | `0x7A` |
| `JOB_ACK` | 130 | `0x82` |
| `FLASCHENPOST_PUT` | 141 | `0x8D` |
| `FLASCHENPOST_V2` | 142 | `0x8E` |
| `OUTBOUND_REGISTER_OH_REQ` | 150 | `0x96` |
| `OUTBOUND_REGISTER_OH_RES` | 151 | `0x97` |
| `OUTBOUND_FETCH_REQ` | 152 | `0x98` |
| `OUTBOUND_FETCH_RES` | 153 | `0x99` |
| `OUTBOUND_REVOKE_OH_REQ` | 154 | `0x9A` |
| `OUTBOUND_REVOKE_OH_RES` | 155 | `0x9B` |
| `OUTBOUND_ACK_FETCH_REQ` | 156 | `0x9C` |
| `OUTBOUND_ACK_FETCH_RES` | 157 | `0x9D` |
| `FLASCHENPOST_PUT_RES` | 158 | `0x9E` |
| `OUTBOUND_SUBSCRIBE_REQ` | 159 | `0x9F` |
| `OUTBOUND_SUBSCRIBE_RES` | 160 | `0xA0` |
| `OUTBOUND_NOTIFY` | 161 | `0xA1` |

## Garlic layer commands (`im.redpanda.routing.FlaschenpostV2`)

First byte of a decrypted garlic layer, inside a `FLASCHENPOST_V2` (142) packet.

| Constant | Dec | Hex |
| --- | ---: | --- |
| `CMD_FORWARD` | 1 | `0x01` |
| `CMD_DELIVER` | 2 | `0x02` |
| `CMD_DELIVER_TAGGED` | 3 | `0x03` |
| `CMD_DELIVER_ACKED` | 4 | `0x04` |
| `CMD_RECORD_STORE` | 5 | `0x05` |
| `CMD_RECORD_LOOKUP` | 6 | `0x06` |

## Protocol 24 handshake types (`im.redpanda.transport.v24.FrameTypeV24`)

Type byte of a protocol-24 frame `u8(type) || u32(length) || body`; the types share
the u8 space of the top-level commands. `PING` and `PONG` keep their command bytes.

| Constant | Dec | Hex |
| --- | ---: | --- |
| `CLIENT_HELLO` | 32 | `0x20` |
| `SERVER_HELLO` | 33 | `0x21` |
| `POLICY_OFFER` | 34 | `0x22` |
| `IDENTITY` | 35 | `0x23` |
| `NEED_BUNDLE` | 36 | `0x24` |
| `VERIFY` | 37 | `0x25` |
| `FINISHED` | 38 | `0x26` |
| `ALERT` | 39 | `0x27` |

## Protocol 24 commands (`im.redpanda.transport.v24.CommandV24`)

Frames after the handshake. Limit: the largest `length` field, tag included; a
longer frame closes the connection. `N`: node to node, `C>`: light client to node,
`>C`: node to light client. A type from another direction is skipped like an
unknown one and gets the smaller of its limit and the unknown one. Unknown types are
skipped; their limit is 65536. Not on protocol 24: command bytes
1, 2, 3, 9, 10, 11, 12, 13, 14, 15, 16. They count as unknown types.
A sender does not send a frame above the limit of its type.

Types 32 to 39 are the handshake messages: after the handshake they close the
connection and are not skipped (except the one `NEED_BUNDLE` a dialer may still get
before the first traffic frame). `PING`, `PONG`, `REQUEST_PEERLIST` and
`POLICY_REQUEST` have an empty body: a `PING` or `PONG` with a body closes the
connection, the other two are then skipped and counted. Type 254 (`0xFE`) is
never assigned.

| Name | Byte | Limit | Directions |
| --- | --- | ---: | --- |
| `PING` | 5 (`0x05`) | 64 | N, C>, >C |
| `PONG` | 6 (`0x06`) | 64 | N, C>, >C |
| `REQUEST_PEERLIST` | 7 (`0x07`) | 64 | N, C> |
| `SEND_PEERLIST` | 8 (`0x08`) | 65536 | N, >C |
| `UPDATE_V2_OFFER` | 17 (`0x11`) | 65536 | N |
| `UPDATE_V2_REQUEST` | 18 (`0x12`) | 64 | N |
| `UPDATE_V2_ANSWER` | 19 (`0x13`) | 65536 | N |
| `KEY_BUNDLE_REQUEST` | 40 (`0x28`) | 1024 | N, C> |
| `KEY_BUNDLE_ANSWER` | 41 (`0x29`) | 65536 | N, >C |
| `POLICY_ANNOUNCE` | 42 (`0x2A`) | 64 | N, C>, >C |
| `POLICY_REQUEST` | 43 (`0x2B`) | 64 | N, C>, >C |
| `POLICY_ANSWER` | 44 (`0x2C`) | 49152 | N, C>, >C |
| `KADEMLIA_STORE` | 120 (`0x78`) | 65536 | N |
| `KADEMLIA_GET` | 121 (`0x79`) | 1024 | N |
| `KADEMLIA_GET_ANSWER` | 122 (`0x7A`) | 65536 | N |
| `JOB_ACK` | 130 (`0x82`) | 1024 | N |
| `FLASCHENPOST_PUT` | 141 (`0x8D`) | 73728 | N, C> |
| `FLASCHENPOST_V2` | 142 (`0x8E`) | 32768 | N, C> |
| `OUTBOUND_REGISTER_OH_REQ` | 150 (`0x96`) | 16384 | C> |
| `OUTBOUND_REGISTER_OH_RES` | 151 (`0x97`) | 1024 | >C |
| `OUTBOUND_FETCH_REQ` | 152 (`0x98`) | 16384 | C> |
| `OUTBOUND_FETCH_RES` | 153 (`0x99`) | 262144 | >C |
| `OUTBOUND_REVOKE_OH_REQ` | 154 (`0x9A`) | 16384 | C> |
| `OUTBOUND_REVOKE_OH_RES` | 155 (`0x9B`) | 1024 | >C |
| `OUTBOUND_ACK_FETCH_REQ` | 156 (`0x9C`) | 16384 | C> |
| `OUTBOUND_ACK_FETCH_RES` | 157 (`0x9D`) | 1024 | >C |
| `FLASCHENPOST_PUT_RES` | 158 (`0x9E`) | 1024 | >C |
| `OUTBOUND_SUBSCRIBE_REQ` | 159 (`0x9F`) | 16384 | C> |
| `OUTBOUND_SUBSCRIBE_RES` | 160 (`0xA0`) | 1024 | >C |
| `OUTBOUND_NOTIFY` | 161 (`0xA1`) | 1024 | >C |

## Protobuf definitions (`src/main/proto`)

| File | Kind | Name |
| --- | --- | --- |
| `commands.proto` | message | `KademliaIdProto` |
| `commands.proto` | message | `NodeIdProto` |
| `commands.proto` | message | `PeerInfoProto` |
| `commands.proto` | message | `SendPeerList` |
| `commands.proto` | message | `Ping` |
| `commands.proto` | message | `Pong` |
| `commands.proto` | message | `RequestPeerList` |
| `commands.proto` | message | `KademliaGet` |
| `commands.proto` | message | `KademliaGetAnswer` |
| `commands.proto` | message | `KademliaStore` |
| `commands.proto` | message | `DhtRecord` |
| `commands.proto` | message | `JobAck` |
| `commands.proto` | message | `FlaschenpostPut` |
| `commands.proto` | message | `PandaMessage` |
| `crypto.proto` | message | `TypedKey` |
| `crypto.proto` | message | `KeyBundle` |
| `crypto.proto` | message | `Signature` |
| `crypto.proto` | message | `SignatureBlock` |
| `crypto.proto` | message | `SignedKeyBundle` |
| `crypto.proto` | enum | `SuiteState` |
| `crypto.proto` | message | `SuiteRule` |
| `crypto.proto` | message | `SigSet` |
| `crypto.proto` | message | `CryptoPolicy` |
| `crypto.proto` | message | `SignedPolicy` |
| `crypto.proto` | message | `ClientHello` |
| `crypto.proto` | message | `ServerHello` |
| `crypto.proto` | message | `PolicyOffer` |
| `crypto.proto` | message | `Identity` |
| `crypto.proto` | message | `NeedBundle` |
| `crypto.proto` | message | `Verify` |
| `crypto.proto` | message | `Finished` |
| `crypto.proto` | message | `Alert` |
| `crypto.proto` | message | `KeyBundleRequest` |
| `crypto.proto` | message | `KeyBundleAnswer` |
| `crypto.proto` | message | `PolicyAnnounce` |
| `crypto.proto` | message | `PolicyAnswer` |
| `outbound.proto` | enum | `Status` |
| `outbound.proto` | message | `RegisterOhRequest` |
| `outbound.proto` | message | `RegisterOhResponse` |
| `outbound.proto` | message | `FetchRequest` |
| `outbound.proto` | message | `MailItem` |
| `outbound.proto` | message | `FetchResponse` |
| `outbound.proto` | message | `AckFetchRequest` |
| `outbound.proto` | message | `AckFetchResponse` |
| `outbound.proto` | message | `FlaschenpostPutResponse` |
| `outbound.proto` | message | `OhNodeRecord` |
| `outbound.proto` | message | `RoutingAck` |
| `outbound.proto` | message | `RevokeOhRequest` |
| `outbound.proto` | message | `RevokeOhResponse` |
| `outbound.proto` | message | `SubscribeRequest` |
| `outbound.proto` | message | `SubscribeResponse` |
| `outbound.proto` | message | `Notify` |
<!-- END GENERATED BLOCK -->
