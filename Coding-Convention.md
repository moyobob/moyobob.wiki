# Coding Convention

Coding convention guide for this project

## Typescript

Basically, follow [Typescript Book](https://github.com/basarat/typescript-book/blob/master/docs/styleguide/styleguide.md).

- 2 spaces for indent
- naming:
  - type names: PascalCase
  - function names: camelCase
  - local varaiables: camelCase
  - properties: camelCase
  - enum values: PascalCase
  - Use whole word for all names, no abbreviation!
  - Something: something;
  - Something[]: somethings;
- one-line curly bracket (a.k.a. K&R style)
- use `===` instead of `==` unless checking a object is `null` or `undefined`
- use `undefined` instead of `null`
- use semicolon

Use [tsfmt](https://github.com/vvakame/typescript-formatter)!

## Python

Bascially, follow [PEP 8](https://www.python.org/dev/peps/pep-0008/).

- 4 spaces for indent
- naming:
  - type names: PascalCase
  - function names: snake_case
  - local varaiables: snake_case
  - properties: snake_case
  - Use whole word for all names, no abbreviation!

Use [autopep8](https://pypi.org/project/autopep8/)!
