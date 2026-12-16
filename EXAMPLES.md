# jozok-ansi-lint examples

Worked examples for jozok-ansi-lint: each one shows a small input with a ansi lint problem and the exact report it produces.

## Example 1

```
$ jozok-ansi-lint sample1.txt
jozok-ansi-lint: line 1: ok (ansi lint)
```

Exit status: 0.

## Example 2

```
$ jozok-ansi-lint sample2.txt
jozok-ansi-lint: line 2: ok (ansi lint)
```

Exit status: 0.

## Example 3

```
$ jozok-ansi-lint sample3.txt
jozok-ansi-lint: line 3: warn (ansi lint)
```

Exit status: 1.

