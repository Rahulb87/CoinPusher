# EVAPusher Compilation Guide

## ✨ Changes Made
- **Game Name**: Changed to **EVAPusher.com** throughout the codebase
- **Gold Coins**: Enhanced to brighter, more vibrant gold (RGB: 0.95, 0.84, 0.05)
- **Silver Coins**: Enhanced to more shiny, reflective silver (RGB: 0.98, 0.98, 1.0)
- **UI**: Improved welcome message with enhanced branding
- **README**: Updated with new EVAPusher branding and description

## 🛠️ Windows Compilation Options

### Option 1: MinGW-w64 (Recommended)
1. Download MinGW-w64 from: https://www.mingw-w64.org/
2. Install to `C:\mingw64`
3. Add to PATH: `C:\mingw64\bin`
4. Compile:
   ```bash
   gcc main.c glad_gl.c -I inc -Ofast -lglfw -lm -o coinpusher_eva
   ```

### Option 2: Visual Studio C++ Tools
1. Install Visual Studio Build Tools
2. Open Developer Command Prompt
3. Compile:
   ```bash
   cl main.c glad_gl.c /I inc /O2 /link glfw.lib
   ```

### Option 3: Windows Subsystem for Linux (WSL)
1. Enable WSL on Windows 10/11
2. Install Ubuntu
3. Inside WSL:
   ```bash
   sudo apt install build-essential libglfw3-dev libgles2-mesa-dev
   cd /mnt/c/Users/Rahul_win10/Documents/My_projects/CoinPusher-main/CoinPusher-main
   gcc main.c glad_gl.c -I inc -Ofast -lglfw -lm -o coinpusher_eva
   ```

### Option 4: Online Compiler
- Use replit.com or ideone.com for remote compilation

## 📋 Requirements
- C compiler (GCC, Clang, or MSVC)
- GLFW 3 library
- OpenGL development files

## 🎮 Running the Compiled Game
```bash
./coinpusher_eva
# or for custom FPS and MSAA
./coinpusher_eva 16 60
```

## 🎨 Visual Improvements Summary
- **Gold Coins**: Now more brilliant and pure gold
- **Silver Coins**: Now more reflective with mirror-like appearance
- **Figurines**: Enhanced colors to match coin styling
- **Overall**: More premium and polished arcade aesthetic

## 📝 Post-Compilation
After successful compilation, the executable will feature:
- ✨ Enhanced color palette
- 🎯 Vibrant coins visible from all angles
- 🎪 Professional arcade feel
- 🏆 Premium EVAPusher branding

---
*EVAPusher - Enhanced arcade experience*
