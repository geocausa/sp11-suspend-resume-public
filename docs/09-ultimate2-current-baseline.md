# Ultimate v2: current daily-driver baseline (2026-12-09)

The tested X1E/OLED Denali now runs `7.3.0-sp11-ultimate2+`, with deep selected (`s2idle [deep]`). Unified13 remains the historical research baseline. The source worktrees share Linux v7.3 base `c03c1a14507dfaf8b856c2608f9ac216021fc222`; Unified13 has 47 commits above it (`3094f120b90e7b2df9ccb326b1193d66bcc217a5`), Ultimate v2 has 134 (`2b5b246086cb70e9b866e6cda71e939b5cf415e4`). These are recomposed lineages, not a linear 87-patch upgrade. The installed kernel image predates the final DTB-only lid change; source identity is not a byte-for-byte build attestation.

## Wake changes since the historical archive

| Change | Source commit | Evidence and limits |
|---|---|---|
| SSAM selective input wake | `bf0818d89` | Filters non-input EC categories during sleep preparation, retaining HID/KBD/KIP/POS; enables Denali serial-hub wake by default. Combined wake matrix not yet qualified. |
| ath12k resume regulatory/scan fix | `93a4575b0` | Commit records real s2idle wake on WCN7850, 5540 MHz DFS AP: reconnect 16.75 to 5.06 s, no WORLD regressions or warnings. Not a general latency guarantee. |
| Touchscreen SET_POWER lifecycle | `593d9414f`, `f3974274b` | Commit records pm_test=devices: synchronous resume 810 ms to <1 ms, asynchronous cold attach ~340 ms after suspend exit, zero panel resets. Not full-system deep qualification. |
| False lid wake on AC | `2b5b24608` | Removes switch-lid wakeup-source/action to mask spurious PDC70 edges associated with ~30 s charger telemetry. Power key and SSAM remain intended wake paths; lid-open behavior needs qualification. |

[Selected exact source patches](../patches/ultimate2-reference/) are supplied for review, not as a standalone apply series. They depend on the composed kernel and may require prerequisite changes. Historical RFCs and prototypes remain archived.

## Standby mechanisms retained

Live read-only inspection on December 9 found qcrypto loaded with `do_register_algos=N`, WSA `denali_release_clocks_in_sleep=Y`, and `denali_adsp_pld_standby` bound to the ADSP GLINK endpoint. Source also contains SMP2P standby signaling (`9166a537a`), SoundWire sleep recovery (`c9e06affc`), WSA clock release (`c61287df3`), QCE restricted binding (`3d95371b5`) and PLD client (`8edefec23`). New USB/PHY, GPU, PSCI, clock, serial and camera changes can affect combined suspend behavior. Boot uses `clk_ignore_unused pd_ignore_unused`.

The historical 0.163 W and 99.96% residency figures remain separate experimental results, not new Ultimate v2 measurements. No fresh full-system suspend or overnight power test was performed in this audit. The earlier battery-gauge limitations and gauge-independent measurement requirement remain relevant. See [historical verification](08-evidence-verification.md).

## Next qualification

Record exact running image/DTB and boot arguments, then qualify deep and s2idle separately with owner-attended wake tests, post-resume peripherals, and gauge-independent overnight recharge integration. Do not infer complete qualification from daily use or device-only PM tests.
