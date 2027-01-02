# PCG32 has one stream, and a generator that is made can't lie in a struct of the caller's — closed in 3.7.2

**Status:** ✅ **CLOSED in 3.7.2** (2027-01-01): `pcg32_init(rng, seed, stream)`, as asked for below. `pcg32_new` gives the numbers it gave.
**Checked before:** against hisab 3.7.0 (cyrius 6.7.24), 2027-01-01. The repro exited 1 then, and exits 0 with 3.7.2.
**Filed:** 2027-01-01, by joshua's Rust → Cyrius port, phase 1.1 (`joshua/docs/development/joshua-port-plan.md` §7, K10).
**Severity:** **Low.** The numbers of `pcg32_new` and `pcg32_next` are right, for stream 1.
**Who waits for it:** nobody now. joshua has since been decided to take its random numbers from tyche. The maintainer keeps this request for hisab to review by itself.

## Summary

PCG32 takes a seed and a stream: generators with the same seed and different streams give unrelated numbers. O'Neill's `pcg32_srandom_r(rng, initstate, initseq)` has both, and so had hisab 1.4 in Rust, `Pcg32::new(seed, stream)`. `pcg32_new(seed)` in `src/num.cyr` sets the increment to 3, which is stream 1.

joshua's simulations use stream 0, and the number of the tick as the stream when their numbers begin anew (`reseed_rng`); and a simulation is saved with its generator. So it needs two things that `pcg32_new` doesn't give:

- **the stream;**
- **a generator in the caller's own memory.** `pcg32_new` takes 16 bytes from `hisab_alloc`. One that lies in the struct of a simulation is copied, saved and loaded with it.

## Reproduction

[`2027-01-01-pcg32-has-one-stream-repro-3.7.2.cyr`](2027-01-01-pcg32-has-one-stream-repro-3.7.2.cyr) compares with the six numbers that O'Neill's own demonstration prints for the seed 42 and the stream 54 (pcg-c, pcg32-demo, round 1). From the hisab root:

```sh
cyrius build docs/development/issues/archived/2027-01-01-pcg32-has-one-stream-repro-3.7.2.cyr build/pcg32-stream
./build/pcg32-stream; echo "exit=$?"
# with pcg32_new in its begin(), as before 3.7.2: 0x4df1ccf9 for 0xa15c02b7, and five more, exit=1
# with pcg32_init: 0xa15c02b7 for 0xa15c02b7, and five more, exit=0
```

## Ask

A call that begins a generator in 16 bytes of the caller's, from a seed and a stream, such as `pcg32_init(rng, seed, stream)`:

- `inc = (stream << 1) | 1`, `state = 0`, one step, `state += seed`, one step;
- nothing allocated. `pcg32_next` and `pcg32_next_f64` work on it as they are;
- the two words, state and increment, stay what the comment in `src/num.cyr` says they are, so that a program can save and load them.

`pcg32_new(seed)` stays as it is: it is this call with stream 1.

## Rows to hold it to

- Seed 42, stream 54: 0xA15C02B7, 0x7B47F409, 0xBA1D3330, 0x83D2F293, 0xBFA4784B, 0xCBED606E.
- Seed 0, stream 0: 0xE4C14788, 0x379C6516.
- Seed 2^64 − 1, stream 7: 0xDB7B2723, 0x0F3E04F4.
- Stream 1 gives what `pcg32_new` gives.

The last three are from joshua's oracle, which has PCG32 by two methods.

## Meanwhile

joshua has the generator in its own `src/rng.cyr`, as 0.2.0 had in Rust, until tyche has streams.
