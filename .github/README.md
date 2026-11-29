<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dev_unstable-wordmark-light.png">
    <img alt="dev_unstable" src="dev_unstable-wordmark.png" width="480">
  </picture>
</p>

<p align="center">Experiments on <a href="https://github.com/microlift/rosemary">Rosemary</a> for <a href="https://github.com/nunreasonable/ginrose">Ginrose</a>, before they are ready for <a href="https://github.com/nunreasonable/rosemary/tree/dev_production">dev_production</a>.</p>

> [!WARNING]
> Nothing here is tested enough to rely on, and the branch can break without
> notice. It is also well behind upstream `main`. For the
> build Ginrose ships, use
> [dev_production](https://github.com/nunreasonable/rosemary/tree/dev_production);
> for Rosemary itself, [microlift/rosemary](https://github.com/microlift/rosemary).
> Rosemary's README is in this branch too, as [README.md](../README.md).

## What is here

Work on frame pacing and Metal performance in Roblox:

- swapchain copies retired as the device's later work completes, and the time
  presented handlers wait, measured;
- descriptor sets reused when a command buffer already wrote the same
  contents, with their keys hashed with Fx;
- Metal encoders recorded on a thread of their own, with
  `ROSEMARY_METAL_RECORD_THREAD`;
- the pointer warped on Wayland through a momentary lock;
- traces of how the main run loop sleeps, with `ROSEMARY_METAL_STATS`, and of
  display link timing.

What proves useful moves to `dev_production` or to a pull request upstream.

## Build

There is no prebuilt binary. Rust 1.96 or newer, as this branch's CLAUDE.md says, and on
Debian-based systems
`build-essential pkg-config libcurl4-openssl-dev zlib1g-dev libsdl3-dev libglu1-mesa libxkbcommon-dev`.

```sh
git clone -b dev_unstable https://github.com/nunreasonable/rosemary.git
cd rosemary
cargo build --release --bin rosemary
```

To try it with a native Ginrose install, `ginrose rosemary target/release/rosemary`.
To go back, run `ginrose setup` and choose Download Ginrose's Rosemary.

## License

GPL-3.0, as upstream.
