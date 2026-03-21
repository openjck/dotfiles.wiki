**tl;dr:** The following prints an error message to stderr that is hard-wrapped at 80 characters, with the source code also hard-wrapped at 80 characters. Variables can optionally be included in the message. To change the width of the printed message, provide a `--width` argument to the `fold` command (e.g., `fold --spaces --width 120`). To print to stdout, just remove the `>&2`. The `if` statement can be removed; it's just there to give an example of what happens when this is done at a non-root indent level.

```bash
if true; then # This can be removed, along with "fi" below.
  >&2 fold --spaces <<EOF
Error: There is already file named "${ARGS[DIRECTORY]}", so a directory named \
"${ARGS[DIRECTORY]}" cannot be created.
EOF
fi
```

# More information

I've often struggled with the following question in Bash: How do I accomplish all three of the following things at the same time?

1. Print an error message to stderr.
2. Ensure the error message is hard-wrapped to some width in the user's console. (In my case, I want it to be 80 characters.)
3. Ensure the _code_ that prints the error message is hard-wrapped to the same width.

I've run into this problem elsewhere, and I'm sure every language/framework has a different way of solving it. When you're a perfectionist like me (not always a good thing), you find strange dilemmas like this.

I found a solution that works well in Bash. Here's an example, inspired by [_npm-audit-fix-and-push_](https://github.com/openjck/dotfiles/blob/c12e58c2db4edb98b2f03ca7d9912791e7330377/bin/npm-audit-fix-and-push):

```bash
if true; then # This can be removed, along with "fi" below.
  >&2 cat <<'EOF'
Error: Working directory is dirty. Stash or commit any changes. Then, run this
command again.
EOF
fi
```

The conditional (`if true`) obviously isn't needed, since it does nothing useful in terms of program flow, but it's shown here as an example of what this solution looks like when it appears at some level of indentation.

In the end, the formatting of the error message in the source code is identical to its formatting on the console. Therefore, it's hard-wrapped in both places, and developers don't need to mess around with complex quoting and concatenation to do it.

## Variations

### Printing to stdout

To print the message to stdout, just remove the `>&2` redirection on the second line.

### Hard-wrap the console message to a smaller width

To hard-wrap the console message to a smaller width than the source code, use `fold` instead of `cat`. Here's an example where the source code is hard-wrapped at 80 characters and the console message is hard-wrapped at 20 characters:

```bash
if true; then # This can be removed, along with "fi" below.
  >&2 fold --spaces --width 20 <<'EOF'
Error: Working directory is dirty. Stash or commit any changes. Then, run this
command again.
EOF
fi
```

### Hard-wrap the console message to a larger width

To hard-wrap the console message to a _larger_ width than the source code, use fold combined with `\` at the end of each line to prevent newlines from being preserved, like this:

```bash
if true; then # This can be removed, along with "fi" below.
  >&2 fold --spaces --width 100 <<EOF
Error: This is a message that is very very very very very very very very very \
very very very very very very very very very very very very very very very long.
EOF
fi
```

### Printing a string that contains a variable

To print a string that contains a variable, [as I once did in _mei_](https://github.com/openjck/dotfiles/blob/993072e8011ed0556a5fd63dc4b472e4f288fcd2/bin/mei#L90-L93), omit the single quotes around `'EOF'` and use `fold` to ensure text wrapping takes the length of the variable into account. As in the previous example, be sure to include a backslash (`\`) at the end of every line. like this:

```bash
if true; then # This can be removed, along with "fi" below.
  >&2 fold --spaces <<EOF
Error: There is already file named "${ARGS[DIRECTORY]}", so a directory named \
"${ARGS[DIRECTORY]}" cannot be created.
EOF
fi
```

This solution works even if there are no variables being printed, so it's a pretty good approach in general, and if one uses it now, they won't need to modify it if they do end up printing variables in the future.

### Keeping the message indented in source code

To indent the message in source code (i.e., `    Error: Working...` instead of (`Error: Working...`), you may need to use `tr`, `sed`, or some other solution to trim the the extra spaces that appear before the text.