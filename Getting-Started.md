# Arnold Wiki

Welcome to Arnold Wiki page. Here you can find information about the structure of the code, the architecture of the components, guides on how to contribute, and lastly future plans about Arnold. Please find below the pages.

# Introduction

Arnold is a time-series data forecasting tool made with Elixir. Arnold heavily depends on `Axon`, which is an Nx-powered neural network library. Please follow the README if you would like to try it out before start contributing. The project is in an early development stage. Scroll down to see the current status of different aspects of the project.

# Contribution Guides

## Prerequisites

Before cloning the repository make sure that you have `Elixir 1.13` and `OTP-24` installed on your machine.

## Getting the repo

You can clone directly the repository or try implementing new features, fixing current issues from a separate fork. Fork is recommended so the original repository is going to be kept as clean as possible.

If you are cloning directly use the following command
```
git clone https://github.com/esl/arnold.git
```

Clone your fork like this
```
git clone https://github.com/USERNAME/arnold.git
```

## Creating new feature
For safety reasons NEVER push directly to the `main` branch. When doing any kind of work always make sure that it is on a different branch than the `main` branch.

```
git checkout -b some_new_feature
```

When you finished working push your changes into a separate pull request to pass for review. If it gets passed the (currently missing) automated and manual tests it is going to be merged into Arnold so the next release is going to contain your features.

## Code writing
* Please follow the [Elixir naming conventions](https://hexdocs.pm/elixir/1.13.4/naming-conventions.html)
* Try to write as clean code as possible.
* Make sure that all public functions have specifications
* Write unit tests for your changes.

# Comparision

# Project Status
* **Version**: 0.6.2
* **Code coverage**: `missing value`
* **Maintainers**: Tamás Lengyel
* **Contact**: `tamas.lengyel@erlang-solutions.com`

# Future plans
* Unit tests
* Prometheus integration

