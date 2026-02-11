# bitrotate

bitrotate is a command-line utility written in Rust that rotates the
contents of a file by one bit to the left or right across the entire
bitstream.

The tool is implemented using streaming I/O to support large files while
maintaining constant memory usage, with an emphasis on correctness and
production-quality error handling.

## Usage

```bash
cargo build --release
./target/release/rotate left  in-file out-file
./target/release/rotate right in-file out-file
```

## Notes

- Rotation is over the whole file bitstream, not per-byte.
- Implementation is streaming (does not load whole file into memory).
- Empty input produces empty output.
- For right, we seek once to read the last bit, then stream forward.

## Quick demo commands

```bash
cargo test
cargo run -- left  Cargo.toml /tmp/out.bin
cargo run -- right Cargo.toml /tmp/out2.bin
```
