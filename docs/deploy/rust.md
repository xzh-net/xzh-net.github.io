# Rust 1.100.1

- 官方网址：https://rustup.rs/

## 1. Windows

### 1.1 安装Rust

下载`rustup-init.exe`并运行，按提示完成安装（默认安装到`C:\Users\<用户名>\.cargo`）

### 1.2 安装验证

```bash
rustc --version     # 查看rust编译器版本
cargo --version     # 查看cargo版本
```

## 2. Linux

### 2.1 安装Rust

通过rustup安装

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

安装成功以后如果无法识别指令，可以手动执行或者重新打开终端
```bash
source "$HOME/.cargo/env"
```

## 3. HelloWorld

1. 初始化

创建一个新的cargo项目，生成Cargo.toml和src/main.rs文件

```bash
mkdir -p /data/workspace
cd /data/workspace
cargo new hello
cd hello
```

进到项目中，你会发现 `src/main.rs` 已经为你写好了最基础的打印代码

2. 运行

```bash
cargo run                     # 编译并运行
cargo build --release         # 发布模式编译，产物在target/release目录下
```
