<p align="center">
  <img src="assets/icon.svg" alt="TermOxide" width="128">
</p>

<h1 align="center">TermOxide</h1>

<p align="center">A framework for building terminal user interfaces in Rust.</p>

## What TermOxide is

TermOxide lets you write a terminal user interface (TUI) the way you would write a modern web UI. You describe the interface as a tree of nodes and keep its state in reactive signals. When a signal changes, the framework redraws only the parts of the screen that depend on it.

- **Reactive:** state lives in signals. Reading a signal inside a view subscribes that view to it, and writing the signal schedules a redraw of everything that depends on it.
- **Declarative:** views are built with a node builder, or with the `rsx!` macro, instead of drawing cells by hand.
- **Styled:** a typed style value (colours, text attributes, borders, padding, flex layout) is resolved, inherited and laid out into terminal cells.
- **One loop:** the framework owns the terminal, the input thread and the input, update, build, render cycle, so your app only contains its own logic.

The terminal backend is [ratatui](https://ratatui.rs) on top of [crossterm](https://github.com/crossterm-rs/crossterm).

## How to run it

### Requirements

- Rust **stable**, installed with [rustup](https://rustup.rs). The workspace uses edition 2024.
- Rust **nightly**, for formatting only: `rustup toolchain install nightly`.
- Nix users can run `nix develop` instead: the flake provides the whole toolchain.

### Build and test

```sh
cargo build --workspace --all-features
cargo test --workspace --all-features
cargo doc --workspace --no-deps --all-features --open   # API docs
```

### Run a demo

```sh
cargo run --manifest-path demos/external_app/Cargo.toml         # keyboard
cargo run --manifest-path demos/external_app_mouse/Cargo.toml   # keyboard and mouse
```

Press `q` or `Ctrl+C` to quit.

### Use TermOxide in your app

Depend on the `termoxide` crate, then:

1. keep your state in `termoxide_reactive::Signal`;
2. build your view with `termoxide_rendering::builder`;
3. start everything with `termoxide::run_with_app`.

The apps in [`demos/`](demos) are small, complete examples to start from.

## How the project is organised

```text
Cargo.toml               the workspace: every crate below is a member
crates/
  termoxide              the entry point: run_with_app and the main loop
  termoxide_reactive     signals, effects and owners (the reactive core)
  termoxide_rendering    the view node tree, the render loop, buffer diffing and event routing
  termoxide_layout       the style value, inheritance, layers and layout
  termoxide_event        keyboard, mouse and resize events from the terminal
  termoxide_macros       procedural macros, such as rsx!
  termoxide_e2e          end to end tests through a real pseudo terminal
demos/                   standalone example apps, each with its own Cargo.toml
assets/                  images used by the docs
.githooks/               pre-commit and commit-msg hooks
.github/                 CI workflows, issue and pull request templates
rustfmt.toml             formatting rules (some need nightly rustfmt)
flake.nix                Nix development shell
```

Data flows one way through the crates:

1. `termoxide_event` reads an event from the terminal;
2. the app updates a signal from `termoxide_reactive`;
3. `termoxide_rendering` rebuilds the views that read that signal;
4. `termoxide_layout` styles them and places them in cells;
5. only the cells that changed are written to the terminal.

## How to contribute

[CONTRIBUTING.md](CONTRIBUTING.md) covers the development setup, the branch and commit conventions, the labels and the pull request process.

Everyone taking part in the project follows the [TermOxide code of conduct](https://github.com/TermOxide/.github/blob/main/CODE_OF_CONDUCT.md).

## License

BSD 2-Clause, see [LICENSE](LICENSE).
