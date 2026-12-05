# qakih examples

Worked examples for qakih: each one shows a small input with a unicode stats problem and the exact report it produces.

## Example 1

```
$ qakih sample1.txt
qakih: table 1: warn (unicode stats)
```

Exit status: 1.

## Example 2

```
$ qakih sample2.txt
qakih: table 2: ok (unicode stats)
```

Exit status: 0.

## Example 3

```
$ qakih sample3.txt
qakih: table 3: fix (unicode stats)
```

Exit status: 1.

