For most things we should follow [PEP8](https://www.python.org/dev/peps/pep-0008/) and [PEP257](https://www.python.org/dev/peps/pep-0257/) unless there's a good reason not to.

PEP8 doesn't specify what to use for quoting strings. For consistency we should use single quotes. If a quoted string contains a single quote it's better to quote it with double quotes than to escape the single quote.

For example, these are both correct:

```python
example_a = 'This is a correctly quoted string.'
example_b = "So's this one, but only because it contains a single quote."
```

My preference is to not shy away from having additional vertical space (though never more than one consecutive blank line, or two between classes) because I think it increases readability.

One deviation from PEP257 I prefer is to always have the opening and closing `"""` for docstrings on separate lines because it's easier for me to read.

I prefer a blank line before `if`, `for`, and `return` statements.

## Variable naming

Variable names should always be lower-cased and split by underscores at word boundaries. For referring to a class like `UserData` the format would be `user_data`, for example.