# JIP-7: Compact state proofs

A compact Merkle proof for the JAM state trie. Together with a set of state keys, each with its
value or marked absent, it proves those keys as given against a trusted state root.

## Motivation

A verifier that trusts a block's state root may need to check a small set of state values without
trusting the prover that provides them. Existing whole-node proofs, such as the CE 129 range proof,
work well for state synchronisation but are inefficient for a few unrelated keys. They ship
redundant branch data, repeat common trie paths across requests, and require rebuilding a partial
trie during verification.

The proof defined here is designed for this smaller, selective access pattern. The requested keys
and values travel beside the proof, not inside it. The proof holds only the trie structure, the
hashes of the subtrees it does not open, and the few leaves the verifier needs but did not ask
for. The verifier rebuilds every other subtree from the requested keys and values.

One proof covers multiple keys and ranges, and proves both presence and absence. It is verified in
a single pass with a stack. For a range, its size grows with the depth of the trie, not with the
number of keys in the range.

The proof format is independent of the transport that carries it.

## Terms

The state trie is defined by the state Merklization appendix of the Gray Paper (GP). This
document uses the following terms for the state trie:

- The _path to a node_ is the sequence of bits walked from the root to reach it: `0` to the left
  child, `1` to the right child. The path to the root is empty, and the _depth of a node_ is the
  length of its path.
- The _hash of a node_ is the blake2b-256 hash of the node's encoding as per the GP. The GP calls
  this hash the identity of the (sub-)trie; this document calls it the hash. The hash of an empty
  subtree is the zero hash.
- A key _lies under_ a node when the path to the node is a prefix of the key, that is, when the key
  belongs to the subtree rooted at the node. The term applies to any key of 248 bits, whether or
  not it is in the state.
- _Rebuilding a subtree_ at depth $d$ from a set of (key, value) pairs means applying the GP's
  function $M$ to those pairs from bit $d$ onwards. The leaf node of a pair is the GP's $L(k, v)$.
  The recursion is at most $248 - d$ levels deep; an implementation may use an explicit stack.

This document uses the following terms for proofs:

- The _proven keys_ are the keys that a verifier checks against a proof, unique and ascending.
  Each proven key is either an entry or an absent key.
- An _entry_ is a proven key given with a value: a (key, value) pair that the verifier checks is
  in the state.
- An _absent key_ is a proven key given without a value: a key that the verifier checks is not in
  the state. An absent key is not an entry.

The prover holds the state and builds the proof. The proof never carries the key or the value of
an entry.

The verifier holds a trusted state root. It checks the proven keys against that root with the
proof, as defined under [Verification](#verification). This document defines the proven keys as
an input of the verifier, not how they are encoded or where the verifier gets them.

## Partial tree

A partial tree is a part of the state trie that contains the root of the state trie and, for every
other node in it, the node's parent.
Compact proof and key values to be proven allows rebuilding such partial tree, proving the compact
proof is done by checking such process will result in the expected root hash. And the partial tree
covers all accesses done on the state.
In the compact proof, each node of the corresponding partial tree has one of four tags:

| Tag | Name | Meaning | The proof ships |
|---|---|---|---|
| `B` | expanded branch | a branch whose two children are in the partial tree | nothing |
| `H` | hashed subtree | a non-empty subtree that is not opened | its hash |
| `K` | known subtree | a subtree that is not opened, under which every state key is the key of an entry | nothing |
| `R` | raw leaf | a leaf whose key is not the key of an entry | key suffix; value or value hash |

A `K` under which no state key lies is an empty subtree. The verifier computes the hash of a `K` by
rebuilding it from the entries under it.

Together with the entries, a partial tree proves that:

- every entry is in the state: its key is present and holds its value;
- a key under a `K` is absent from the state unless it is the key of an entry;
- the key of every `R` is present and holds its value, or a value with the shipped hash;
- a key under an `R` is absent from the state unless it is the key of the `R`.

It proves nothing about a key under an `H`.

## Encoding

The encoded proof consists of a version octet, the length of the tags section, the tags section,
and the data section:

```
proof      = version tags_len tags data
version    = 0x01
tags_len   = the number of tags, as LE encoded u32
tags       = subtree, then zero bits up to the next octet boundary
subtree    = B subtree subtree | H | K | R encoded on two bits.
hashes_len = the number of hashes, as LE encoded u32
hashes     = for each H, in tag order, its item
raws       = for each R, in tag order, its item
H item     = the 32-octet hash of the node
R item     = key_suffix form_octet form_data
key_suffix = the last 248 - d bits of the key, d being the depth of the R, preceded by zero bits
             up to a whole number of octets
```

The `version` octet identifies the encoding defined here, version 1. Later revisions of this
document may define further versions.

The `tags_len` field holds the number of tags in `tags` section as Lesser Endian 32 byte value.
With it, the verifier finds the `hashes_len` section without reading
the tags first.

The `hashes_len` is similar but with 32 byte hash instead of 2bit packed tag.

The `tags` section lists the nodes of the partial tree in pre-order: a `B` is followed by the tags
of its left subtree and then those of its right subtree. This order is called tag order, and the
`data` section follows it.

Each tag is two bits:

| Tag | Code |
|---|---|
| `B` | `00` |
| `H` | `01` |
| `K` | `10` |
| `R` | `11` |

Tags are packed from the most significant bits of each octet down. The first tag thus occupies bits
7 and 6 of the first octet of the `tags` section.

The `tags` section starts with one subtree open. Each `H`, `K` or `R` closes one, while each `B`
closes one and opens two more. The section ends when none remain open.

The `hashes` and `raws` section holds one item for each `H` and each `R`, in tag order. A `B` or a `K` has no
item. The verifier reads an item when it reads the item's tag, so it reads the tags and the data
in a single pass.

The item of an `H` is the hash of the node it stands for. If the node is a left child, its hash is
encoded as the GP's branch encoding stores it: with bit 7 of octet 0 cleared.

The item of an `R` holds its key suffix, a form octet, and the form data, in this order.

The key suffix of an `R` at depth $d$ holds the last $248 - d$ bits of its key. The first $d$ bits
of the key are the path to the `R`, so the key is that path followed by these bits. The suffix
takes $\lceil (248 - d) / 8 \rceil$ octets. Zero bits precede it to fill its first octet, so that
its last bit is the last bit of its last octet. The suffix thus lines up with the octets of the
key: it is octets $\lfloor d / 8 \rfloor$ to 30 of the key, with the bits of the path cleared.

The form octet says what the form data is:

| Form octet | Data |
|---|---|
| `0` to `32` | the value itself, of that many octets |
| `33` | the 32-octet hash of the value, which is longer than 32 octets |

These are the two possible contents of a GP leaf node: the value itself when it has at most 32
octets, the hash of the value otherwise. Form octets from `34` to `255` are invalid.

The `raws` section has no length of its own. The size of each item follows from its tag and,
for an `R`, the depth of the tag and the form octet. The section ends where the proof ends.

## Canonical form

A verifier must report a proof whose version octet is not 0 as having an unknown version. This is a
distinct error from an invalid proof, so that a verifier can tell a later version from a corrupt
proof.

A verifier must reject a proof of version 0 if any of the following holds:

1. A `R` cannot contains the key of one of the proven entries.
2. A padding bit of the `tags` section is set.
3. A `B` is at depth 248 or deeper.
4. A `B` has two `H` children, or two `K` children.
5. An `H` carries the zero hash.
6. An `H` that is a left child has bit 7 of octet 0 of its hash set.
7. A padding bit of a key suffix is set.
8. A form octet is greater than 33.
9. The proof is shorter or longer than its version octet, `tags_len`, `tags`, `hashes_len`, `hashes` section and raws items
   require.
10.  A `R` must contain at least one entries with a missing value.

Rule 4 rejects branches that the construction rules of
[Appendix A](#appendix-a-building-a-proof-for-a-query) never produce:

- two `H`: construction rule 2 opens a branch only for a key that lies under one of its children,
  and that child is then not an `H`;
- two `K`: construction rule 1 makes such a branch a `K` itself.

For rule 5, the empty tree never need encoding, if it is the root, there will be just zero tags in the proof, otherwhise, the
empty `H` is just `K` with no entries under.

If rule 1, is false then `R` should be a `K` and a missing key in `R` partial key can be obtain by partial tree build from `K`. So rule 1 is necessary for unique proof representation.

If rule 10, is false then the partial key of `R` is not needed and we only need to use a `H`. So rule 10 is necessery for unique proof representation.

These rules give every partial tree exactly one encoding.

The verifier does check that the partial tree is the smallest one for its entry keys.
However a proof for a given entry set can be use to prove larger entry sets, given a
key is the key of  an `R`, or a key with its path ending under a `K`.

A verifier may bound the size of the proofs it accepts.

## Verification

The verifier takes three inputs: the proof, a trusted state root, and the proven keys. While
reading the tags in order, it keeps the path to the current node and a stack of open branches,
those whose right child is still to come. Each slot of the stack is empty or holds a left child's
tag and hash.

Reading a `B` opens a branch: a slot is pushed and the left child is read next. When a node
completes and the top slot is empty, the node is a left child. Its tag and hash are stored in the
slot, and the right child is read next. When a node completes and the top slot already holds a left
child, the node is the right child. The branch's hash is computed from the two, the slot is popped,
and the branch is itself a completed node, to be handled the same way by the slot below. The proof
is valid when the final completed node is the root of the partial tree and its hash equals the
state root:

    stack = empty, path = empty
    loop:
        tag = next tag
        match tag:
            B: check rule 3 on path; push an empty slot; append 0 to path; continue
            H: hash = next item
            K: S = the entries whose keys lie under path
               hash = rebuild of S at depth (length of path)
               the entries of S are consumed; record path as a K
            R: (key suffix, form, data) = next item
               key = path followed by the last 248 - (length of path) bits of key suffix
               hash = hash of the leaf node of key and data
               record path and key as an R
        loop:
            if stack is empty:
                require hash = state root; exit both loops
            if top of stack is empty:
                top of stack = (tag, hash); set the last bit of path to 1; break
            (left tag, left hash) = pop stack; remove the last bit of path
            check rule 4 on (left tag, tag)
            hash = hash of the branch node with children left hash and hash; tag = B
    require every entry is consumed
    require the path of every absent key ends at a recorded K, or at a recorded R holding a
        different key
    check rule 9: no octets remain after the last item

The pseudo-code omits the other canonical-form rules, which are checked as each tag, hash, key and
value is read.

The verifier consumes the entries in key order: the entries under each `K` are the next entries of
the proven keys, so the verifier can take them from the front of the list.

For an `R`, the leaf node depends on the form octet:

- form `0` to `32`: the leaf node embeds the data as the value;
- form `33`: the leaf node holds the data as the hash of the value.

A proof that passes verification proves that every key is as given: each entry is in the state
with its value, and each absent key is not in the state. An absent key whose path ends at an `H`
fails verification: the proof says nothing about the keys under an `H`.

A verifier may keep the partial tree after verification and decide further keys in the same way. A
key is present if it is the key of an entry or of an `R`, absent if its path ends at a `K` or at an
`R` holding a different key, and not proven either way if its path ends at an `H`.

## Appendix A: Building a proof for a query

This appendix is informative. It gives one way to build the proof of a query, the one the test
vectors use. Section [Checking a proof against the query](#checking-a-proof-against-the-query)
shows how a verifier that made a query checks the proof against it. A prover may build a proof in
any other way, as long as the verifier defined above accepts it.

A _query_ is what a verifier asks a prover to prove. It consists of:

- Listed keys: a strictly ascending sequence of state keys.
- Ranges: a sequence of pairs `[start, end]` of prefix bounds, each bound 0 to 31 octets long.

A range contains every key from `start` padded to 31 octets with `0x00` up to `end` padded to 31
octets with `0xFF`, both inclusive. `[p, p]` is thus every key starting with `p`, and `[empty,
empty]` is every key, since the empty prefix pads to the lowest key as a start and to the highest
key as an end.

This construction requires a query to satisfy the following, with bounds compared after padding:

- each range's `start` does not exceed its `end`;
- each range's `start` exceeds the previous range's `end`;
- no listed key lies within a range.

A query that violates these constraints is not valid for this construction.

The entries of a query are the pairs of the state whose key is a listed key or lies within a
range. The prover builds the partial tree of the query with the rules under
[Construction](#construction). Together with the entries, the proof then proves:

- the presence of every entry;
- the absence of every listed key that is not in the state;
- the contents of every range: every state key within a range is an entry, and no other key
  within the range is in the state.

### Construction

The partial tree follows only the paths relevant to the query. Starting at the root, the prover
opens a branch into both children only when a listed key or a key within a range lies under it.
Every other node it reaches gets a single tag, `K`, `R` or `H`, and is not opened further. For each
node, the first of the following rules that applies gives the tag:

1. If every state key under the node is the key of an entry, the tag is `K`. This includes a node
   under which no state key lies.
2. If a listed key lies under the node, or a key within a range lies under the node:
   - if the node is a leaf, the tag is `R`;
   - if the node is a branch, the tag is `B`, and the prover applies these rules to both children.
3. Otherwise, the tag is `H`.

Rule 2 tests keys of the whole key space: a listed key or a key within a range counts whether or
not it is in the state.

The following consequences hold:

- For an empty state, the partial tree is a single `K`.
- For a non-empty state and a query with no listed keys and no ranges, the partial tree is a
  single `H` carrying the state root.
- For a state with one key that is the key of an entry, the partial tree is a single `K`.
- For a query of one listed key that is present, the path of the key is a chain of `B` tags that
  ends at a `K` at the key's leaf. Each sibling along the path is an `H`, or a `K` if it is empty.
  Vector 1 shows this as `B H B H B K H`.
- The path of a listed key that is absent from the state ends at one of:
  - an empty `K`;
  - a non-empty `K`, whose state keys are entries of other listed keys or of ranges;
  - an `R` holding a different key.
- A subtree whose state keys all lie within ranges is a single `K`, however many keys it holds.
- A leaf whose key is not the key of an entry is an `R` when a key within a range lies under it.
- Two listed keys whose paths end at the same leaf need no special rule. The leaf is a `K` if its
  key is the key of an entry, and an `R` otherwise.

### Checking a proof against the query

A verifier that made a query gives verification its listed keys as proven keys, each with the value
it received or as an absent key. Verification then proves each listed key as given, or fails.

For a range, the verifier first checks that every entry it received for the range lies within the
range. It then merges these entries with the listed keys, in key order, and gives verification the
result as the proven keys. It must also check the partial tree:

- no `H` stands for a node under which a key within the range lies;
- no `R` holds a key within the range.

The first check is needed because the verifier cannot look up the keys of a range one by one: such
an `H` could hide keys of the range, which would then be neither present nor absent. The second is
needed because such an `R` would prove a key of the range without delivering it as an entry, and
might ship only the hash of its value. A proof that passes verification and both checks proves the
contents of the range: every state key within the range then lies under a `K`, which is rebuilt from
the entries alone, so the key must be among the entries.

## Appendix B: Test vectors

These vectors use a state of five keys, named by their first three bits: `000`, `001`, `100`, `110`
and `111`. Octet 0 of each key is those three bits followed by `11010`, and octets 1 to 30 are
`0x5A`; key `110` is thus `0xDA` followed by thirty `0x5A` octets. The value under each key is the
nine octets of the ASCII string `value ` followed by the key's three bits, e.g. `value 110`. The
state root is `9b9760b1a0bbb685177ad5ddd98b1ae446307255aca511c22e4c2e778cec425f`.

The hashes used below, as they appear in the `data` section, are those of the leaves holding
keys `000`, `100`, `110` and `111`, and of the subtrees under the paths `0` (keys `000` and `001`),
`00` (the same two keys) and `11` (keys `110` and `111`):

    leaf 000     40f3854ff47a42a159d21e8275e15df4937d19063426e38cfdc30878dbc22ea6
    leaf 100     6b177808b75d08e8e68fc330d42ebdda1eadbd804db18d1e4679cbcb349c52df
    leaf 110     2af306b851cf153d7c58cf43682fed3b75f2cdd7dfc9a547dcfe990ccaea77ab
    leaf 111     883a0c1f05cbac875dae2e53c5c15dfad106d7272bf3cb07015aae7e8656f7f9
    subtree 0    50918ec4ad4465ee3baa8a272129bd2534ad911f63d22abff4716baa78bc97c3
    subtree 00   41dd8fddabce96f7a9e0b737297a41b55924bb4e5e7c7e2f0772ef948a60debd
    subtree 11   4edb3501f7717e134d548ba9825c4e98a8fe174ec15b2d51667d3688dca3f7e9

Subtree `0` is a left child, so its hash appears with bit 7 of octet 0 cleared; its full hash
starts with `d0`. The other hashes appear in full: those of left children have that bit clear
already, and leaf 111 is a right child.

Each proof is shown in hex, followed by its version octet, `tags_len`, tags and items, separated by
`|`. The hex is the concatenation of these components.

1. Listed key `110`. Entries: `110`. Tags `B H B H B K H`. Hashes: subtree 0, leaf 100, leaf 111.
   No raw leaves.

       0002112450918ec4ad4465ee3baa8a272129bd2534ad911f63d22abff4716baa78bc97c36b177808b75d08e8e68fc330d42ebdda1eadbd804db18d1e4679cbcb349c52df883a0c1f05cbac875dae2e53c5c15dfad106d7272bf3cb07015aae7e8656f7f9

   `00` | `02` | `1124` = 7 tags and 2 padding bits | subtree 0, leaf 100, leaf 111

2. Listed keys `001` and `111`. Entries: `001`, `111`. Tags `B B B H K K B H B H K`. Hashes: leaf
   000, leaf 100, leaf 110. No raw leaves.

       000301a11840f3854ff47a42a159d21e8275e15df4937d19063426e38cfdc30878dbc22ea66b177808b75d08e8e68fc330d42ebdda1eadbd804db18d1e4679cbcb349c52df2af306b851cf153d7c58cf43682fed3b75f2cdd7dfc9a547dcfe990ccaea77ab

   `00` | `03` | `01a118` = 11 tags and 2 padding bits | leaf 000, leaf 100, leaf 110

   The `K` at path `001` rebuilds to the leaf of `001`, and the `K` at path `01` is an empty
   subtree.

3. Range `[001, 110]`, both bounds being full keys. Entries: `001`, `100`, `110`. Tags
   `B B B H K K B K B K H`. Hashes: leaf 000, leaf 111. No raw leaves.

       000301a22440f3854ff47a42a159d21e8275e15df4937d19063426e38cfdc30878dbc22ea6883a0c1f05cbac875dae2e53c5c15dfad106d7272bf3cb07015aae7e8656f7f9

   `00` | `03` | `01a224` = 11 tags and 2 padding bits | leaf 000, leaf 111

4. Range `[100, 111]`, both bounds being full keys. Its state keys, `100`, `110` and `111`, are
   exactly the keys under path `1`. Entries: `100`, `110`, `111`. Tags `B H K`. Hashes: subtree 0.
   No raw leaves.

       00011850918ec4ad4465ee3baa8a272129bd2534ad911f63d22abff4716baa78bc97c3

   `00` | `01` | `18` = 3 tags and 2 padding bits | subtree 0

   The whole subtree under path `1` is a single `K`. The proof would stay this size for any number
   of keys under that path.

5. Listed keys `010` and `101`, both absent. No entries. Tags `B B H K B R H`. Hashes: subtree 00,
   subtree 11. Raw leaf: key `100` at depth 2, value `value 100`.

       0002063441dd8fddabce96f7a9e0b737297a41b55924bb4e5e7c7e2f0772ef948a60debd1a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a5a0976616c7565203130304edb3501f7717e134d548ba9825c4e98a8fe174ec15b2d51667d3688dca3f7e9

   `00` | `02` | `0634` = 7 tags and 2 padding bits | subtree 00 | raw leaf: key suffix of 2 padding
   bits and the last 246 bits of key `100` = 31 octets starting `1a`, form `09`, `value 100` |
   subtree 11

   Key `010` is absent because its path ends at the empty `K` at path `01`. Key `101` is absent
   because its path ends at the `R` at path `10`, which holds key `100`.

6. The empty state, any query. No entries. Tags `K`. No hashes. No raw leaves. The state root is
   the zero hash.

       000180

   `00` | `01` | `80` = 1 tag and 6 padding bits | no items

7. The five-key state, a query with no listed keys and no ranges. No entries. Tags `H`. Hashes: the
   state root. No raw leaves.

       0001409b9760b1a0bbb685177ad5ddd98b1ae446307255aca511c22e4c2e778cec425f

   `00` | `01` | `40` = 1 tag and 6 padding bits | the state root

8. A state holding only key `110`, listed key `110`. Entries: `110`. Tags `K`. No hashes. No raw
   leaves. The state root is the hash of leaf 110.

       000180

   `00` | `01` | `80` = 1 tag and 6 padding bits | no items

   This proof is the same as in vector 6. The entries and the state root differ.


   # Extension to protocol

It is not part of this JIP-7 to define extensions to the protocol, yet some possible extension are mentioned here, so the implementor keep these in mind when designing and implementing the JIP.

   - returning proven keys and values from the server side. Currently we query the compact proof and expect content to be checked to be known, that is not always the use case.
   - range query. Range could be added to the query pretty easily, yet not in initial scope.
   - Split proof. Proof are only checked on the client side when complete, so very large proof are quite bad in case of bad actors (we only know it is bad after checking lot of content). It is likely splitting proof should be done by some size limit, and the server returning the last item being served and a full proof for the subset of proven keys up to this last key. For hypothetical range, the server would be also allow to return a splitted range. Server changing the limit is of course subject to a consensus on the expected proof size served (size of proof can vary so likely the extension would like to define a lower and upper bound in the query).
   - Prove at a given depth. Proof could be started from a known `H` tag, then an extension to protocol will need to provide the partial key `H` is at.
   - cost opportunity of a sizes call, allowing quick preprocess of memory allocation and management, as well as execution split processing strategy.
