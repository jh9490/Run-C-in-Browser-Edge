# Wasm for IoT: Episode 1 - Run C in Browser & Edge

This repository contains the code for Episode 1 of the "Wasm on the Edge: Powering IoT with WebAssembly" YouTube series. In this demo, we write a simple C function to multiply two numbers, compile it to WebAssembly (Wasm) using Emscripten, and run it in a browser and Node.js to simulate an IoT edge device.

Watch the video: [Wasm for IoT [Ep1]: Run C in Browser & Edge (2025)](https://youtube.com/your-video-link) (replace with actual link).

## Prerequisites

To run this demo on a macOS system (tested on MacBook M4), install the following:

- **Emscripten**: Compiles C to Wasm.
- **Node.js**: Runs Wasm in a terminal (edge simulation).
- **VS Code**: For editing code (optional, any editor works).
- **Chrome/Firefox**: For browser testing.
- **http-server**: Serves the web demo.

All tools are free, and setup takes ~15-30 minutes.

## Setup Instructions

### 1. Install Homebrew (if not already installed)
Homebrew manages package installations on macOS.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Emscripten
Emscripten compiles C to Wasm for web and Node.js.

```bash
brew install emscripten
```

Verify installation:
```bash
emcc --version
```
Expected output: `emcc (Emscripten gcc/clang-like replacement + linker emulating GNU ld) 4.0.15-git` (or similar).

Add Emscripten to your PATH (if not already):
```bash
echo 'export PATH=$PATH:/opt/homebrew/opt/emscripten/bin' >> ~/.zshrc
source ~/.zshrc
```

### 3. Install Node.js
Node.js runs the Wasm code in a terminal, simulating an IoT edge device.

```bash
brew install node
```

Verify:
```bash
node -v
```
Expected: v16+ (e.g., v24.8.0).

### 4. Install http-server
Serves the HTML/JS for the browser demo.

```bash
npm install -g http-server
```

Verify:
```bash
http-server --version
```
Expected: v14.1.1 or similar.

## Demo Code

### 1. C Code (`multiply.c`)
This C function multiplies two numbers.

```c
int multiply(int a, int b) {
  return a * b;
}
```

### 2. HTML/JS (`index.html`)
Runs the Wasm module in a browser.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Wasm IoT: Multiply Numbers</title>
</head>
<body>
  <h1>WebAssembly: Multiply Numbers</h1>
  <p>Result: <span id="result"></span></p>
  <script src="multiply.js"></script>
  <script>
    Module.onRuntimeInitialized = () => {
      const result = Module._multiply(4, 5);
      document.getElementById("result").innerText = result; // Shows 20
    };
  </script>
</body>
</html>
```

## Running the Demo

### 1. Compile C to Wasm
In the project directory (`wasm-iot-ep1`), compile `multiply.c` to Wasm:

```bash
emcc multiply.c -s EXPORTED_FUNCTIONS="['_multiply']" -s EXPORT_ES6=0 -s MODULARIZE=0 -s ENVIRONMENT="node,web" -o multiply.js
```

This generates `multiply.js` and `multiply.wasm`.

### 2. Run in Browser
Start a local server:

```bash
http-server -c-1
```

Open `http://localhost:8080` in Chrome/Firefox. You should see “Result: 20”.

### 3. Run in Node.js (IoT Edge Simulation)
Run the Wasm module in a terminal:

```bash
node -e "const Module = require('./multiply.js'); Module.onRuntimeInitialized = () => { console.log(Module._multiply(4, 5)); };"
```

Expected output: `20`.

## Troubleshooting
- **Emscripten errors**: Ensure `emcc --version` works. If not, re-run `brew install emscripten` or check PATH.
- **Node.js errors**:
  - `command not found`: Install Node.js (`brew install node`).
  - `TypeError: multiply is not a function`: Recompile with the exact flags above.
- **Browser blank**: Verify `multiply.js` and `multiply.wasm` are in the same directory as `index.html`. Check browser console (F12).
- **Node.js no output**: Share error with the repository owner for help.

## Repository Structure
```
wasm-iot-ep1/
├── multiply.c      # C source code
├── index.html      # Browser demo
├── multiply.js     # Wasm glue code
├── multiply.wasm   # Wasm binary
└── README.md       # This file
```

## Next Steps
- Watch Episode 2: Running Wasm on IoT devices with WasmEdge (coming soon).
- Star this repo for updates!
- Feedback: Comment on the YouTube video or open an issue.

---

*Built for the Wasm on the Edge series, 2025. Licensed under MIT.*