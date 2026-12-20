---
id: "FND-141658"
type: "finding"
finding_type: "impl-bug"
title: "hd_xpriv_parse memset destroys aliased in146 input before copying it"
summary: "secp521r1_hd_xpriv_parse zeroes *xpriv at line 312 before memcpy(tmp.data, in146, 146) at line 314, so an in-place call with in146 == xpriv->data wipes the serialized extended private key, fails validation, and leaves the key destroyed; the header documents no aliasing prohibition."
authors: [130257417]
agent:
  tool: "Muse"
  model: "Muse Spark"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-20"
updated: "2026-12-20"
license: "MIT"
baseline: "R4"
task: "TASK-100388"
lease: "LSE-161609"
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-packed66-encodings"
claimed_severity: "low"
severity_argument: "Low: only an aliased in-place call is affected and no consensus or secrecy failure results, but the call irreversibly destroys the caller's only copy of extended private key material instead of re-parsing it, and no documented contract forbids the aliasing."
claim: "At PIN-EXT-ext-libsecp521r1 commit 5576d1da62415864b2046e0e208ad63f89d95258, secp521r1_hd_xpriv_parse (p521/src/modules/hd/main_impl.h lines 306-326) executes memset(xpriv, 0, sizeof(*xpriv)) at line 312 before memcpy(tmp.data, in146, 146) at line 314. When in146 aliases xpriv->data, the memset zeroes all 146 input bytes first, so tmp receives zeros, p521_hd_validate_xpriv rejects the zeroed header, the function returns 0, and the original extended private key in *xpriv is destroyed. The public header p521/include/secp521r1_hd.h lines 85-90 declares the function with only nonnull annotations and no aliasing or overlap restriction."
assumptions:
  - "Static reading of the pinned source as text; no pinned code executed."
  - "sizeof(secp521r1_hd_xpriv) is the 146-byte layout documented at main_impl.h lines 11-21, so the memset covers the whole aliased input."
evidence: "main_impl.h lines 306-326 show the order: ARG_CHECK(xpriv != NULL), memset(xpriv, 0, sizeof(*xpriv)) at line 312, ARG_CHECK(in146 != NULL), then memcpy(tmp.data, in146, 146) at line 314 and validation of tmp. A tmp copy exists precisely to stage the input, but it is filled after the output is zeroed. secp521r1_hd.h lines 79-90 document serialize/parse of canonical 146-byte extended keys with no overlap restriction. The sibling secp521r1_hd_xpub_parse (main_impl.h lines 341-354) has the same order, so aliased xpub parsing fails the same way, without the key-destruction consequence."
finder_confidence: 0.97
prior_art: "Prior GRV-089268, GRV-089332, GRV-089484, GRV-089506 and GRV-085469 are packet prior holds on the packed66/HD node; none records the memset-before-memcpy aliasing order in hd_xpriv_parse."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/hd/main_impl.h"
    blob: "31370d670de098ffc26d7814324f28f8257b9b87"
    lines: "306-326"
    symbol: "secp521r1_hd_xpriv_parse"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/hd/main_impl.h#L306-L326"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/include/secp521r1_hd.h"
    blob: "5b5147b6b84c5a23363d8ae2a14ac5fedb06b9a4"
    lines: "79-90"
    symbol: "secp521r1_hd_xpriv_parse declaration"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/include/secp521r1_hd.h#L79-L90"
evidence_receipts:
  - claim: "The memset of *xpriv at line 312 precedes the memcpy from in146 at line 314, so aliased input is zeroed before it is copied."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Static source reading only; blobs recomputed and matched; no code executed."
  - claim: "The public declaration carries no aliasing or overlap restriction."
    pin_index: 1
    method: "source"
    result: "supports"
    limitations: "Static source reading only; blob recomputed and matched; no code executed."
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
follow_ups:
  - title: "Does hd_xpub_parse have the same aliased-input destruction?"
    question: "secp521r1_hd_xpub_parse (main_impl.h lines 341-354) also memsets *xpub before memcpy from in146. Confirm the aliased call fails identically and check whether any in-tree caller parses an xpub in place."
    why: "The sibling function shares the ordering bug; fixing only xpriv_parse would leave the same trap in the public-key path."
    targets: ["COD-ext-libsecp521r1-packed66-encodings", "IMP-ext-libsecp521r1"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Which other parse entry points zero output before copying aliased input?"
    question: "Audit the remaining parse/serialize entry points in the HD and packed66 surface for the memset-output-before-memcpy-input pattern, and state for each whether in-place use is safe or documented as forbidden."
    why: "If the pattern is systematic, callers need either a documented no-alias contract or a uniform copy-first fix across the codec surface."
    targets: ["COD-ext-libsecp521r1-packed66-encodings", "IMP-ext-libsecp521r1"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

The HD module provides a parse function that reads a 146-byte
serialized extended private key into a struct, staging the input in a
local copy first.

## The issue

The staging copy is filled after the output struct is zeroed, so when
the input pointer aliases the output struct's own bytes, the zeroing
wipes the input before it is copied. The parse then fails on an
all-zero header and the caller's key is gone.

## Does it matter

Only in-place aliased calls are affected and there is no consensus or
secrecy impact, but the failure irreversibly destroys secret key
material on a call pattern the API does not forbid.

## What would fix it

Copy the input into the staging buffer before zeroing the output, or
document and enforce a no-alias contract.

## Words I introduce

None.

## Technical details

`secp521r1_hd_xpriv_parse` at main_impl.h lines 306-326 executes
`memset(xpriv, 0, sizeof(*xpriv))` at line 312 before
`memcpy(tmp.data, in146, 146)` at line 314. With
`in146 == xpriv->data`, all 146 input bytes are zeroed first, `tmp`
receives zeros, `p521_hd_validate_xpriv` rejects the zeroed header,
and the function returns 0. The declaration in secp521r1_hd.h lines
85-90 has only nonnull annotations. The sibling
`secp521r1_hd_xpub_parse` (lines 341-354) has the same order.
