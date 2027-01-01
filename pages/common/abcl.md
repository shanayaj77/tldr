# abcl

> Common Lisp implementation running on the Java Virtual Machine.
> See also: `ecl`, `clisp`, `sbcl`.
> More information: <https://common-lisp.net/project/armedbear/>.

- Start an interactive Common Lisp session (REPL):

`abcl`

- Load a Lisp file, then start the REPL:

`abcl --load {{path/to/file.lisp}}`

- Evaluate a Lisp expression, then start the REPL:

`abcl --eval "(+ 1 2)"`

- Run a Lisp file in batch mode and exit without starting the REPL:

`abcl --batch --load {{path/to/file.lisp}}`

- Start without loading the initialization file:

`abcl --noinit`

- Start without printing the startup banner:

`abcl --noinform`
