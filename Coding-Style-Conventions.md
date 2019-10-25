# General Rules

- We follow the coding style defined by [PEP 8](https://www.python.org/dev/peps/pep-0008/).
  - As an exception, we extend the maximum line length to 99 characters.
- We have some additional, project-specific conventions.
  - Please refer to "Optuna Specific Conventions" section of this page. 
- We use comment-style type annotation for compatibility with Python 2:
  - [PEP484](https://www.python.org/dev/peps/pep-0484/)  
  - [Syntax cheat sheet](http://mypy.readthedocs.io/en/latest/cheat_sheet.html)

# Optuna Specific Conventions

### [MUST] Block and inline comments are supposed to be sentence(s)

```python
# This is a good example.
# bad example
# Bad example
```