# truce-fuzz-tests

Fuzz harnesses and seed corpus for [truce](https://github.com/truce-audio/truce),
covering every parser that eats bytes truce didn't write: state
envelopes, `.trucepreset` containers, preset location URIs, MIDI
short messages, UMP decode, and SysEx reassembly. Each harness holds
oracles
(round-trips, encoder/parser agreement), not just crash checks.

Consumed by checking this repo out at `fuzz/` inside a truce
checkout - the path dependencies on `../crates/*` resolve against
that mount point. truce's CI does this itself: the fuzz workflow
runs the targets and the Miri workflow replays the corpus. Locally:

```sh
git clone https://github.com/truce-audio/truce-fuzz-tests fuzz  # from the truce root (gitignored)
cargo fuzz run state_envelope    # nightly toolchain
cd fuzz && cargo run --bin replay
```

License: same dual license as truce (see `LICENSE`).
