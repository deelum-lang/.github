<a href="https://deelum-lang.github.io/">
  <img src="https://raw.githubusercontent.com/deelum-lang/.github/main/profile/deelum.png" width="100%" alt="Deelum — Write code in English.">
</a>

<p align="center">
  <a href="https://deelum-lang.github.io/downloads/"><strong>Download Deelum</strong></a> &nbsp; · &nbsp;
  <a href="https://deelum-lang.github.io/docs/">Docs</a> &nbsp; · &nbsp;
  <a href="https://deelum-lang.github.io/examples/">Examples</a> &nbsp; · &nbsp;
  <a href="https://github.com/deelum-lang/deelum/releases">Releases</a> &nbsp; · &nbsp;
  <a href="https://github.com/deelum-lang/deelum">Source</a>
</p>

**Deelum is an open-source programming language for writing executable instructions in English.** You define what each step does, review how the compiler reads it, and run the program offline on Windows, macOS or Linux.

### Teach the compiler your vocabulary

Suppose you’re keeping score for a club. Define what a bonus means once, then use that phrase wherever you award points.

```text
phrase "award {player} a bonus of {value}" means add {value} to {player}

Start score at 18 then award score a bonus of 7.
If score is greater than or equal to 25 then display "Promoted" otherwise display "Keep playing".
assert score == 25
```

The score reaches **25** and the program prints **Promoted**. Change the bonus to 6 and the last line catches the difference.

<details>
<summary><strong>Run the bundled example on your computer</strong></summary>

[Install Deelum](https://deelum-lang.github.io/downloads/), then open a terminal in a fresh folder.

```sh
deelum examples
deelum translate deelum-examples/club.dlml
deelum review deelum-examples/club.dlml
deelum run deelum-examples/club.dlml --locked
```

Check that the translation matches your intent before approving it. The [review lock](https://deelum-lang.github.io/docs/#review) lets you reuse the steps you approved.

</details>

### Build with Deelum

| What you want to do | Where to start |
| --- | --- |
| Change a program and see the result immediately | [Try the browser demo](https://deelum-lang.github.io/) |
| Sort orders and total the two largest amounts | [Explore a data pipeline](https://deelum-lang.github.io/examples/#data) |
| Build a desktop interface with buttons | [Run the calculator](https://deelum-lang.github.io/examples/#calculator) |
| Share an app with someone who hasn’t installed Deelum | [Pack a standalone executable](https://deelum-lang.github.io/docs/#pack) |

### Found a sentence Deelum misreads?

[Open an issue](https://github.com/deelum-lang/deelum/issues/new) with the smallest `.dlml` example you can share, what you expected, and what Deelum did. Include your operating system and the output of `deelum --version`.

<p align="center">
  <a href="https://github.com/deelum-lang/deelum"><strong>Language &amp; compiler</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/deelum-lang/deelum-lang.github.io"><strong>Website &amp; docs</strong></a>
</p>
