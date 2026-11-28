---
name: check-package-compatibility
description: Use when changing dependencies, CI workflows or version-sensitive code in a Laravel package, or when a CI matrix cell fails.
metadata:
  author: sunchayn
---

# Package Compatibility

1. Read the PHP, Laravel and Testbench constraints in `composer.json`, and any version
   switch scripts.
2. Read the CI test matrix. It is the source of truth for supported combinations.
3. Check new syntax and framework APIs against the oldest and newest supported versions.
4. When changing dependencies, confirm every supported major version is still allowed.
5. Reproduce a failing cell locally with the project's switch script, then run the tests.
6. Do not commit lock or manifest changes made only to switch versions.

Do not drop a matrix cell or a switch script to make a failure go away.
