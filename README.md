# Broken Keyboard — Grok Python Solution (Module 4.3)

A tiny, tested Python solution for Grok Learning's "Broken Keyboard" problem, where three keys on the keyboard produce the wrong output and you have to repair a line of text.

## The problem

When the user types, the keyboard mangles three letters:

| They meant to type | What appears |
|---|---|
| `a` | `%%` |
| `e` | `##` |
| `o` | `###` |

Your program reads one line with `input()`, repairs it, and prints the corrected sentence. For example, `H##ll### w###rld` should become `Hello world`.

## The solution

```python
line = input()
line = line.replace('%%', 'a')
line = line.replace('###', 'o')
line = line.replace('##', 'e')
print(line)
```

## Why the order matters

`str.replace()` works left to right and replaces every non-overlapping match. The pattern `###` (o) contains `##` (e) inside it, so if you replace `##` first, every `###` is destroyed before it can become `o` — `H##ll###` would wrongly become `Helle#`. Replacing the longer pattern `###` before the shorter `##` avoids that trap. The `%%` to `a` replacement does not overlap with either hash pattern, so it can go first.


## About the author

**Usama Khan** is CEO of World Ranker Agency, a guest posting agency, and an SEO expert with 5 years of experience. He has helped multiple students learn SEO and guest posting, works on multiple projects and websites, and helps brands publish on trusted, good domains at affordable prices through personal author sites. He also shares quality AI and Python content at [Best AI Tool](https://bestaitool.it.com/).

More from the author: [Medium](https://medium.com/@bestaitool786) · [DEV](https://dev.to/bestaitool786) · [official Python documentation for str.replace()](https://docs.python.org/3/library/stdtypes.html#str.replace)

If you want the full walkthrough with worked examples, this guide to the [broken keyboard grok answer](https://bestaitool.it.com/what-is-broken-keyboard-grok-answer/) explains each step. If your code passes the sample but fails the hidden tests, see [how to fix Broken Keyboard Grok errors](https://bestaitool.it.com/how-to-fix-broken-keyboard-grok-errors/) for the common causes. For a deeper look at the replacement logic, read [how to remove broken keys in Python for Grok](https://bestaitool.it.com/how-to-remove-broken-keys-in-python-grok/) and [how Python replace handles overlapping patterns](https://bestaitool.it.com/how-does-python-replace-work-overlapping-patterns/).

## Test it yourself

```text
Input:  Th## c%%t s%%t ###n th## m%%t
Output: The cat sat on the mat
```

## Key takeaways

- Strings are immutable in Python, so always reassign: `line = line.replace(...)`.
- Replace longer, overlapping patterns before shorter ones.
- No loops or conditionals are needed — three `replace()` calls are enough.
