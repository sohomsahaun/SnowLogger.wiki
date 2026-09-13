# SnowLogger

**SnowLogger** is an IDE plugin for [GameMaker LTS](https://releases.gamemaker.io/release-notes/2026/0). It brings rich, structured logging directly into the GameMaker IDE.

## Installation

1. Download the latest package from the [Releases](https://github.com/sohomsahaun/SnowLogger/releases) page.
2. Close GameMaker before installing the plugin.
3. Extract the plugin archive and run the included installer.
4. Open GameMaker and import the `.yymps` package into your project.

## Getting Started

1. Create an instance of `oSnowLogger` at the start of the game. It is required for the logger to function. So it should be created before using the logger.

2. Create an instance of `SnowLogger`. Best practice is to create a root-level global logger and use it to spawn other loggers.
```gml
// Initialization script
#macro LOGGER global.__logger
LOGGER = new SnowLogger();
```

3. Use the logger!
```gml
LOGGER.info("Hello!", {foo: "bar"});
```

## Issues

Found a bug or have a feature request? [Create an issue](https://github.com/sohomsahaun/SnowLogger/issues/new).

When reporting a problem, please include:

- Your GameMaker version
- Your SnowLogger version
- The target platform
- Steps to reproduce the problem
- Relevant logs or screenshots

Please check the [existing issues](https://github.com/sohomsahaun/SnowLogger/issues) before creating a new one.

## Support

For questions and general help, visit [GameMaker Discord](https://discord.gg/gamemaker).