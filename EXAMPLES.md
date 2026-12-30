# jevix examples

Worked examples for jevix: each one shows a small input with a crc scan problem and the exact report it produces.

## Example 1

```
$ jevix sample1.txt
jevix: digest 1: ok (crc scan)
```

Exit status: 0.

## Example 2

```
$ jevix sample2.txt
jevix: digest 2: warn (crc scan)
```

Exit status: 1.

## Example 3

```
$ jevix sample3.txt
jevix: digest 3: fix (crc scan)
```

Exit status: 1.

