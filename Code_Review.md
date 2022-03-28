# How to do a code review

PLOT TWIST: This page won't tell you how to do a code review.  However, this page *will* list some commands/utilities available to ensure your code is beautifully compliant.  Execute these commands in the CDE, from the repo directory.

## Python

```
pycodestyle --max-line-length=100 ./
find . -type f -name "*.py" | xargs pylint --score=no
```

If `pycodestyle` and `pylint` both approve, you can be reasonably assured that your Python code is beautifully PEP-8 compliant.

## C

TO DO: DON'T DO NOW