![npm version](https://img.shields.io/npm/v/a-port-of-lmctf-6.0-to-create-a-yamagi-quake-ii-compatible-game.dylib-for-macos-apple-silicon) ![License](https://img.shields.io/badge/license-MIT-blue)

#  A port of LMCTF 6.0 to create a Yamagi Quake II compatible game.dylib for macOS Apple Silicon

This project is for macOS Quake II players who have successfully created their own Yamagi quake2 binary and game.dylib files. The next step is to create the game.dylib file specifically for the LMCTF mod.

## Features

- Link: https://github.com/yquake2/yquake2
- Link: https://github.com/QwazyWabbitWOS/lmctf60/blob/master/README.md
- Link: https://lmctf.com/

## Installation

```bash
make clean && make
```

## Usage

```javascript
Copy the game.dylib and motd.txt files into your local lmctf directory.
Launch in Terminal: ./quake2 +set game lmctf "$@"

```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add some AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Author

**Your Name**
