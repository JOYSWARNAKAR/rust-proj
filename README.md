# rust-proj

## Install Rust

Install Rust with the official [rustup instructions](https://www.rust-lang.org/tools/install):

- **Linux, macOS, or WSL:** run this command in a terminal and follow the prompts:

  ```sh
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```


Restart your terminal, then verify the installation:

```sh
rustc --version
cargo --version
```

## Run

From the project directory:

```sh
cargo run
```

This builds and runs the app, which prints `Hello, Joy!`.
