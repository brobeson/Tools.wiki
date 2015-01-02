# Pre-Commit Hook
The pre-commit hook looks at the files staged for commit. Any with filenames of _*.vim_, and with the line "Last Change.*$", have that line changed. The date of the commit is inserted. For example, if one commits changes to _vim/vim/syntax/cpp.vim_ on 2015 January 1, the contents of _cpp.vim_ would change to:
```
Last Changed: 2014 January 1
```