# A pull request the check stops

`en.json` is an invented strings file for Fernway, the fictional company in this repo. In
the pull request, one string changes:

```diff
-  "settings.api.help": "Create an API key in the Developer Console.",
+  "settings.api.help": "Create an APIkey in the Dev Portal.",
```

The check reads every string in the file and fails the pull request:

```text
$ python content-skill/scripts/check_text.py examples/pr-demo/en.json
examples/pr-demo/en.json:settings.api.help:11: spelling or spacing 'APIkey'. Write 'API key'.
examples/pr-demo/en.json:settings.api.help:25: Don't use 'Dev Portal', because it's another name for the Developer Console. Use 'Developer Console' instead.
$ echo $?
1
```

The author takes the suggested changes, "Create an API key in the Developer Console.", the
check passes, and nothing else in the file is flagged. The check isn't a spell checker: it
catches this typo because "API key" is a glossary term.

`copy-check.yml` shows how to run it on every pull request that changes a strings file.
