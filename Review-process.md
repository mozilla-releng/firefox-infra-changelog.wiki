Outlined below are the required checks that your PR needs to meet for it to be r+ and merged.
* **Active Issue** - even if it's a typo. PR without linked issue, will not be r+. Exception to this are "Update Data" PRs.
* **Details inside the PR** - Keep title short and to the point, while offering as much information as possible in the description box. Tell us what changed and why
* **New functions** - DocStrings are mandatory.
* **No test files/data** - Because we always seem to be adding extra files or code that's not needed in master.
* **Commenting code** - Comments should be used to explain code or decisions, not to quickly "disable code block".
* **Naming conventions** - Created a new constant? CAPITAL LETTERS. new function name? use_proper_formatting_for_the_name. and so on. Read here the [Python Naming Conventions](https://www.python.org/dev/peps/pep-0008/#naming-conventions)
* **Flake8/pyLint** - While respecting the recommendations from those packages, keep in mind... they are recommendations. If you want to break lines, please break it at a good part, not between two () if possible.
