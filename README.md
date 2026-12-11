[![](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

# Tiny RLE — Run-Length Encoding

## Approach

The whole input file is read as a single string and transformed in one
whole-text regex pass:

- `([A-Z])\1*` matches each maximal run of the same uppercase letter;
  the replacement is the run length followed by the letter
  (`count + letter`, e.g. `AAAB` → `3A1B`).
- `\d+\n` matches the leading numeric line (the declared length header);
  it is replaced with an empty string, removing that opening line.
- The program reads the first file found in `/input` and writes the
  encoded result to `/output`, keeping the base name and swapping the
  extension to `.out` (e.g. `/input/test.in` → `/output/test.out`).

Because the encoding is a single whole-text `replace`, newlines inside the
letter data are preserved as-is while the runs themselves are compressed.

## Example

Input contract — a file in `/input` (e.g. `test.in`) whose first line is a
number (the length header) followed by uppercase letters, possibly split
across lines:

```text
11
AAABBB
BBCCD
```

Output contract — the matching file in `/output` (e.g. `test.out`) with the
header line removed and every letter run replaced by `count + letter`.
Newlines in the letter data are preserved, so a run split by a line break
is encoded as separate runs on each line:

```text
3A3B
2B2C1D
```

