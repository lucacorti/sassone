# Changelog

# 1.0.3 - 2026-12-17

* Sync with saxy 1.7.1
* Update dependencies

## 1.0.2 - 2026-11-03

* Sync with saxy 1.7.0
* Update dependencies

## 1.0.1 - 2026-07-15

* Update to elixir 1.20 and erlang 29 by @lucacorti in https://github.com/lucacorti/sassone/pull/2
* Backport minor parser fixes on utf-8 binaries in comments from saxy
* Update dependencies

## 1.0.0 - 2026-03-25

* Add support for `{:cont, handler, state}` as `Saxy.Handler` callbacks return value.
  This allows for splitting the parser in multiple handlers.
* Return namespace separately from element name in `Saxy.Handler` callbacks.
  This allows pattern matching on element names, which is not possibile if the namespace is
  prefixed to it, since you cannot pattern match on a variable length string prefix.
* Remove simple form. The internal format changed, and it's not that hard to implement as a
  handler if you really want to generate simple form for some reason.
* Fix deprecation warnings on elixir 1.17 and update dependencies.
* Update CI to Elixir 1.17 and bump compatibility to elixir 1.12.
