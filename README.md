# bus-sinclair-zx-spectrum

The ZX Spectrum family's wiring, as a Rust crate you can use on its own: the
traits and frame timing that its ULAs and edge-connector peripherals connect
through. It has no device in it.

| Crate | Registry |
|---|---|
| [`emu198x-bus-sinclair-zx-spectrum`](https://github.com/emu198x/bus-sinclair-zx-spectrum/tree/main/crates/emu198x-bus-sinclair-zx-spectrum) | [crates.io](https://crates.io/crates/emu198x-bus-sinclair-zx-spectrum) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Spectrum-family ULAs and edge-connector
peripherals implement it, and the Spectrum, Timex, Pentagon and Scorpion
machines call it.

## What it models

The crate models no chip. ULAs, peripherals and machines each implement or
call these traits, so each can be built and published without the others.

- **`Ula`:** how a machine drives a Spectrum-family ULA, one half-cycle at a
  time. The machine ticks the ULA before the CPU, asks whether the CPU's clock
  runs this edge, and reads the interrupt line and the floating bus.
- **`MemoryBus`:** how a ULA reads the screen from the machine's memory, and
  asks whether an address is contended.
- **`FrameTiming` and the `timing` module:** the frame each video configuration
  runs, as data. The configurations are the 48K, the 128K and +2, the
  +2A/+2B/+3, the Pentagon 128 and the Scorpion ZS-256.
- **`Peripheral` and `MemoryIntercept`:** the hooks an edge-connector device
  offers, such as I/O ports, M1 fetches, a clock, and memory paged over the
  machine's own.

The ULAs that implement `Ula` are `emu198x-ferranti-ula-6c001e`,
`emu198x-sinclair-ula-7k010e`, `emu198x-amstrad-ula-40077`,
`emu198x-timex-scld`, `emu198x-pentagon-ula` and `emu198x-scorpion-ula`, over
the shared engine in `emu198x-sinclair-zx-spectrum-ula`. The Interface 1,
Kempston joystick and mouse, Multiface, Beta Disk and DivMMC crates implement
`Peripheral`.

The frame timing is the 48K's Ferranti 6C001E, the 128K and +2's Sinclair
7K010E, the +2A/+2B/+3's Amstrad 40077 gate array, the Pentagon 128 and the
Scorpion ZS-256. It has no NTSC configuration. It holds timing data, not
silicon behaviour, and it does not distinguish revisions within one of those
ULA families. I have not checked whether any of them differs.

## Using it

```rust
use emu198x_bus_sinclair_zx_spectrum::timing::TIMING_128K;
use emu198x_bus_sinclair_zx_spectrum::{MemoryBus, Peripheral};

// A machine gives its ULA a memory to read the screen from.
struct Ram(Vec<u8>);

impl MemoryBus for Ram {
    fn read(&self, addr: u16) -> u8 {
        self.0[usize::from(addr)]
    }
    fn write(&mut self, addr: u16, value: u8) {
        self.0[usize::from(addr)] = value;
    }
    fn is_contended(&self, addr: u16) -> bool {
        (0x4000..0x8000).contains(&addr)
    }
}

// A peripheral implements only the hooks it needs.
struct Joystick;

impl Peripheral for Joystick {
    fn claims_port(&self, port: u16) -> bool {
        port & 0x00FF == 0x1F
    }
    fn read(&mut self, _port: u16) -> u8 {
        0
    }
}

let memory = Ram(vec![0; 0x10000]);
let (line, position) = TIMING_128K.tstate_to_line_pos(14_361);
```

The [API documentation](https://docs.rs/emu198x-bus-sinclair-zx-spectrum) is
on docs.rs.

## How it is checked

Each row is a group of unit tests in the crate's source, mostly in
[`timing.rs`](https://github.com/emu198x/bus-sinclair-zx-spectrum/blob/main/crates/emu198x-bus-sinclair-zx-spectrum/src/timing.rs).
"Reference emulators" means FUSE and libspectrum, which are implementations,
not measurements of hardware.

| Area | Checked against |
|---|---|
| +2A/+2B/+3 display geometry equals the 128K's | Reference emulators: libspectrum's `timings_frame_amstrad_asic` and `timings_frame_ferranti_7c` |
| Pentagon frame length and clock | The ZX Spectrum Next wiki and Grussu's *Spectrumpedia*, named in a code comment; the test asserts a 3.5 MHz CPU and a 20.48 ms frame |
| 48K and 128K frame sizes, clock rates and contention constants | Expected values in the tests, which call them "documented values" and "reference" and name no source |
| Trait defaults for `MemoryBus`, `Peripheral` and `MemoryIntercept` | Expected values in the tests |

No test here compares the crate with a recording from a real Spectrum. I found
none.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Abus-sinclair-zx-spectrum),
where this crate's issues carry the `chip:bus-sinclair-zx-spectrum` label. This
list was last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

These are places where I don't know that the crate is right.

- **Framebuffer size.** The 352 by 296 framebuffer is a little narrower and a
  little taller than a television's window, which the source puts at 364 by
  288. The size follows the ULA's border count. It is left as it is because the
  catalogue's committed frame hashes are taken against these dimensions.
- **Pentagon timing sources.** The Pentagon frame timing cites the ZX Spectrum
  Next wiki and one book, and no other source.

## Not modelled

- **Core machine chips as peripherals.** The ULA's port `$FE`, the AY-3-8912's
  ports and the `$7FFD` and `$1FFD` paging ports are not peripherals. Each
  machine decodes them itself.
- **Beta disk's TR-DOS overlay.** It predates `MemoryIntercept`. The Pentagon
  and Scorpion keep their own machine-side checks for it.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Spectrum model and ULA revision, include the
program or sequence of port accesses, and say what real hardware does and how
you know: a manual page, a recording, or a test from a published suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/bus-sinclair-zx-spectrum/blob/main/crates/emu198x-bus-sinclair-zx-spectrum/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed under MIT or Apache-2.0, whichever you prefer. The repository's
`docs/provenance.md` says how we checked the code.
