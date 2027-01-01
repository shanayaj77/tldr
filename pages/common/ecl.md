# ecl

> Embeddable Common Lisp implementation with a compiler that translates Lisp to C.
> See also: `abcl`, `clisp`, `sbcl`.
> More information: <https://common-lisp.net/project/ecl/main.html>.

- Start an interactive Common Lisp session (REPL):

`ecl`

- Load a Lisp file, then start the REPL:

`ecl --load {{path/to/file.lisp}}`

- Run a Lisp file as a script and exit:

`ecl --shell {{path/to/file.lisp}}`

- Evaluate a Lisp expression, then start the REPL:

`ecl --eval "(+ 1 2)"`

- Compile a Lisp file to native code:

`ecl --compile {{path/to/file.lisp}}`

- Start without loading the initialization files:

`ecl --norc`

- Display version information:

`ecl --version`
