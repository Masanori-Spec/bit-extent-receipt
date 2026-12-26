# BitExtentReceipt

[配布ZIPをダウンロード](./BitExtentReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Fixed-width bitmask windows that retain their position and logical extent during a Java BitSet binary handoff.** Free offline Python CLI · MIT · standard library.

日本語（配布ZIP内: `README.ja.md`） · Evidence and scope（配布ZIP内: `VALIDATION.md`）

## Why

A 24-slot inventory availability bitmap contains a set bit at position 9. Taking Java BitSet.get(8,24) moves that set bit to local index 1. Its toByteArray() produces one byte 02, not two bytes for the 16-slot window; its length() returns 2, not 16. A receiver expecting origin 8 and extent 16 cannot infer either fact from that minimal byte array alone. Equal bit counts and equal bytes do not prove equal coordinates or widths.

BitExtentReceipt audits a declared shared producer profile against known fixed-width source bytes and multiple explicit receiver window contracts. It tries only authorized settings, chooses the minimum number of changed settings, checks the receiver's reconstructed global bit identities, extent and byte requirements, and emits reviewed wire bytes plus origin/extent metadata. A reversible journal covers uncovered source bits, including opaque padding beyond the logical extent. It does not edit the original bytes or production application.

## Try

Python 3.10+; no extra packages. Use new output filenames.

    python bit_extent.py plan examples/01-zero-tail-and-origin/contract.json --output reviewed.json
    python bit_extent.py check examples/01-zero-tail-and-origin/contract.json reviewed.json
    python bit_extent.py emit examples/01-zero-tail-and-origin/contract.json reviewed.json g w --output window.bin
    python bit_extent.py restore reviewed.json g s --output restored.bin

The example changes storage, origin and extent, choosing bytes 02 00, origin 8, extent 16; the fixed-width receiver observes bit 9. The uncovered original bit 0 is recorded in the journal. Restored.bin exactly matches g-s-source.bin. The emit status prints the wire origin, extent, byte count and SHA-256; keep these along with the binary. The plan receipt also has the receiver's byte/bit order declarations under wire_windows, and the selected writer profile.

Exit codes: 0 ready (matches/repair), 2 hold, 1 input/IO error. Plan always prints a diagnosis; hold saves no ready receipt and no reconstruction payload, even if some groups are individually feasible. Check rederives the whole ready receipt (ignoring JSON whitespace/key order). Emit requires a checked contract and receipt and creates an actual byte file even if it is zero bytes. Restore reads the ready receipt, independently validates overlap, source hash and producer replay, and creates a source binary. New file paths only; shell output redirection may overwrite originals, and interruption may leave a partial file.

## Contract example

    {
      "groups": [{
        "id": "g",
        "candidate": {
          "index": "local", "byte_order": "little", "bit_order": "lsb",
          "storage": "trim", "origin": "zero", "extent": "length"
        },
        "allowed": {"storage": ["window"], "origin": ["from"], "extent": ["window"]},
        "sources": [{
          "id": "s", "width": 24, "byte_order": "little",
          "bit_order": "lsb", "hex": "010200"
        }],
        "windows": [{
          "id": "w", "source": "s", "start": 8, "end": 24,
          "frame": "window", "byte_order": "little",
          "bit_order": "lsb", "packing": "exact"
        }]
      }]
    }

Each group shares one six-setting producer profile across every source/window. All receiver requirements and source bytes are immutable. A source may be reused for overlapping windows. Each source has width (1..4096 logical bits) with exactly ceil(width/8) stored bytes. Its extra bits beyond width are opaque padding: preserved, never treated as selected logical bits. Hex is lower-case byte hex without whitespace. Source byte/bit order defines positions: ascending byte significance is little, reverse is big; within a byte, lsb maps position 0 to mask 0x01, msb to 0x80. The two conventions are independent.

A window selects half-open global [start,end) within source width; empty ranges are allowed. The output must represent exactly the original set bits in that interval and no set bits elsewhere. Frame declares the consumer's required (origin,extent) (in bits):

- window = (start,end-start), global coordinates represented locally.
- prefix = (0,end); positions before start are zero, and no bit at or above end.
- parent = (0,source width); positions outside the selected interval are zero.
- Reader byte_order and bit_order are fixed. Packing exact requires precisely ceil(declared extent/8) stored bytes, trim requires the actual decoded minimal nonzero-byte extent, up-to allows any number up to ceil(extent/8). All permit empty output where appropriate. Nonzero bits outside declared extent and stored bytes larger than it are rejected for every packing.

The producer settings are independently adjustable:

| Setting | Options and meaning |
|---|---|
| index | local (Java BitSet.get rebases by start), global (clear outside interval while retaining indices) |
| byte_order | little / big, reversing the sequence of stored bytes |
| bit_order | lsb / msb, reversing bit significance inside each byte |
| storage | trim (ceil(highest set index + 1 over 8), zero for all-zero); window (ceil((end-start)/8)); prefix (ceil(end/8)); parent (ceil(width/8)) |
| origin | zero / from (metadata = 0 / start) |
| extent | length (Java highest set index + 1 or zero); window (end-start); prefix (end); parent (width); storage (stored bytes ×8) |

Storage modes set a number of whole bytes; a set bit exceeding that capacity is rejected, never silently truncated. The independent reader still enforces the exact declared extent. Origin and extent are explicit metadata even for an empty payload; they are not inferred from content.

The current settings are always allowed; absent or empty option lists lock them. Each changed setting costs one. Group, source, window IDs are ASCII alphanumeric/dot/hyphen/underscore, 1..40 characters, initially alphanumeric and unique in their scope. 32 groups; each 1..32 sources and 1..64 windows; aggregate 128 sources, 128 windows, 16,384 stored source bytes. Every source must have a window. Unknown/duplicate keys, invalid metadata, noninteger indices and out-of-range windows are rejected.

## Exact finite decision and warnings

The six allowed domains give at most 2×2×2×4×2×5 = 320 profiles per group. For each profile simulate producer, fixed reader, global bit identity, origin, extent and storage conditions for every window. Choose the feasible profile with smallest number of changed settings; on ties choose the first option in the above table from left to right, applying the setting priority in table order. Group minima sum exactly since groups are independent. Failure means no allowed profile fits these supplied data and contracts.

The receipt includes every tested profile, failure window IDs/issue types, baseline/reviewed wire bytes, actual/expected global bit masks (hex numbers, not byte strings), and mismatch categories. Warnings distinguish sample-only coincidence: differing writer/reader order or index/origin convention, data-dependent extent, trim that happens to satisfy fixed storage. Ready means the finite sample contracts hold. A symmetric/all-zero sample can conceal an incompatible writer convention, and a fixed-size sample can conceal a data-dependent length. Inspect warnings, lock protocol settings explicitly and test additional meaningful data before generalizing to future inputs. This is not a universal protocol proof.

## Reversibility

For each source take the union of selected half-open intervals. Keep the bit identities from the verified windows. Overlapping windows must agree on both zero and one bits; padding and zeros outside the selected window in a prefix/parent frame do not participate in reconstruction. Store one fixed-width journal using the original source byte and bit order: covered bits are zero, all other stored bits (including high padding) retain original values. Restoration combines the windows' covered bits with the journal, confirms the exact SHA-256 and reproduces the producer profile's wire bytes. The journal may be as large as the source. This is an integrity/review artifact, not compression, encryption, a signature, or a security authorization mechanism.

## Verify and limits

CLI requires only Python. Actual Java tests require an installed JDK 21; no Maven or other dependency. Use a fresh extraction; move the included examples aside before regenerating.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

36 synthetic examples include actual emitted wire files and Java file reopens, plus source restorations. The model supports unsigned bit positions and byte-aligned storage, no serialization format autodetection, mutable Java object state, concurrent changes, compression container, cross-language signed-integer semantics, remote operations, real permission maps or personal data. Receipt is as sensitive as input. Test on the actual producer/receiver build; only the included data and JDK/Python runtime family was verified.
