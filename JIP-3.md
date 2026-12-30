# JIP-3: Telemetry

Specification for JAM node telemetry allowing integration into JAM Tart (Testing, Analytics and
Research Telemetry).

## Connection to telemetry server

Nodes shall provide a CLI option `--telemetry HOST:PORT`. Nodes, with said CLI option given, shall
make a TCP/IP connection to said endpoint.

## Message encoding

Data sent over the connection to the telemetry server shall consist of variable-length messages.
Each message is sent in two parts. First, the size (in bytes) of the message content is sent,
encoded as a little-endian 32-bit unsigned integer. Second, the message content itself is sent.
Note that this message encoding matches JAMNP-S.

Message content shall be encoded as per regular JAM serialization. That is, a message with fields
$a$, $b$, $c$, etc shall be encoded as $\mathcal{E}(a, b, c, ...)$. Fields of type `u8`, `u16`,
`u32`, and `u64` shall be encoded using $\mathcal{E}_1$, $\mathcal{E}_2$, $\mathcal{E}_4$, and
$\mathcal{E}_8$ respectively (ie they should use fixed-length encoding).

## Notation

In the type/message definitions below:

- Fields are identified by their type, eg `u32`, with their meaning given in parentheses when not
  self-evident.
- `[T; N]` means a fixed-length sequence of $N$ elements each of type $T$.
- `A ++ B ++ ...` means a tuple $(A, B, ...)$.
- `len++` preceding a sequence type indicates that the sequence should be explicitly prefixed by
  its length when encoding. The length should be encoded using variable-length general natural
  number serialization.

## Types

The following types are defined:

    bool = 0 (False) OR 1 (True)
    Option<T> = 0 OR (1 ++ T)
    String<N> = len++[u8] (len <= N, byte sequence must be valid UTF-8)
    Reason = String<128> (Freeform reason for eg failure of an operation, may be empty if unknown)

    Timestamp = u64 (Microseconds since the beginning of the Jam "Common Era")
    Event ID = u64

    JAM Parameters = Exactly as returned by the fetch host call defined in the GP

    Peer ID = [u8; 32] (Ed25519 public key)
    Peer Address = [u8; 16] ++ u16 (IPv6 address plus port)
    Connection Side = 0 (Local) OR 1 (Remote)

    Slot = u32
    Epoch Index = u32 (Slot / E)
    Validator Index = u16
    Core Index = u16
    Service ID = u32
    Shard Index = u16
    Tranche = u8 (Audit tranche index)

    Hash = [u8; 32]
    Header Hash = Hash
    Work-Package Hash = Hash
    Work-Report Hash = Hash
    Erasure-Root = Hash
    Segments-Root = Hash
    Ed25519 Signature = [u8; 64]

    Block Outline =
        u32 (Size in bytes) ++
        Header Hash ++
        u32 (Number of tickets) ++
        u32 (Number of preimages) ++
        u32 (Total size of preimages in bytes) ++
        u32 (Number of guarantees) ++
        u32 (Number of assurances) ++
        u32 (Number of dispute verdicts)

    Gas = u64
    Exec Cost =
        Gas (Gas used) ++
        u64 (Elapsed wall-clock time in nanoseconds)
    Is-Authorized Cost =
        Exec Cost (Total) ++
        u64 (Time taken to load and compile the code, in nanoseconds) ++
        Exec Cost (Host calls)
    Refine Cost =
        Exec Cost (Total) ++
        u64 (Time taken to load and compile the code, in nanoseconds) ++
        Exec Cost (historical_lookup calls) ++
        Exec Cost (machine/expunge calls) ++
        Exec Cost (peek/poke/pages calls) ++
        Exec Cost (invoke calls) ++
        Exec Cost (Other host calls)
    Accumulate Cost =
        u32 (Number of accumulate calls) ++
        u32 (Number of transfers processed) ++
        u32 (Number of items accumulated) ++
        Exec Cost (Total) ++
        u64 (Time taken to load and compile the code, in nanoseconds) ++
        Exec Cost (read/write calls) ++
        Exec Cost (lookup calls) ++
        Exec Cost (query/solicit/forget/provide calls) ++
        Exec Cost (info/new/upgrade/eject/supervisor calls) ++
        Exec Cost (transfer calls) ++
        Gas (Total gas charged for transfer processing by destination services) ++
        Exec Cost (Other host calls)

    Root Identifier = Segments-Root OR Work-Package Hash
    Import Spec =
        Root Identifier ++
        u16 (Export index, plus 2^15 if Root Identifier is a Work-Package Hash)
    Import Segment ID = u16 (Index in overall list of work-package imports, or for a proof page,
        2^15 plus index of a proven page)
    Work-Item Outline =
        Service ID ++
        u32 (Payload size) ++
        Gas (Refine gas limit) ++
        Gas (Accumulate gas limit) ++
        u32 (Sum of extrinsic lengths) ++
        len++[Import Spec] ++
        u16 (Number of exported segments)
    Work-Package Outline =
        u32 (Work-package size in bytes, excluding extrinsic data) ++
        Work-Package Hash ++
        Header Hash (Anchor) ++
        Slot (Lookup anchor slot) ++
        len++[Work-Package Hash] (Prerequisites) ++
        len++[Work-Item Outline]

    Work-Report Outline =
        Work-Report Hash ++
        u32 (Bundle size in bytes) ++
        Erasure-Root ++
        Segments-Root

    Guarantee Outline =
        Work-Report Hash ++
        Slot ++
        len++[Validator Index] (Guarantors)
    Guarantee Discard Reason =
        0 (Work-package reported on-chain) OR
        1 (Replaced by better guarantee) OR
        2 (Cannot be reported on-chain) OR
        3 (Too many guarantees) OR
        4 (Other)
        (Single byte)

    Verdict =
        0 (Good, ie the report is valid) OR
        1 (Bad, ie the report is invalid) OR
        2 (Wonky, ie neither a valid nor an invalid supermajority was reached)
        (Single byte)

    Announced Preimage Forget Reason =
        0 (Provided on-chain) OR
        1 (Not requested on-chain) OR
        2 (Failed to acquire preimage) OR
        3 (Too many announced preimages) OR
        4 (Bad length) OR
        5 (Other)
        (Single byte)
    Preimage Discard Reason =
        0 (Provided on-chain) OR
        1 (Not requested on-chain) OR
        2 (Too many preimages) OR
        3 (Other)
        (Single byte)

    Audit Announcement Outline =
        Header Hash (Block being audited) ++
        Tranche ++
        len++[Core Index ++ Work-Report Hash] (Reports being audited)

## Node information message

The first message sent on each connection to the telemetry server should contain information about
the connecting node:

    1 (Single byte, telemetry protocol version)
    JAM Parameters
    Header Hash (Genesis header hash)
    Peer ID
    Peer Address
    u32 (Node flags)
    String<32> (Name of node implementation, eg "PolkaJam")
    String<32> (Version of node implementation, eg "1.0")
    String<16> (Gray Paper version implemented by the node, eg "0.7.1")
    String<512> (Freeform note with additional information about the node)

The node flags field should be treated as a bitmask. The following bits are defined:

- Bit 0 (LSB): 1 means the node uses a PVM recompiler, 0 means the node uses a PVM interpreter.

All other bits should be set to 0.

## Event messages

Following the initial node information message, a message should be sent every time one of the
events defined below occurs.

For ease of implementation, "sent" events (such as "bundle sent") may be emitted once all of the
data has been queued at the QUIC level; it is not necessary to wait for the data to actually be
sent over the network or acknowledged by the peer.

### Universal fields

All event messages begin with a `Timestamp` field indicating the time of the event, followed by a
single-byte discriminator identifying the event type. For brevity, the timestamp and discriminator
are omitted in the event definitions below.

The discriminator value for each event type is given in the relevant section heading. For example,
the "connection refused" event has discriminator 20.

### Event IDs

Each event sent over a connection is implicitly given an ID:

- The first event is given ID 0.
- The event immediately following an event E is given the ID of event E plus N, where N is the
  number of dropped events if E is a "dropped" event, or 1 otherwise.

Event IDs are used to link related events. For example, the "connected out" event contains the ID
of the corresponding "connecting out" event.

## Meta events

### 0: Dropped

If, due to for example limited buffer space, a node needs to drop a contiguous series of events
before they can be transmitted over the connection to the telemetry server, the dropped events
should be replaced with a single "dropped" event:

    Timestamp (Timestamp of the last dropped event)
    u64 (Number of dropped events)

A dropped event may also be emitted as the first event on a connection, if the events emitted by
the node will not start with ID 0. In this case the number of dropped events should be set to the
ID of the following event and the timestamps should be filled with plausible values. A node may
wish to do this for example if it loses its connection to the telemetry server and then reconnects,
to avoid having to renumber events internally. Note that this is not intended to require any
special handling on the server.

Dropped events should not be common and except in the case just described are expected to only be
produced if the node or network become overloaded.

Note that each dropped event message contains _two_ `Timestamp` fields: the universal `Timestamp`
field included in all event messages, which should be taken from the _first_ dropped event, and the
`Timestamp` field defined above, which should be taken from the _last_ dropped event.

## Status events

### 10: Status

Emitted periodically (approximately every 2 seconds), to provide a summary of the node's current
state. Note that most of this information can be derived from other events.

    u32 (Total number of peers)
    u32 (Number of validator peers)
    u32 (Number of peers with a block announcement stream open)
    [u8; C] (Number of guarantees in pool, by core; C is the total number of cores)
    u32 (Number of shards in availability store)
    u64 (Total size of shards in availability store, in bytes)
    u32 (Number of preimages in pool, ready to be included in a block)
    u32 (Total size of preimages in pool, in bytes)

### 11: Best block changed

Emitted when the node's best block changes.

    Slot (New best slot)
    Header Hash (New best header hash)

### 12: Finalized block changed

Emitted when the latest finalized block (from the node's perspective) changes.

    Slot (New finalized slot)
    Header Hash (New finalized header hash)

### 13: Sync status changed

Emitted when the node's sync status changes. This status is subjective, indicating whether or not
the node believes it is sufficiently synced with the network to be able to perform all of the
duties of a validator node (authoring, guaranteeing, assuring, auditing, and so on).

    bool (Does the node believe it is sufficiently in sync with the network?)

## Networking events

These events concern JAMNP-S connections.

### 20: Connection refused

Emitted when a connection attempt from a peer is refused.

    Peer Address

### 21: Connecting in

Emitted when a connection attempt from a peer is accepted. This event should be emitted as soon as
possible. In particular it should be emitted _before_ the connection handshake completes.

    Peer Address

### 22: Connect in failed

Emitted when an incoming connection attempt fails.

    Event ID (ID of the corresponding "connecting in" event)
    Reason

### 23: Connected in

Emitted when an incoming connection attempt succeeds.

    Event ID (ID of the corresponding "connecting in" event)
    Peer ID

### 24: Connecting out

Emitted when an outgoing connection attempt is initiated.

    Peer ID
    Peer Address

### 25: Connect out failed

Emitted when an outgoing connection attempt fails.

    Event ID (ID of the corresponding "connecting out" event)
    Reason

### 26: Connected out

Emitted when an outgoing connection attempt succeeds.

    Event ID (ID of the corresponding "connecting out" event)

### 27: Disconnected

Emitted when a connection to a peer is broken.

    Peer ID
    Option<Connection Side> (Terminator of the connection, may be omitted in case of eg a timeout)
    Reason

### 28: Peer misbehaved

Emitted when a peer misbehaves. Misbehaviour is any behaviour which is objectively not compliant
with the network protocol or the GP. This includes for example sending a malformed message or an
invalid signature. This does _not_ include, for example, timing out (timeouts are subjective) or
prematurely closing a stream (this is permitted by the network protocol).

    Peer ID
    Reason

## Block authoring/importing events

These events concern the block authoring and importing pipelines. Note that some events are common
to both authoring and importing, eg "block executed".

### 40: Authoring

Emitted when authoring of a new block begins.

    Slot
    Header Hash (Of the parent block)

### 41: Authoring failed

Emitted if block authoring fails for some reason.

    Event ID (ID of the corresponding "authoring" event)
    Reason

### 42: Authored

Emitted when a new block has been authored. This should be emitted as soon the contents of the
block have been determined, ideally before accumulation is performed and the new state root is
computed (which is included only in the following block).

    Event ID (ID of the corresponding "authoring" event)
    Block Outline

### 43: Importing

Emitted when importing of a block begins. This should not be emitted by the block author; the
author should emit the "authoring" event instead.

    Slot
    Block Outline

### 44: Block verification failed

Emitted if verification of a block being imported fails for some reason. This includes if the block
is determined to be invalid, ie it does not satisfy all the validity conditions listed in the GP.
In this case, a "peer misbehaved" event should also be emitted for the peer which sent the block.

This event should never be emitted by the block author (authors should emit the "authoring failed"
event instead).

    Event ID (ID of the corresponding "importing" event)
    Reason

### 45: Block verified

Emitted once a block being imported has been verified. That is, the block satisfies all the
validity conditions listed in the GP. This should be emitted as soon as this has been determined,
ideally before accumulation is performed and the new state root is computed. This should not be
emitted by the block author (the author should emit the "authored" event instead).

    Event ID (ID of the corresponding "importing" event)

### 46: Block execution failed

Emitted if execution of a block fails after authoring/verification. This can happen if, for
example, there is a collision amongst created service IDs during accumulation.

    Event ID (ID of the corresponding "authoring" or "importing" event)
    Reason

### 47: Block executed

Emitted following successful execution of a block. This should be emitted by both the block author
and importers.

    Event ID (ID of the corresponding "authoring" or "importing" event)
    len++[Service ID ++ Accumulate Cost] (Accumulated services and the cost of their accumulate calls)

Each service should be listed at most once in the accumulated services list. The length of the
accumulated services list should not exceed 500. If more than 500 services are accumulated in a
block, the costs of the services with lowest total gas usage should be combined and reported with
service ID 0xffffffff (note that this is otherwise not a valid service ID). Ties should be broken
by combining services with greater IDs.

### 48: Dispute settled

Emitted following successful execution of a block containing dispute verdicts, once for each verdict
in the block. This should be emitted by both the block author and importers. The culprits and faults
are those included in the same block as the verdict.

    Event ID (ID of the corresponding "authoring" or "importing" event)
    Work-Report Hash
    Verdict
    len++[Validator Index] (Culprits, ie guarantors of a report judged invalid)
    len++[Validator Index] (Faults, ie validators whose judgement contradicts the verdict)

## Block distribution events

These events concern announcement and transfer of blocks between peers.

### 60: Block announcement stream opened

Emitted when a block announcement stream (UP 0) is opened.

    Peer ID
    Connection Side (The side that opened the stream)

### 61: Block announcement stream closed

Emitted when a block announcement stream (UP 0) is closed. This need not be emitted if the stream
is closed due to disconnection.

    Event ID (ID of the corresponding "block announcement stream opened" event)
    Connection Side (The side that closed the stream)
    Reason

### 62: Block announced

Emitted when a block announcement is sent to or received from a peer (UP 0).

    Peer ID
    Connection Side (Announcer)
    Slot
    Header Hash

### 63: Sending block request

Emitted when a node begins sending a block request to a peer (CE 128).

    Peer ID (Recipient)
    Header Hash
    0 (Ascending exclusive) OR 1 (Descending inclusive) (Direction, single byte)
    u32 (Maximum number of blocks)

### 64: Receiving block request

Emitted by the recipient when a node begins sending a block request (CE 128).

    Peer ID (Sender)

### 65: Block request failed

Emitted when a block request (CE 128) fails.

    Event ID (ID of the corresponding "sending block request" or "receiving block request" event)
    Reason

### 66: Block request sent

Emitted once a block request has been sent to a peer (CE 128). This should be emitted after the
intial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending block request" event)

### 67: Block request received

Emitted once a block request has been received from a peer (CE 128).

    Event ID (ID of the corresponding "receiving block request" event)
    Header Hash
    0 (Ascending exclusive) OR 1 (Descending inclusive) (Direction, single byte)
    u32 (Maximum number of blocks)

### 68: Block transferred

Emitted when a block has been fully sent to or received from a peer (CE 128).

In the case of a received block, this event may be emitted before any checks are performed. If the
block is found to be invalid or to not match the request, a "peer misbehaved" event should be
emitted; emitting a "block request failed" event is optional.

    Event ID (ID of the corresponding "sending block request" or "receiving block request" event)
    Slot
    Block Outline
    bool (Last block for the request?)

## Safrole ticket events

These events concern generation and distribution of tickets for the Safrole lottery.

### 80: Generating tickets

Emitted when generation of a new set of Safrole tickets begins.

    Epoch Index (The epoch the tickets are to be used in)

### 81: Ticket generation failed

Emitted if Safrole ticket generation fails.

    Event ID (ID of the corresponding "generating tickets" event)
    Reason

### 82: Tickets generated

Emitted once a set of Safrole tickets has been generated.

    Event ID (ID of the corresponding "generating tickets" event)
    len++[[u8; 32]] (Ticket VRF outputs, index is attempt number)

### 83: Ticket transfer failed

Emitted when a Safrole ticket send or receive fails (CE 131/132).

    Peer ID
    Connection Side (Sender)
    bool (Was CE 132 used?)
    Reason

### 84: Ticket transferred

Emitted when a Safrole ticket is sent to or received from a peer (CE 131/132).

In the case of a received ticket, this should be emitted before the ticket is checked. If the
ticket is found to be invalid, a "peer misbehaved" event should be emitted.

    Peer ID
    Connection Side (Sender)
    bool (Was CE 132 used?)
    Epoch Index (The epoch the ticket is to be used in)
    0 OR 1 (Single byte, ticket attempt number)
    [u8; 32] (VRF output)

## Guaranteeing events

These events concern the guaranteeing pipeline and guarantee pool.

### 90: Work-package submission

Emitted when a builder opens a stream to submit a work-package (CE 133/146). This should be emitted
as soon as the stream is opened, before the work-package is read from the stream.

    Peer ID (Builder)
    bool (Using CE 146?)

### 91: Work-package being shared

Emitted by the secondary guarantor when a work-package sharing stream is opened (CE 134). This
should be emitted as soon as the stream is opened, before any messages are read from the stream.

    Peer ID (Primary guarantor)

### 92: Work-package failed

Emitted if receiving a work-package from a builder or another guarantor fails, or processing of a
received work-package fails. This may be emitted at any point in the guarantor pipeline.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)
    Reason

### 93: Duplicate work-package

Emitted when a "duplicate" work-package is received from a builder or shared by another guarantor
(CE 133/134). A duplicate work-package is one that exactly matches (same hash) a previously
received work-package. This event may be emitted at any point in the guarantor pipeline. In
particular, it may be emitted instead of a "work-package received" event. An efficient
implementation should check for duplicates early on to avoid wasted effort!

In the case of a duplicate work-package received from a builder, no further events should be
emitted referencing the submission.

In the case of a duplicate work-package shared by another guarantor, only one more event should be
emitted referencing the "work-package being shared" event: either a "work-package failed" event
indicating failure or a "work-report signature sent" event indicating success.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)
    Core Index
    Work-Package Hash

### 94: Work-package received

Emitted once a work-package has been received from a builder or a primary guarantor (CE 133/134).
This should be emitted _before_ authorization is checked, and ideally before the extrinsic data and
imports are received/fetched.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)
    Core Index
    Work-Package Outline

### 95: Authorized

Emitted once basic validity checks have been performed on a received work-package, including the
authorization check. This should be emitted by both primary (received the work-package from a
builder) and secondary (received the work-package from a primary) guarantors.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)
    Is-Authorized Cost

### 96: Extrinsic data received

Emitted once the extrinsic data for a work-package has been received from a builder or a primary
guarantor (CE 133/134) and verified as consistent with the extrinsic hashes in the work-package.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)

### 97: Imports received

Emitted once all the imports for a work-package have been fetched/received and verified.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)

### 98: Sharing work-package

Emitted by the primary guarantor when a work-package sharing stream is opened (CE 134).

    Event ID (ID of the corresponding "work-package submission" event)
    Peer ID (Secondary guarantor)

### 99: Work-package sharing failed

Emitted if sharing a work-package with another guarantor fails (CE 134). Possible failures include
failure to send the bundle, failure to receive a work-report signature, or receipt of an invalid
work-report signature (in this case, a "peer misbehaved" event should also be emitted for the
secondary guarantor). This event should only be emitted by the primary guarantor; the secondary
guarantor should emit the "work-package failed" event on failure.

    Event ID (ID of the corresponding "work-package submission" event)
    Peer ID (Secondary guarantor)
    Reason

### 100: Bundle sent

Emitted by the primary guarantor once a work-package bundle has been sent to a secondary guarantor
(CE 134).

    Event ID (ID of the corresponding "work-package submission" event)
    Peer ID (Secondary guarantor)

### 101: Refined

Emitted once a work-package has been refined locally. This should be emitted by both primary and
secondary guarantors.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)
    len++[Refine Cost] (Cost of refine call for each work item)

### 102: Work-report built

Emitted once a work-report has been built for a work-package. This should be emitted by both
primary and secondary guarantors.

    Event ID (ID of the corresponding "work-package submission" or "work-package being shared" event)
    Work-Report Outline

### 103: Work-report signature sent

Emitted once a work-report signature for a shared work-package has been sent to the primary
guarantor (CE 134). This is the final event in the guaranteeing pipeline for secondary guarantors.

    Event ID (ID of the corresponding "work-package being shared" event)

### 104: Work-report signature received

Emitted by the primary guarantor once a valid work-report signature has been received from a
secondary guarantor (CE 134). If an invalid work-report signature is received, a "work-package
sharing failed" event should be emitted instead, as well as a "peer misbehaved" event.

    Event ID (ID of the corresponding "work-package submission" event)
    Peer ID (Secondary guarantor)

### 105: Guarantee built

Emitted by the primary guarantor once a work-report guarantee has been built. If a secondary
guarantor is slow to send their signature, this event may be emitted twice: once for the guarantee
with just two signatures, and again for the guarantee with all three signatures.

    Event ID (ID of the corresponding "work-package submission" event)
    Guarantee Outline

### 106: Sending guarantee

Emitted when a guarantor begins sending a work-report guarantee to another validator, for potential
inclusion in a block (CE 135). This should reference the "guarantee built" event corresponding to
the guarantee that is being sent.

    Event ID (ID of the corresponding "guarantee built" event)
    Peer ID (Recipient)

### 107: Guarantee send failed

Emitted if sending a work-report guarantee fails (CE 135).

    Event ID (ID of the corresponding "sending guarantee" event)
    Reason

### 108: Guarantee sent

Emitted if sending a work-report guarantee succeeds (CE 135).

    Event ID (ID of the corresponding "sending guarantee" event)

### 109: Guarantees distributed

Emitted by the primary guarantor once they have finished distributing the work-report guarantee(s).
This is the final event in the guaranteeing pipeline for primary guarantors.

This event may be emitted even if the guarantor was not successful in sending the guarantee(s) to
any other validator, although the guarantor may prefer to emit a "work-package failed" event in
that case.

    Event ID (ID of the corresponding "work-package submission" event)

### 110: Receiving guarantee

Emitted by the recipient when a guarantor begins sending a work-report guarantee (CE 135).

    Peer ID (Sender)

### 111: Guarantee receive failed

Emitted if receiving a work-report guarantee fails (CE 135).

    Event ID (ID of the corresponding "receiving guarantee" event)
    Reason

### 112: Guarantee received

Emitted if receiving a work-report guarantee succeeds (CE 135). This should be emitted before the
guarantee is checked. If the guarantee is found to be invalid, a "peer misbehaved" event should be
emitted.

    Event ID (ID of the corresponding "receiving guarantee" event)
    Guarantee Outline

### 113: Guarantee discarded

Emitted when a guarantee is discarded from the local guarantee pool.

    Guarantee Outline
    Guarantee Discard Reason

## Availability distribution events

These events concern availability shard and assurance distribution.

### 120: Sending shard request

Emitted when an assurer begins sending a shard request to a guarantor (CE 137).

    Peer ID (Guarantor)
    Erasure-Root
    Shard Index

### 121: Receiving shard request

Emitted by the recipient when an assurer begins sending a shard request (CE 137).

    Peer ID (Assurer)

### 122: Shard request failed

Emitted when a shard request fails (CE 137). This should be emitted by both sides, ie the assurer
and the guarantor.

    Event ID (ID of the corresponding "sending shard request" or "receiving shard request" event)
    Reason

### 123: Shard request sent

Emitted once a shard request has been sent to a guarantor (CE 137). This should be emitted after
the initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending shard request" event)

### 124: Shard request received

Emitted once a shard request has been received from an assurer (CE 137).

    Event ID (ID of the corresponding "receiving shard request" event)
    Erasure-Root
    Shard Index

### 125: Shards transferred

Emitted when a shard request completes successfully (CE 137). This should be emitted by both sides,
ie the assurer and the guarantor.

    Event ID (ID of the corresponding "sending shard request" or "receiving shard request" event)

### 126: Distributing assurance

Emitted when an assurer begins distributing an assurance to other validators, for potential
inclusion in a block.

    Header Hash (Assurance anchor)
    [u8; ceil(C / 8)] (Availability bitfield; one bit per core, C is the total number of cores)

### 127: Assurance send failed

Emitted when an assurer fails to send an assurance to another validator (CE 141).

    Event ID (ID of the corresponding "distributing assurance" event)
    Peer ID (Recipient)
    Reason

### 128: Assurance sent

Emitted by assurers after sending an assurance to another validator (CE 141).

    Event ID (ID of the corresponding "distributing assurance" event)
    Peer ID (Recipient)

### 129: Assurance distributed

Emitted once an assurer has finished distributing an assurance.

This event should be emitted even if the assurer was not successful in sending the assurance to any
other validator. The success of the distribution should be determined by the "assurance send
failed" and "assurance sent" events emitted by the assurer, as well as the "assurance receive
failed" and "assurance received" events emitted by the recipient validators.

    Event ID (ID of the corresponding "distributing assurance" event)

### 130: Assurance receive failed

Emitted when a validator fails to receive an assurance from a peer (CE 141).

    Peer ID (Sender)
    Reason

### 131: Assurance received

Emitted when an assurance is received from a peer (CE 141). This should be emitted as soon as the
assurance is received, before checking if it is valid. If the assurance is found to be invalid, a
"peer misbehaved" event should be emitted.

    Peer ID (Sender)
    Header Hash (Assurance anchor)

## Bundle recovery events

These events concern recovery of work-package bundles for auditing.

### 140: Sending bundle shard request

Emitted when an auditor begins sending a bundle shard request to an assurer (CE 138).

    Event ID (ID of the corresponding "auditing report" event)
    Peer ID (Assurer)
    Shard Index

### 141: Receiving bundle shard request

Emitted by the recipient when an auditor begins sending a bundle shard request (CE 138).

    Peer ID (Auditor)

### 142: Bundle shard request failed

Emitted when a bundle shard request fails (CE 138). This should be emitted by both sides, ie the
auditor and the assurer.

    Event ID (ID of the corresponding "sending bundle shard request" or "receiving bundle shard request" event)
    Reason

### 143: Bundle shard request sent

Emitted once a bundle shard request has been sent to an assurer (CE 138). This should be emitted
after the initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending bundle shard request" event)

### 144: Bundle shard request received

Emitted once a bundle shard request has been received from an auditor (CE 138).

    Event ID (ID of the corresponding "receiving bundle shard request" event)
    Erasure-Root
    Shard Index

### 145: Bundle shard transferred

Emitted when a bundle shard request completes successfully (CE 138). This should be emitted by both
sides, ie the auditor and the assurer.

    Event ID (ID of the corresponding "sending bundle shard request" or "receiving bundle shard request" event)

### 146: Reconstructing bundle

Emitted when reconstruction of a bundle from shards received from assurers begins.

    Event ID (ID of the corresponding "auditing report" event)
    bool (Is this a trivial reconstruction, using only original-data shards?)

### 147: Bundle reconstructed

Emitted once a bundle has been successfully reconstructed from shards.

    Event ID (ID of the corresponding "auditing report" event)

### 148: Sending bundle request

Emitted when an auditor begins sending a bundle request to a guarantor (CE 147).

    Event ID (ID of the corresponding "auditing report" event)
    Peer ID (Guarantor)

### 149: Receiving bundle request

Emitted by the recipient when an auditor begins sending a bundle request (CE 147).

    Peer ID (Auditor)

### 150: Bundle request failed

Emitted when a bundle request fails (CE 147). This should be emitted by both sides, ie the auditor
and the guarantor.

    Event ID (ID of the corresponding "sending bundle request" or "receiving bundle request" event)
    Reason

### 151: Bundle request sent

Emitted once a bundle request has been sent to a guarantor (CE 147). This should be emitted after
the initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending bundle request" event)

### 152: Bundle request received

Emitted once a bundle request has been received from an auditor (CE 147).

    Event ID (ID of the corresponding "receiving bundle request" event)
    Erasure-Root

### 153: Bundle transferred

Emitted when a bundle request completes successfully (CE 147). This should be emitted by both
sides, ie the auditor and the guarantor.

    Event ID (ID of the corresponding "sending bundle request" or "receiving bundle request" event)

## Segment recovery events

These events concern recovery of segments exported by work-packages. Segments are recovered by
primary guarantors, hence these events reference "work-package submission" events.

### 160: Work-package hash mapped

Emitted when a work-package hash is mapped to a segments-root for the purpose of segment recovery.

    Event ID (ID of the corresponding "work-package submission" event)
    Work-Package Hash
    Segments-Root

### 161: Segments-root mapped

Emitted when a segments-root is mapped to an erasure-root for the purpose of segment recovery.

    Event ID (ID of the corresponding "work-package submission" event)
    Segments-Root
    Erasure-Root

### 162: Sending segment shard request

Emitted when a guarantor begins sending a segment shard request to an assurer (CE 139/140).

    Event ID (ID of the corresponding "work-package submission" event)
    Peer ID (Assurer)
    bool (Using CE 140?)
    len++[Import Segment ID ++ Shard Index] (Segment shards being requested)

### 163: Receiving segment shard request

Emitted by the recipient when a node begins sending a segment shard request (CE 139/140).

    Peer ID (Sender)
    bool (Using CE 140?)

### 164: Segment shard request failed

Emitted when a segment shard request fails (CE 139/140). This should be emitted by both sides.

    Event ID (ID of the corresponding "sending segment shard request" or "receiving segment shard request" event)
    Reason

### 165: Segment shard request sent

Emitted once a segment shard request has been sent to an assurer (CE 139/140). This should be
emitted after the initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending segment shard request" event)

### 166: Segment shard request received

Emitted once a segment shard request has been received (CE 139/140).

    Event ID (ID of the corresponding "receiving segment shard request" event)
    u16 (Number of segment shards requested)

### 167: Segment shards transferred

Emitted when a segment shard request completes successfully (CE 139/140). This should be emitted by
both sides.

    Event ID (ID of the corresponding "sending segment shard request" or "receiving segment shard request" event)

### 168: Reconstructing segments

Emitted when reconstruction of a set of segments from shards received from assurers begins.

    Event ID (ID of the corresponding "work-package submission" event)
    len++[Import Segment ID] (Segments being reconstructed)
    bool (Is this a trivial reconstruction, using only original-data shards?)

### 169: Segment reconstruction failed

Emitted if reconstruction of a set of segments fails.

    Event ID (ID of the corresponding "reconstructing segments" event)
    Reason

### 170: Segments reconstructed

Emitted once a set of segments has been successfully reconstructed from shards.

    Event ID (ID of the corresponding "reconstructing segments" event)

### 171: Segment verification failed

Emitted if, following reconstruction of a segment and its proof page, extraction or verification of
the segment proof fails. This should only be possible in two cases:

- CE 139 was used to fetch some of the segment shards. CE 139 responses are not justified;
  requesters cannot verify that returned shards are consistent with their erasure-roots.
- The erasure-root or segments-root is incorrect. This implies an invalid work-report for the
  exporting work-package.

For efficiency, multiple segments may be reported in a single event.

    Event ID (ID of the corresponding "work-package submission" event)
    len++[u16] (Indices of the failed segments in the import list)
    Reason

### 172: Segments verified

Emitted once a reconstructed segment has been successfully verified against the corresponding
segments-root. For efficiency, multiple segments may be reported in a single event.

    Event ID (ID of the corresponding "work-package submission" event)
    len++[u16] (Indices of the verified segments in the import list)

### 173: Sending segment request

Emitted when a guarantor begins sending a segment request to a previous guarantor (CE 148). Note
that proof pages need not (and in fact cannot) be requested using this protocol, hence the use of
`u16` rather than `Import Segment ID` to identify each requested segment.

    Event ID (ID of the corresponding "work-package submission" event)
    Peer ID (Previous guarantor)
    len++[u16] (Indices of requested segments in overall list of work-package imports)

### 174: Receiving segment request

Emitted by the recipient when a guarantor begins sending a segment request (CE 148).

    Peer ID (Guarantor)

### 175: Segment request failed

Emitted when a segment request fails (CE 148). This should be emitted by both sides.

    Event ID (ID of the corresponding "sending segment request" or "receiving segment request" event)
    Reason

### 176: Segment request sent

Emitted once a segment request has been sent to a previous guarantor (CE 148). This should be
emitted after the initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending segment request" event)

### 177: Segment request received

Emitted once a segment request has been received from a guarantor (CE 148).

    Event ID (ID of the corresponding "receiving segment request" event)
    u16 (Number of segments requested)

### 178: Segments transferred

Emitted when a segment request completes successfully (CE 148). This should be emitted by both
sides.

    Event ID (ID of the corresponding "sending segment request" or "receiving segment request" event)

## Preimage distribution events

These events concern distribution of preimages for inclusion in blocks.

### 190: Preimage announcement failed

Emitted when a preimage announcement fails (CE 142).

    Peer ID
    Connection Side (Announcer)
    Reason

### 191: Preimage announced

Emitted when a preimage announcement is sent to or received from a peer (CE 142).

    Peer ID
    Connection Side (Announcer)
    Service ID (Requesting service)
    Hash
    u32 (Preimage length)

### 192: Announced preimage forgotten

Emitted when a preimage announced by a peer is forgotten about. This event should not be emitted
for preimages the node managed to acquire (if such a preimage is discarded, a "preimage discarded"
event should be emitted instead).

    Service ID (Requesting service)
    Hash
    u32 (Preimage length)
    Announced Preimage Forget Reason

### 193: Sending preimage request

Emitted when a validator begins sending a preimage request to a peer (CE 143).

    Peer ID (Recipient)
    Hash

### 194: Receiving preimage request

Emitted by the recipient when a validator begins sending a preimage request (CE 143).

    Peer ID (Sender)

### 195: Preimage request failed

Emitted when a preimage request (CE 143) fails.

    Event ID (ID of the corresponding "sending preimage request" or "receiving preimage request" event)
    Reason

### 196: Preimage request sent

Emitted once a preimage request has been sent to a peer (CE 143). This should be emitted after the
initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending preimage request" event)

### 197: Preimage request received

Emitted once a preimage request has been received from a peer (CE 143).

    Event ID (ID of the corresponding "receiving preimage request" event)
    Hash

### 198: Preimage transferred

Emitted when a preimage has been fully sent to or received from a peer (CE 143).

    Event ID (ID of the corresponding "sending preimage request" or "receiving preimage request" event)
    u32 (Preimage length)

### 199: Preimage discarded

Emitted when a preimage is discarded from the local preimage pool.

Note that in the case where the preimage was requested by multiple services, there may not be a
unique discard reason. For example, the preimage may have been provided to one service, while
another service may have stopped requesting it. In this case, either reason may be reported.

    Hash
    u32 (Preimage length)
    Preimage Discard Reason

## Auditing events

These events concern the auditing of work-reports. Note that the bundle recovery events (140-153)
are also emitted as part of auditing, and reference the "auditing report" event for the report being
audited.

### 200: Available reports listed

Emitted once the node has determined the set of work-reports that became available in a block, and
which therefore need auditing.

    Header Hash (Block in which the reports became available)
    u16 (Number of reports available for auditing)

### 201: Available report listing failed

Emitted when the node fails to determine the set of work-reports available for auditing in a block.
No reports from the block are audited in this case.

    Header Hash
    Reason

### 202: Report approved

Emitted once the node has audit checked and approved a report, or seen positive judgements from more
than one third of the validators. The latter case should only be emitted if the node has not audit
checked the report, since a node's own check result always takes precedence over peers' votes.

    Work-Report Hash
    u16 (Number of positive judgements seen)

### 203: Block audited

Emitted when the node considers every report in a block to be audited, and so is willing to vote for
the block in finality.

    Header Hash

### 204: Report forgotten

Emitted when the node stops tracking a work-report for auditing purposes.

    Work-Report Hash
    Reason

### 205: Block forgotten

Emitted when the node stops tracking a block for auditing purposes. The totals below are the final
figures for the block, and include the announcements and judgements received since the last
"announcements received" and "judgements received" events.

    Header Hash
    Reason
    u32 (Total audit announcements received for the block)
    u32 (Total judgements received for reports in the block)

### 210: Sending work-report request

Emitted when an auditor begins sending a work-report request to another auditor (CE 136).

    Peer ID (Recipient)
    Work-Report Hash

### 211: Receiving work-report request

Emitted by the recipient when an auditor begins sending a work-report request (CE 136).

    Peer ID (Sender)

### 212: Work-report request failed

Emitted when a work-report request fails (CE 136). This should be emitted by both sides, ie the
requesting and the responding auditor.

    Event ID (ID of the corresponding "sending work-report request" or "receiving work-report request" event)
    Reason

### 213: Work-report request sent

Emitted once a work-report request has been sent to another auditor (CE 136). This should be emitted
after the initial message containing the request details has been transmitted.

    Event ID (ID of the corresponding "sending work-report request" event)

### 214: Work-report request received

Emitted once a work-report request has been received from another auditor (CE 136).

    Event ID (ID of the corresponding "receiving work-report request" event)
    Work-Report Hash

### 215: Work-report transferred

Emitted when a work-report has been fully sent to or received from another auditor (CE 136). This
should be emitted by both sides.

In the case of a received work-report, this event may be emitted before any checks are performed. If
the report is found to be invalid or to not match the request, a "peer misbehaved" event should be
emitted.

    Event ID (ID of the corresponding "sending work-report request" or "receiving work-report request" event)
    Work-Report Outline

### 220: Distributing announcement

Emitted when the node begins distributing an audit announcement to the other validators (CE 144).

    Audit Announcement Outline

### 221: Announcement send failed

Emitted when the node fails to send an audit announcement to another validator (CE 144).

    Event ID (ID of the corresponding "distributing announcement" event)
    Peer ID (Recipient)
    Reason

### 222: Announcement distributed

Emitted once the node has finished distributing an audit announcement. No event is emitted for the
individual recipients on success; the recipients that the announcement could not be sent to are
given by the "announcement send failed" events.

    Event ID (ID of the corresponding "distributing announcement" event)
    u16 (Number of validators the announcement was sent to)

### 223: Announcement receive failed

Emitted when the node fails to receive an audit announcement from a peer (CE 144).

    Peer ID (Sender)
    Reason

### 224: Announcements received

Emitted each time the total number of audit announcements received for a block (CE 144) passes a
multiple of 100. Each announcement counts as one, regardless of the number of cores it covers.
Announcements are counted as they are received, before they are checked for validity. Individual
announcements are not reported, as with a large validator set they would dominate the event stream.

The final total for a block is given by the "block forgotten" event.

    Header Hash (Block the announcements are for)
    u32 (Total announcements received for the block)

### 230: Audit tranches assigned

Emitted once the node has determined, for each core, the tranche in which it is assigned to audit
that core's report for a block. This should be emitted once per block.

    Header Hash (Block being audited)
    [Tranche; C] (Assigned tranche for each core; C is the total number of cores)

### 231: Initial tranche selected

Emitted once the node has determined which reports it must audit in tranche 0 for a block. Cores
with no available report are not included, so the length of the list is the number of non-empty
reports selected.

    Header Hash (Block being audited)
    len++[Core Index ++ Work-Report Hash] (Reports selected for auditing)

### 232: Later tranche required

Emitted when the node determines that it must audit a report in a later tranche, because validators
that announced the report did not publish judgements for it in time.

    Work-Report Hash
    Tranche (Tranche in which the node will audit the report)
    Validator Index (the validator that no-showed)

### 233: Auditing report

Emitted when the node begins auditing a report, before recovery of the work-package bundle begins.

    Header Hash (Block being audited)
    Work-Report Hash

### 234: Audit check completed

Emitted once an audit check has completed, ie the work-report has been recomputed and its results
compared with those in the report being audited.

    Event ID (ID of the corresponding "auditing report" event)
    bool (Audit-check result, ie is the report valid?)

### 235: Audit check failed

Emitted when an audit check cannot be completed, for example because the work-package bundle could
not be recovered. No judgement is created in this case.

    Event ID (ID of the corresponding "auditing report" event)
    Reason

### 236: Dispute started

Emitted when the node receives a negative judgement that triggers a new dispute.

    Work-Report Hash
    Peer Id (Signer of the judgement that triggered the dispute)

### 237: Dispute data pruned

Emitted when the node discards the judgements and any other data it was keeping for a dispute.
This presupposes that the dispute's result has been determined and its state included in a
finalized chain block.

    Work-Report Hash

### 240: Judgement created

Emitted once the node has built and signed its own judgement for a report, before it begins
distributing it. The report and the judged validity are given by the referenced event.

    Event ID (ID of the corresponding "audit check completed" event)

### 241: Distributing judgement

Emitted when the node begins distributing its own judgement to the other validators (CE 145).

    Event ID (ID of the corresponding "judgement created" event)

### 242: Judgement send failed

Emitted when the node fails to send a judgement to another validator (CE 145).

    Event ID (ID of the corresponding "distributing judgement" event)
    Peer ID (Recipient)
    Reason

### 243: Judgement distributed

Emitted once the node has finished distributing a judgement. No event is emitted for the individual
recipients on success; the recipients that the judgement could not be sent to are given by the
"judgement send failed" events.

    Event ID (ID of the corresponding "distributing judgement" event)
    u16 (Number of validators the judgement was sent to)

### 244: Judgement receive failed

Emitted when the node fails to receive a judgement from a peer (CE 145).

    Peer ID (Sender)
    Reason

### 245: Judgements received

Emitted each time the total number of judgements received for the reports in a block (CE 145) passes
a multiple of 100, on the same basis as the "announcements received" event. Judgements for reports
the node is not tracking are not counted; they are reported by the "judgement for unknown report"
event. Note that the judgements collected for a particular report are reported by the "report
approved" and "dispute started" events.

    Header Hash (Block containing the reports the judgements are for)
    u32 (Total judgements received for reports in the block)

### 246: Judgement for unknown report

Emitted when a judgement received from a peer refers to a work-report that the node is not tracking
for auditing (CE 145).

    Peer ID (Sender)
    Validator Index (Judge)
    Work-Report Hash

## Finality events

TODO.
