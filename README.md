# R E A P

Leave TODOs littered all about your codebase? Use `reap` to collect and navigate them!

Write your TODO comments in a structured way, like so:

```c
// TODO @tag @tag2 : One-line summary/description
```

`reap` parses these todos, and produces json output. With command-line arguments, you can use `reap`'s interface
to navigate your todos, view their surrounding context, and filter by specific tags.

Simply run with 
```bash
gab@0.1.4 run reap@0.1.0 < my/example.txt
```
To print to stdout with JSON. To use the UI portion, use the `gui` or `tui` arg.

```bash
gab@0.1.4 run reap@0.1.0 gui < my_example.txt
```

