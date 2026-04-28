# Fundamentals and Tooling

Dart SDK provides
- dart CLI executable
- Core libraries
- Package manager (pub, accessed through dart pub)
- Formatter (dart format)
- Analyzer (dart analyze)

## Setup on Arch Linux

```bash
sudo pacman -S dart
```

## Creating a Dart Project

```bash
dart create -t <template> <project_name>
cd <project_name>
```

Available templates:
> cli, console, package, server-shelf, web

## Project Files

| Path/File                  | Type        | Role / Purpose |
|---------------------------|------------|----------------|
| `my_app/`                | Root Dir    | Project root containing source, config, dependencies, and tests. |
| `bin/`                   | Directory   | Entry points / executable programs. CLI apps usually start here. |
| `bin/my_app.dart`        | Source File | Main application launcher. Runs via `dart run`. |
| `lib/`                   | Directory   | Reusable application/library code imported by other files. |
| `lib/*.dart`             | Source File | Core business logic, services, models, utilities, APIs. |
| `test/`                  | Directory   | Unit tests, integration tests, behavioral validation. |
| `test/*_test.dart`       | Source File | Test files executed using `dart test`. |
| `pubspec.yaml`           | Config File | Project manifest: name, version, SDK constraints, dependencies, assets. |
| `pubspec.lock`           | Lock File   | Exact resolved dependency versions (generated). |
| `.dart_tool/`            | Generated   | Build metadata, package config, cache, internal tooling state. |
| `analysis_options.yaml`  | Config File | Static analysis rules, lints, analyzer behavior, strictness settings. |


