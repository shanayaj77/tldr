# clisp

> ANSI Common Lisp interpreter, compiler, and debugger.
> See also: `ecl`, `abcl`, `sbcl`.
> More information: <https://www.gnu.org/software/clisp/>.

- Start an interactive Common Lisp session (REPL):

`clisp`

- Run a Lisp file:

`clisp {{path/to/file.lisp}}`

- Execute Lisp expressions without starting the REPL:

`clisp -x "(+ 1 2)"`

- Compile a Lisp file to bytecode:

`clisp -c {{path/to/file.lisp}}`

- Start without loading the initialization file:

`clisp -norc`

- Start quietly, without the banner and goodbye message:

`clisp -q`

- Display version information:

`clisp --version`
