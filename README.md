# pluview

A minimal UI previewer for [CLAP](https://github.com/free-audio/clap) plugins.

pluview opens your plugin's editor in a native window without processing
audio. It's designed for quick UI checks on macOS and Windows.

![pluview demo](./demo.gif)

## Usage

```bash
# Open the plugin editor
pluview gain.clap

# Select a plugin by ID
pluview effects.clap com.example.reverb

# Save and restore window position and plugin state (if supported)
pluview --state gain.state gain.clap
```

## Building

Requires Zig 0.18.0-dev. 

```bash
git clone https://github.com/kentaro-tools/pluview.git
cd pluview
zig build --release=safe
./zig-out/bin/pluview --help
```

## License

MIT.
