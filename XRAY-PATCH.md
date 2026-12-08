# qpack 0.1.0 local patch

Upstream: https://codeberg.org/gnunicorn/qpack-rs, crates.io qpack 0.1.0,
MIT license retained. Branch `ferrum/qpack-0.1.0` starts at upstream commit
93ed930, the one crates.io qpack 0.1.0 was published from. ferrum applies it
workspace-wide through its root `[patch.crates-io]`, and so does the h3 fork
(https://github.com/ferrum-org/h3) for its own tests. Diff against upstream:
`git diff 93ed930 -- . ':!XRAY-PATCH.md'`. Tests: `cargo test`.

## 1. The stateful decoder is public

`lib.rs`: `Decoder` (decoding against a dynamic table, the encoder stream's
instructions), `DynamicTable` and its error, `ack_header` and
`stream_canceled` are exported. Upstream exports only the stateless
functions. The Hysteria masquerade advertises nginx's QPACK settings (a 4096-byte dynamic table, 128 blocked
streams), so browsers may reference a dynamic table it must decode.
No code changed.

## 2. A decoder bound to the capacity it advertised

`decoder.rs` (`Decoder::new`): upstream builds a `Decoder` only in its tests
(`From<DynamicTable>` is `cfg(test)`), lets the encoder set any capacity up
to 2^30 - 1 (a peer could grow the table, and our memory, past what we
advertised) and decodes Required Insert Count against the encoder's
current capacity instead of the decoder's `SETTINGS_QPACK_MAX_TABLE_CAPACITY`
(RFC 9204 4.5.1.1). `Decoder::new(max_capacity, max_blocked)` fixes both: a
Set Dynamic Table Capacity above `max_capacity` is a decoding error, and
field section prefixes decode against `max_capacity`; `decode_header_max`
stops past a decoded size, like `decode_stateless`. Upstream's tests keep
their behaviour (`max_capacity: None`).
Tests: `decoder::xray_tests`.

## 3. Required Insert Count validated, Insert Count Increment unbounded

`block.rs` (`HeaderPrefix::get`): upstream decoded an encoded Required
Insert Count with the old draft's wrap arithmetic and no error case: a
value above `2 * MaxEntries`, or one decoding past
`TotalNumberOfInserts + MaxEntries`, underflowed (a panic with overflow
checks, a stream blocked on ~2^64 inserts without them) or blocked the
stream on inserts no encoder may reference yet. It now runs RFC 9204
4.5.1.1's algorithm, errors included (also a count decoding to 0), as
`DecoderError::InvalidRequiredInsertCount` (`ParseError::InvalidInsertCount`),
which the caller treats as `QPACK_DECOMPRESSION_FAILED`. A
`max_table_size` of 0 (`decode_stateless`) keeps upstream's behaviour.

`decoder.rs` (`Decoder::on_encoder_recv`): the Insert Count Increment it
emits is written as a 6-bit prefix integer of any size. Upstream built an
`InsertCountIncrement(u8)`, so more than 255 inserts in one read failed
with `BufSize`, an error that closes a valid connection.
Tests: `decoder::xray_tests::more_than_255_inserts_in_one_read`,
`decoder::xray_tests::a_bogus_required_insert_count_is_an_error`.

## 4. Post-base index sums checked

`src/vas.rs` `VirtualAddressSpace::post_base`: the Base a peer's Delta Base
gives and its post-base index are added with `checked_add`, so a crafted
pair near `usize::MAX` is a `PostbaseIndex` error instead of an overflow
(a panic with overflow checks, a wrapped index without).
Test: `vas::tests::post_base_index_sum_does_not_overflow`.
