# Skitter

**sysl applications on Android: the framework they link, and the command that writes and drives them.**

| | | |
|---|---|---|
| [`framework/`](framework) | the package `skitter` | the parts of an Android application that are not the application's: the system bars, the orientation pair, settings, permissions, discovery, logcat |
| [`cli/`](cli) | the program `skitter-cli` | the `skitter` command: writes an Android project, then builds, installs, launches and releases it |

**If you are starting a project, start with the command**, which writes one that already names the
framework:

```
skitter init myapp --id com.example.myapp --name "My App"
cd myapp
skitter run
```

An existing program takes the framework by its name in this repository:

```
dependencies {
  skitter { git = "github.com/sysl-lang/skitter", version = "0.5.0", member = "skitter" }
}
```

## Building and testing

The repository is one sysl workspace, and needs **sysl 0.28.2**:

```
sysl test .
sysl build -p skitter-cli
```

The framework needs SDL3 installed to run its tests. The command needs nothing but sysl.

## Versions

Each member has its own version and its own tags, `skitter/v0.5.0` and `skitter-cli/v0.2.6`. The plain
tags up to `v0.4.1` are the framework's, from before the command lived here, and still work without
`member`. The command's earlier releases are in
[`sysl-lang/skitter-cli`](https://github.com/sysl-lang/skitter-cli/releases).

## Licence

ISC. SDL3 is zlib and is not carried here.
