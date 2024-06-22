I've often struggled with the following question in Bash. How do I accomplish all three of the following things at one time?

1. Print an error message to stderr.
2. Ensure the error message is hard-wrapped to some width in the user's console. (In my case, I want it to be 80 characters.)
3. Ensure the code that prints the error message is hard-wrapped to some width in the source code. (In my case, I also want this to be 80 characters.)

I've actually run into this problem elsewhere, and I'm sure every language/framework has a different way of solving the problem.

Yesterday, I found a solution that works well in Bash. Here's an example, inspired by [the current version of _npm-audit-fix-and-push_](https://github.com/openjck/dotfiles/blob/c12e58c2db4edb98b2f03ca7d9912791e7330377/bin/npm-audit-fix-and-push):

```bash
if true; then
  >&2 cat <<'EOF'
Error: Working directory is dirty. Stash or commit any changes. Then, run this
command again.
EOF
  exit 1
fi
```

The conditional (`if true`) is obviously not needed, since it does nothing useful in terms of program flow, but it's shown here to give an example of what this solution looks like when the surrounding code is indented.

In the end, the formatting of the error message in the code is identical to its formatting on the console. Therefore, it's hard-wrapped in both places, and developers don't need to mess around with quoting to make both source code and output hard-wrapped to the same width.