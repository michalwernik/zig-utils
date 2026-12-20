# zig-utils

I’m reimplementing Unix command-line tools in Zig, starting with `sort`.
The current version reads lines from standard input, sorts them by byte value and writes them to standard output. It keeps duplicate lines.

## Try it

Tested with Zig 0.16.0. From the repository root:

```sh
zig build-exe sort.zig
printf 'zig\napple\nzig\n' | ./sort
```

```text
apple
zig
zig
```

Use `./sort < input.txt` to read a file. The `./` matters: it runs the local binary rather than your system’s `sort`.

## Scope

[sort.zig](sort.zig) copies each line into memory before sorting. The input buffer is 4 KiB, so very long lines can fail. The program does not implement file arguments, flags or locale-aware ordering. For simple text input, compare its output with `LC_ALL=C sort`.
