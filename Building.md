## Building the SE-Mail server from source
> [!NOTE]
> This guide assumes you have GNU/Linux installed on your x86_64 system.

### 1. Install Rust
> You can skip this if you already have it.  

Run this command in your terminal:
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### 2. Clone the repository
```
git clone https://github.com/4f48/semail.git
```
Doesn't work? Use the mirror repository instead:
> [!WARNING]
> The mirror repository may be a few commits out of date. It pulls changes from GitHub every 8 hours.
```
git clone https://git.4f48.dev/0x4f48/semail.git
```

### 3. Just build it!
Open the `/server` directory inside the repository in your terminal and run
```
cargo build --release
```
> [!TIP]
> You can just run `cargo build` for faster build times, with the compromise of performance and higher memory usage

This might take a while anyway, so you might as well have a cup of tea now :tea:
