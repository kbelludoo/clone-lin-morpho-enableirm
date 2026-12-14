# clone-lin-morpho-enableirm

Experimental **LIN** clone of Morpho Blue `enableIrm` leftover
(uint64-scale already leftover of `!isIrmEnabled[irm]` one-way mapping latch;
zero leftover of `irm` may be `address(0)`, unlike constructor `ZERO_ADDRESS`;
disable leftover of no `disableIrm`, unlike `setOwner` which can write 0;
then latch write 0→1).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_enableirm.lin`](src/lin_morpho_enableirm.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_enableirm_c11.c`](test/oracles/morpho_enableirm_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_enableirm_kernel.c`](test/oracles/morpho_enableirm_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_enableirm/` and `make morpho-enableirm-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit. Not a production Morpho Blue IRM allowlist.

Named goldens (uint64-scale leftover of `enableIrm`):

| id | inputs | result |
|---|---|---|
| already(0) | leftover of unset mapping | **0** |
| already(1) | leftover of ALREADY_SET one-way latch | **1** |
| zero_ok(0) | leftover of address(0) IRM allowed | **1** |
| disable_ok() | leftover of no disableIrm | **0** |
| ok(0,1) | leftover of first enable | **1** |
| ok(1,1) | leftover of ALREADY_SET | **0** |
| next(0,1) | leftover of latch 0→1 | **1** |
| next(1,1) | leftover of already fail-close | **0** |
| next(0,0) | leftover of zero IRM latch | **1** |
| is_enabled(1) | leftover of mapping | **1** |
| WAD / I64MIN | leftover of uint160/address | **ok=0** |

Current latch and IRM ids are function arguments
(Solidity uses `onlyOwner`, `isIrmEnabled` mapping, `address`, and `emit`).
Distinct from `setOwner` leftover of constructor ZERO vs ALREADY_SET identity
rotate/disable (`clone-lin-morpho-setowner`),
`setFeeRecipient` leftover of `ALREADY_SET` on feeRecipient
(`clone-lin-morpho-feerecipient`: can rotate, zero allowed),
`setFee` leftover of `MAX_FEE` (`clone-lin-morpho-setfee`),
`enableLltv` leftover of `MAX_LLTV`, `_accrueInterest` leftover,
liquidate leftover LIF/isHealthy/seize, liquidate leftover bad-debt,
MathLib leftover, AdaptiveCurveIRM leftover, and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-enableirm-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
