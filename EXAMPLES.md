# nuzif examples

Worked examples for nuzif: each one shows a small input with a punycode guard problem and the exact report it produces.

## Example 1

```
$ nuzif sample1.txt
nuzif: URL 1: fix (punycode guard)
```

Exit status: 1.

## Example 2

```
$ nuzif sample2.txt
nuzif: URL 2: ok (punycode guard)
```

Exit status: 0.

## Example 3

```
$ nuzif sample3.txt
nuzif: URL 3: fix (punycode guard)
```

Exit status: 1.

