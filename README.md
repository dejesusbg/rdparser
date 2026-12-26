<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="rdparser">
  </picture>
</h1>

<p align="center"><b>Write some maths, and see if it makes sense.</b><br>A small calculator that shows how computers read.</p>


rdparser checks if an expression is well written. If it is, it gives you the answer. If it isn't, it rejects it.

## What you can write

| You write | It says |
|---|---|
| `2+3*4` | 14.0 |
| `(2+3)*4` | 20.0 |
| `2*-3` | -6.0 |
| `10/4` | 2.5 |
| `3+4*2/(1-5)^2` | 3.5 |
| `2+*3` | Rejected input |
| `(2+3` | Rejected input |

## How it reads

1. **It splits the text into pieces:** numbers, signs and brackets.
2. **It checks the order,** with the rules of a grammar. After a `+`, for example, there has to be a number or a bracket.
3. **It rearranges them** so there are no brackets: `2+3*4` becomes `2 3 4 * +`.
4. **It solves it** from left to right.

[See each step in detail](docs/details.md)

## Get it

You need [Java](https://adoptium.net) 14 or later. Then:

```sh
git clone https://github.com/dejesusbg/rdparser.git && cd rdparser
javac -encoding UTF-8 -d out src/data/*.java src/test/*.java
java -cp out test.RDParser
```

## How to use it

1. **Write an expression** in the window that opens, and press Return.
2. **Look at the answer.** It asks for another one after that.
3. **Click Cancel** when you're done.

## Can you trust it?

It's for learning, so a few things aren't like in your calculator:

- `2^3^2` is 64. It goes from left to right, and in maths it would be 512.
- `-2^2` is 4, not -4. It takes the minus as part of the number.
- It keeps about 7 digits, so long numbers are rounded.

## Questions

**Why was my expression rejected?** Look at the Terminal. It says which piece it didn't expect.

**Does it have functions, like `sin`, or letters, like `x`?** No. Only numbers, `+`, `-`, `*`, `/`, `^` and brackets.

**What does the name mean?** Recursive descent parser. It's a way of reading that starts with the whole expression and goes down to each number.

## Want to help?

Making `^` go from right to left would be a great first change. [Open an issue](https://github.com/dejesusbg/rdparser/issues) or send a pull request.

[MIT license](LICENSE)
