# Git Basics

**A small repository for getting comfortable with Git.**

Use it to see how a file moves from a local edit to a staged change and then to a commit. The Python example is deliberately short so the Git steps are easy to follow.

```sh
python3 code.py
git status --short
```

Try changing the message in [code.py](code.py), then use `git diff` to see exactly what changed. Compare the working tree and staging area after your next `git add`.

[Python example](code.py) · [Text file](raja.txt) · [MIT license](LICENSE)
