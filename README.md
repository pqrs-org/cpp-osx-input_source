[![Build Status](https://github.com/pqrs-org/cpp-osx-input_source/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-input_source/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-input_source/blob/main/LICENSE.md)

# cpp-osx-input_source

A utility for `TISInputSourceRef`.

## Requirements

cpp-osx-input_source depends the following classes.

- [pqrs::cf::array](https://github.com/pqrs-org/cpp-cf-array).
- [pqrs::cf::dictionary](https://github.com/pqrs-org/cpp-cf-dictionary).
- [pqrs::cf::string](https://github.com/pqrs-org/cpp-cf-string).
- [pqrs::gcd](https://github.com/pqrs-org/cpp-gcd).
- [pqrs::hash](https://github.com/pqrs-org/cpp-hash).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
