# TileLang TMA Reference Pair

This repository contains a minimal PTX/SASS reference pair used to compare the
non-cluster TMA load path emitted with `shared::cluster` versus `shared::cta`.

## Files

- `fp8_blockwise_gemm.ptx`
- `fp8_blockwise_gemm.sass`

These two files are the `shared::cluster` reference.

- `fp8_cta.ptx`
- `fp8_cta.sass`

These two files are the `shared::cta` reference.

## What to compare

At the PTX level, the key change is the address-space qualifier in the
`cp.async.bulk.tensor.2d` instructions:

- `shared::cluster.global.mbarrier`
- versus `shared::cta.global.mbarrier`

At the SASS level, the `shared::cluster` version contains the symbol:

- `__cuda_syscall_cp_async_bulk_tensor_2d_tile_unicast`

while the `shared::cta` version lowers directly to `UTMALDG.2D` without that
syscall symbol.

## Purpose

The goal of this reference pair is to show that for the current non-cluster
unicast/local-CTA path, changing the PTX qualifier is not just a cosmetic
difference: it materially changes the generated ISA/lowering path.
