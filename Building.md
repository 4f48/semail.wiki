## Building the SE-Mail server from source
> [!NOTE]
> This guide assumes you have GNU/Linux installed on your x86_64 system.

> [!WARNING]
> SEMail is still in heavy development. The process of building a binary may change at times and remain undocumented. If you experience issues, feel free to open an issue, or [email me](mailto:0x4f48@proton.me) for support.

### 1. Install Rust
> You can skip this if you already have it.  

Run this command in your terminal:
``` bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### 2. Clone the repository
``` bash
git clone https://github.com/4f48/semail.git
```
Doesn't work? Use the mirror repository instead:
> [!WARNING]
> The mirror repository may be a few commits out of date. It pulls changes from GitHub every 8 hours.
``` bash
git clone https://git.4f48.dev/0x4f48/semail.git
```

### 3. Just build it!
Open the `/server` directory inside the repository in your terminal and run
``` bash
cargo build --release
```

This might take a while, so you might as well have a cup of tea now :tea:

## Building the SE-Mail client from source

### 1. Install Node v20 (LTS)
> You can skip this if you already have it.

Refer to NodeJS' install instructions here: https://nodejs.org/en/download/package-manager  

### 2. Install PNPM
> You can skip this if you already have it.

Run this in your terminal:
``` bash
npm i -g pnpm@latest
```

### 3. Clone the repository
``` bash
git clone https://github.com/4f48/semail.git
```
Doesn't work? Use the mirror repository instead:
> [!WARNING]
> The mirror repository may be a few commits out of date. It pulls changes from GitHub every 8 hours.
``` bash
git clone https://git.4f48.dev/0x4f48/semail.git
```

### 4. Install dependencies
Open the `/client` directory inside the repository and run this in your terminal:
``` bash
pnpm i
```
This might take a while, so you might as well have a cup of tea now :tea:

### 5. Just build it!
Run this in your terminal:
``` bash
pnpm build
```

> [!TIP]
> If you want to try running the SEMail client on your local machine instead, you can run this in your terminal instead:
> ``` bash
> pnpm dev
> ```