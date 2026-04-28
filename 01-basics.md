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

