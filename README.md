# bitrotate

bitrotate is a command-line utility written in Rust that rotates the
contents of a file by one bit to the left or right across the entire
bitstream.

The tool is implemented using streaming I/O to support large files while
maintaining constant memory usage, with an emphasis on correctness and
production-quality error handling.
