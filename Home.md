<p><sub><a href="https://python.org" title="CPython Home Page"><img src="https://github.com/incusdata/py1st/blob/main/res/w-py-ico.svg?raw=true" height="24px"/></sub></a> <a href="https://github.com/incusdata/py1st#python-first" title="GitHub — Incus Data / Python First">
Python First</a> <!--&#x1F40D;&#x0031;&#xFE0F;&#x20E3; (&#x1F947;)--> Wiki contains pages roughly organised in the order they could be read, much like chapters in a book. Towards the end of many pages, more advanced material may be discussed. Beginners can safely ignore advanced material in the short term — the content can be revisited when appropriate.</p>

[idgh-pylogo-svg]:
   https://github.com/incusdata/py1st/blob/main/res/w-py-ico.svg
   "GitHub — Python Logo"
[idgh-py1st]:
   https://github.com/incusdata/py1st#python-first
   "GitHub — Incus Data / Python First"

# Things First

This wiki and associated [repository][idgh-py1st] contains several pages covering topics deemed appropriate for an introduction to the [Python 3][w-python] scripting language. Example [Python 3.10][p-v310] and [later][p-v311] code, will mostly be in the repository, while the wiki pages will contain references to them, and sometimes code extracts.

The primary focus of all this material, is Python language mastery, and writing *scripts*. No particular applications of Python are covered in any great depth.

[w-python]:
   https://en.wikipedia.org/wiki/Python_(programming_language)
   "Wikipedia — Python (Programming Language)"
[p-v310]:
   https://docs.python.org/3.10/
   "Python Docs — Python 3.10"
[p-v311]:
   https://docs.python.org/3.11/
   "Python Docs — Python 3.10"
[w-cmdline]:
   https://en.wikipedia.org/wiki/Command-line_interface
   "Wikipedia — Command-Line Interface"
[w-shell]:
   https://en.wikipedia.org/wiki/Shell_(computing)
   "Wikipedia — Shell (computing)"
[w-unix-shell]:
   https://en.wikipedia.org/wiki/Shell_(computing)
   "Wikipedia — Unix Shell"
[w-bash]:
   https://en.wikipedia.org/wiki/Bash_(Unix_shell)
   "Wikipedia — Bash (Unix Shell)"
[w-pwsh7]:
   https://en.wikipedia.org/wiki/PowerShell#PowerShell_7
   "Wikipedia — PowerShell # PowerShell 7"

## Prerequisites 

Theoretically it may be possible to learn a programming language without writing and running code, but that would be less than ideal, to say the least. Practice makes perfect and all that jazz.

Having some programming experience will be an advantage, but not strictly required. The same applies to [command-line][w-cmdline] competency. It is immaterial which operating system's character-based [shell][w-shell] is used. However, examples reference [Unix-like shells][w-unix-shell] like [**bash**][w-bash] and [**pwsh** (PowerShell 7)][w-pwsh7].

Any operating system that Python supports will suffice. Where necessary, we shall mention Linux, macOS, and Windows.

### Python Interpreter

To learn and use the [Python][w-python] language, a Python interpreter has to be installed. It should be available on you `PATH`. There are several [implementations][p-alt-impl] of the Python language, but this repository focuses solely on the reference implementation called CPython from [**python.org**][python.org]. Alternative implementations are not covered.

[python.org]:
   https://python.org
   "Python.org — CPython Home Page"
[p-alt-impl]:
   https://www.python.org/download/alternatives/
   "Python — Alternative Implementions"

### Code Editor

Although any text editor will do, you should probably use a [code editor][w-code-editor]. If you have no particular preference, just use [VSCode][w-vscode]; it is [free][ms-vscode-dl] and has [good support][ms-vscode-python] for Python. Make sure `code` (the VSCode executable) is on your `PATH`, for a smoother experience.

If you are using GitHub's [Codespaces][gh-codespaces], you can run VSCode in the browser, if you feel so inclined. Their ‘blank’ template has Python as well as a number of common third party packages installed, including [iPython][w-ipython].

[w-code-editor]:
   https://en.wikipedia.org/wiki/Source-code_editor
   "Wikipedia — Source-Code Editor"
[w-vscode]:
   https://en.wikipedia.org/wiki/Visual_Studio_Code
   "Wikipedia — Visual Studio Code"
[ms-vscode-dl]:
   https://code.visualstudio.com/Download
   "Microsoft — Download Visual Studio Code"
[ms-vscode-python]:
   https://code.visualstudio.com/docs/languages/python
   "Microsoft — VSCode / Python"
[gh-codespaces]:
   https://github.com/codespaces
   "GitHub — Codespaces"
[w-ipython]:
   https://en.wikipedia.org/wiki/IPython
   "Wikipedia — iPython"

# Conventions

We use some arguably ‘unusual’ conventions and Unicode characters.

## Typographical Conventions

We enclose syntax elements in single left & right angle quotation marks: ‹…› (U+2039 & U+203A). As an example: ‹*ident*› is a syntax specifier that means *identifier* or *name*, and ‹*expr*› means *expression*. With that in hand, we can generalise the definition of a variable in Python:

&nbsp;&nbsp;&nbsp;&nbsp; ‹*ident*› `=` ‹*expr*›

It can also appear as follows when we think it is more readable:

&nbsp;&nbsp;&nbsp;&nbsp; `‹ident› = ‹expr›`

But they will still be referenced in running text as ‹*ident*›ifier and ‹*expr*›ession.

A few characters are used as shorthand for common terms:

 * ⇒ &nbsp; is shorthand for: ‘is defined in terms of’ or ‘has the following meaning’ or ‘is composed of the following’ (the context should make it clear).
 * –t–› &nbsp; is shorthand for: ‘has the following type’.
 * ‖ &nbsp; means ‘alternative’ or ‘or’.
 * ≡ &nbsp; is shorthand for: ‘equivalent to’.

## Scripts & Snippets

A complete Python script will always start with the following [shebang][w-shebang] (or *hash-bang*):

&nbsp;&nbsp;&nbsp;&nbsp; `#/usr/bin/env python3`

Here is an example [**hyby.py**][idgh-py1st-simple-hyby.py] (“high buy period pie”) complete script:

```py
#!/usr/bin/env python3
"""Hello, World Example"""

print("Hello, World!")
print("Goodbye.")
```

Code snippets (partial code), will not have a shebang line. If a code extract represents lines that belongs to a larger body of code, then we will indicate that with `···`.

```py
···
print("Hello, World!")                #← from `hello.py`(4).
···
```

[idgh-py1st-simple-hyby.py]:
   https://github.com/incusdata/py1st/blob/main/src/simple/hyby.py
   "GitHub — Incus Data / Python First / Simple / hyby.py"

## Interactive Conventions

Interactive examples in a Python [REPL][w-repl] (Read-Eval-Print-Loop), will appear in a code block, with the prompt indicated by ‘`>>`’; while continuation line prompts will start with ‘`··`’. Output will shown either in a comment if there is space on the same line causing the output ‘`#→…`’, or on the following line or lines.

```py
>> print("Hello, World!")              #→ Hello, World!
>> print(                              #← incomplete statement
··   "Hello,\nWorld!")                 #  that ends here.
#→ Hello,
#→ World!
```

In examples involving operating system shells, the prompt will be indicated with `$>`. The rest of the conventions are from above. Where appropriate, we will indicate whether a Linux shell or PowerShell is used with: `sh` or `pwsh` respectively; when command-lines are the same in both type of shells, we will not mention anything.

```sh
#= sh
$> echo $PATH | tr ':' '\n'
#= pwsh
$> $Env:PATH -split [IO.Path]::PathSeparator 
```

[w-shebang]:
   https://en.wikipedia.org/wiki/Shebang_(Unix)
   "Wikipedia — Shebang (Unix)"
[w-repl]:
   https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop
   "Wikipedia — Read-Eval-Print-Loop"

# Resources

A non-exhaustive list of categorised resource which may be useful is below.

## Python Distributions

 * **[CPython][python.org]** — The one, the only, the official, Python language implementation. Well, there *are* others.

 * **[Anaconda][ac-python-home]** — Free and commercial versions, and is one of the ‘batteries-included’ scientifically-minded distributions. It is arguably the most popular of the larger distributions. An alternative is [Miniconda][conda-mini-doc] (see the  [downloads][conda-mini-dl]). It has its **conda** package manager.

 * **[ActivePython][as-activepython]** — ActiveState provides free and commercial versions of various tools and languages. It is probably one of the most newbie-friendly options to get a working Python and some Windows-specific accoutrements.

* **[WinPython][gh-winpy]** — Windows-only, with all the accessories you need, including Spyder3. Its main advantage is that it does not require installation. Its ‘installer’ simply extracts all the parts to a directory of your choice. Optionally, it can ‘register’ itself with Windows to become your global or *system* Python installation. Another advantage is that users can work with **[pip][pypa-pip]**, in addition to the custom GUI (Graphical User Interface) package manager of WinPython.

| &#x002A;&#xFE0F;&#x20E3; **DISCLAIMER** |
| :-------------------------------------- |
| We do not claim suitability of these resources for your requirements. No affiliation with associated individuals, groups, companies, or ideologies, exists. We do not necessarily endorse, nor are we endorsed by, any of the aforementioned. ([WANL](# "We Are Not Lawyers")) |

[conda-mini-doc]:
   https://docs.conda.io/en/latest/miniconda.html
   "Conda Docs — Miniconda"
[conda-mini-dl]:
   https://conda.io/en/latest/miniconda.html
   "Conda — Miniconda downloads"
[as-activepython]:
   https://www.activestate.com/products/python/
   "ActiveState ActivePython Home"
[pyh-spyder-docs]:
   https://docs.spyder-ide.org/current/index.html
   "Spyder Documentation"
[ac-python-home]:
   https://store.continuum.io/cshop/anaconda
   "Anaconda Python Home"
[gh-winpy]:
   https://github.com/winpython/winpython 
   "GitHub — WinPython"
[gh-winpy-rel]:
   https://github.com/winpython/winpython/releases
   "GitHub — WinPython Releases"
[pypa-pip]:
   https://pip.pypa.io/en/stable/
   "PyPa — pip Documentation"

----

# Experiments

ℹ️ ✅⚠️❌‼️⛔️

> **⚠️ WARNING** — Do not do this.

> **‼️ BAD** — Do not do this

