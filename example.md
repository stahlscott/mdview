# mdview example

Intro paragraph before the first section, with **bold** and a [link](https://example.com).

## Draft to Alice

Hi Alice, this has **bold**, *italic*, ~~struck~~, `inline_code` and a [link](https://example.com/docs).

- flat one
- flat two
- flat three

1. first
2. second

## Draft to Bob

Nested list:

- Parent item
  - Child item with `code`
    - Grandchild item
  - Second child
- Second parent

| Service | Requests | Errors | Note |
|---|---:|---:|---|
| checkout | 1204 | 3 | retry storm on Tuesday |
| search | 88 | 0 | ok |

### Next steps

```sql
select count(*) from orders where created_at > now() - interval '1 day';
```

## For you to review

This is a long paragraph that should wrap naturally in the browser and paste into Slack as a single paragraph with no hard line breaks, no leading spaces and no padding at the end of each line, which is the main complaint about copying from glow in a terminal.

> A quoted line.
