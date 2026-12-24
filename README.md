<a href="https://frank2350.com/"><img src="https://raw.githubusercontent.com/rh1tech/frank/master/.github/frank-banner.svg" alt="FRANK: small boards that run old computers and consoles. frank2350.com, rh1.tech, by Mikhail Matveev" width="100%"></a>

<p align="center"><a href="https://frank2350.com/"><b>frank2350.com</b></a> · <a href="https://frank2350.com/firmware">All firmware</a> · <a href="https://rh1.tech/">rh1.tech</a></p>

# FRANK Lab

Experimental and work-in-progress boards for the [FRANK](https://github.com/rh1tech/frank) hardware emulation platform.

**WARNING: These boards are untested and unreleased. Do NOT order PCBs from this repository.** They may contain errors, incomplete routing, or unverified component footprints. Use at your own risk.

For production-ready boards, see the main [frank](https://github.com/rh1tech/frank) repository.

## Boards in this repository

| Board | Status |
|-------|--------|
| `frank_air` | Work in progress |
| `frank_core2` | Work in progress — pulled back from the released set |
| `frank_pga2` | Work in progress — pulled back from the released set: two PGA2350 modules, the dual-die FRANK |
| `frank_one` | Work in progress — Rev A 1.00, not built yet: RP2350B with RM2 wireless, HDMI, composite, one USB-C |
| `frank_pga2350` | Work in progress — Rev A 1.00, not built yet: a 2-layer clone of the PGA2350 module, RP2350B with 16 MB flash and 8 MB PSRAM |
| `frank_zx` | Work in progress — RP2350B, 40-key matrix, ESP-01 |
| `dino_z80` | Work in progress — pulled back from the released set |
| `xt8086_beta` | Work in progress — pulled back from the released set |
| `frank_next_proto` | Prototype — superseded by FRANK Next |

`frank_pico`, a 2-layer Pico 2 clone, has its own repository:
[rh1tech/frank-pico](https://github.com/rh1tech/frank-pico).

## Released from this repository

These boards have graduated to [rh1tech/frank](https://github.com/rh1tech/frank) and are no
longer maintained here:

| Was | Now |
|-----|-----|
| `frank_next2` | [`hardware/frank_next2`](https://github.com/rh1tech/frank/tree/master/hardware/frank_next2) — FRANK Next rev B, the flagship |
| `frank_pga` | [`hardware/frank_pga`](https://github.com/rh1tech/frank/tree/master/hardware/frank_pga) — FRANK PGA |
| `frank_mini` | [`hardware/frank_mini`](https://github.com/rh1tech/frank/tree/master/hardware/frank_mini) — FRANK Mini |
| `frank_nano` | [`hardware/frank_nano`](https://github.com/rh1tech/frank/tree/master/hardware/frank_nano) — FRANK Nano |
| `frank_oldskool` | [`hardware/frank_oldskool`](https://github.com/rh1tech/frank/tree/master/hardware/frank_oldskool) — FRANK Oldskool |
| `frank_z0` | [`hardware/frank_z0`](https://github.com/rh1tech/frank/tree/master/hardware/frank_z0) — FRANK Z0 |

Boards released earlier (the first FRANK Next, Core 2U, Core 2 Proto, Old Skool FRANK) are now in
[rh1tech/frank-archive](https://github.com/rh1tech/frank-archive). Board pages are on
[frank2350.com](https://frank2350.com/).

## Author

Mikhail Matveev — <xtreme@rh1.tech> — [rh1.tech](https://rh1.tech)

## License

© 2026 Mikhail Matveev, <xtreme@rh1.tech>

GPL v3. See [LICENSE](./LICENSE).
