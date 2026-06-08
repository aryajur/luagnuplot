# Gnuplot Library with Lua Bindings

This project modifies gnuplot to compile as a shared library and provides Lua bindings for creating plots programmatically from Lua scripts.

> **No gnuplot installation required.** The gnuplot engine is compiled directly
> into `libgnuplot.so`/`.dll`, so you do **not** need a separate gnuplot
> executable installed on the system to use this module. The build fetches and
> compiles the gnuplot source itself.

## Overview

Instead of using gnuplot as a terminal application, this modification allows you to:
- Compile gnuplot as a shared library (`libgnuplot.so` or `libgnuplot.dll`)
- Use gnuplot directly from Lua scripts via the `gnuplot` module
- Pass gnuplot commands as strings to generate plots
- Access plot data directly (luacmd terminal, RGB data)

The gnuplot source is fetched from the **official gnuplot git repository on
SourceForge** (`https://git.code.sf.net/p/gnuplot/gnuplot-main`), pinned to a
specific commit on the `branch-6-0-stable` branch for reproducible builds. The
pinned commit is defined by `GNUPLOT_REPO` / `GNUPLOT_COMMIT` at the top of
`build.sh`.

## How It Works

The key idea is a custom gnuplot terminal, **`luacmd`** (see
`terminal/luacmd.trm`), that is compiled into the library. Instead of drawing to
a screen or a file, this terminal **records every drawing primitive** gnuplot
produces (move, line/vector, text, point, color, line width, etc.) into a
buffer. Lua can then retrieve that list of drawing commands with
`gnuplot.get_commands()` and do whatever it wants with them.

The flow is:

1. **Drive gnuplot** from Lua via the `gnuplot` module — send normal gnuplot
   commands (`set terminal luacmd`, `plot sin(x)`, …) as strings.
2. **Capture** — the `luacmd` terminal records the resulting drawing primitives
   instead of rendering them, and `gnuplot.get_commands()` hands that command
   list back to Lua.
3. **Render** — the `wxgnuplot` module (`src/wxgnuplot.lua`) takes those captured
   commands and **replays them onto a wxLua device context**, drawing the entire
   plot natively with [wxLua](https://github.com/pkulchenko/ZeroBraneStudio).
   This gives a live, resizable plot widget you can embed in any wxLua GUI — no
   image files and no external gnuplot window involved.

You are not limited to wxLua: because `get_commands()` returns plain data, the
same captured commands can be rendered by any Lua backend. The library also
still supports gnuplot's normal file terminals (SVG, PNG, PDF, …) when you just
want to write a plot to disk.

## Project Structure

```
.
├── README.md                         # This file
├── build.sh                          # Build script (Linux and Windows/MinGW)
├── docs/                             # Documentation
│   ├── API.md                        # Lua module API reference (gnuplot + wxgnuplot)
│   ├── ADVANCED.md                   # Terminal architecture, RGB feature, luacmd terminal
│   └── alternate_architecture.md     # Design notes on a callback-based terminal (not implemented)
├── terminal/                         # Custom terminal drivers
│   └── luacmd.trm                    # luacmd terminal (captures drawing commands for Lua/wxLua)
├── src/                              # Library wrapper + Lua bindings
│   ├── libgnuplot.h                  # Library interface header
│   ├── libgnuplot.c                  # Library implementation (gnuplot-as-a-library wrapper)
│   ├── lua_gnuplot.c                 # Lua C bindings for libgnuplot (builds gnuplot.so)
│   └── wxgnuplot.lua                 # Reusable wxLua plot widget module
├── patches/                          # Patches applied to gnuplot source
│   ├── README.md                     # Patch documentation
│   └── term.h.patch                  # Adds luacmd terminal to term.h
├── examples/                         # Example Lua scripts
│   ├── examples.lua                  # Basic usage examples
│   ├── plot_to_files.lua             # Generate plots to PBM/PNG/GIF/JPEG
│   ├── example_png_output.lua        # PNG file output (requires libgd)
│   ├── example_gif_output.lua        # GIF file output (requires libgd)
│   ├── example_jpeg_output.lua       # JPEG file output (requires libgd)
│   ├── example_pbm_output.lua        # PBM file output (always available)
│   ├── pbm_rgb_display.lua           # Display raw PBM RGB data in a wxLua window
│   ├── wxgnuplot_demo.lua            # wxgnuplot widget demonstration
│   ├── wxgnuplot_datablock_demo.lua  # wxgnuplot with inline data blocks
│   ├── test_wxgnuplot_simple.lua     # Minimal wxgnuplot test
│   └── test_wxgnuplot_tempfile.lua   # wxgnuplot with data from a temp file
└── build/                            # Build artifacts (created by build.sh)
    ├── gnuplot-source/               # Cloned gnuplot source (branch-6-0-stable)
    ├── config/                       # Generated config.h
    ├── inc/                          # Lua headers (for Windows/MinGW)
    ├── lib/                          # Lua libraries (for Windows/MinGW)
    └── *.o                           # Compiled object files

Build outputs (created in the repo root by build.sh):
  libgnuplot.so / libgnuplot.dll     # Main gnuplot shared library
  gnuplot.so    / gnuplot.dll        # Lua module
```

## Quick Start

### Prerequisites

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get update
sudo apt-get install build-essential lua5.4 liblua5.4-dev libreadline-dev
```

**Linux (Fedora/RHEL):**
```bash
sudo dnf install gcc make lua lua-devel readline-devel
```

**Windows (MinGW/MSYS2):**
```bash
pacman -S mingw-w64-x86_64-gcc make mingw-w64-x86_64-lua
```

### Building on Linux

```bash
# Build the library and Lua bindings
# The script will automatically clone gnuplot source if needed
./build.sh

# Built files:
# - libgnuplot.so (~1.7MB) - Main gnuplot library (gnuplot engine compiled in)
# - gnuplot.so (~70KB)    - Lua module
```

**For Linux:** Lua development packages are detected from system paths automatically.

### Building on Windows/MinGW

```bash
# For Windows/MinGW, first place Lua files in build directory:
# 1. Create build/inc/ and place Lua header files (lua.h, etc.)
# 2. Create build/lib/ and place Lua library files (lua54.dll, etc.)

# Then run the build script
./build.sh

# Built files:
# - libgnuplot.dll - Main gnuplot library
# - gnuplot.dll - Lua module
```

**Note:** The build script works on both Linux and Windows/MinGW without requiring autotools.

### Using the Lua Module

```lua
-- Set up library path
package.cpath = './?.so;;'  -- Linux
-- package.cpath = './?.dll;;'  -- Windows

local gnuplot = require("gnuplot")

-- Initialize gnuplot
gnuplot.init()

-- Create a simple plot to SVG file
gnuplot.cmd("set terminal svg size 800,600")
gnuplot.cmd("set output 'plot.svg'")
gnuplot.cmd("plot sin(x)")

-- Close gnuplot
gnuplot.close()
```

See `examples/examples.lua` for more usage examples.

## Basic Examples

### 1. Plot to SVG File

```lua
local gnuplot = require("gnuplot")

gnuplot.init()
gnuplot.cmd("set terminal svg size 800,600")
gnuplot.cmd("set output 'myplot.svg'")
gnuplot.cmd("set title 'Simple Plot'")
gnuplot.cmd("plot sin(x), cos(x)")
gnuplot.close()
```

### 2. Multiple Plots

```lua
local gnuplot = require("gnuplot")

gnuplot.init()
gnuplot.cmd("set terminal png size 1024,768")

-- First plot
gnuplot.cmd("set output 'plot1.png'")
gnuplot.cmd("plot x**2")

-- Second plot
gnuplot.cmd("set output 'plot2.png'")
gnuplot.cmd("plot sin(x)*exp(-x/10)")

gnuplot.close()
```

### 3. Using the luacmd Terminal (Interactive Display)

```lua
package.cpath = './?.so;/home/your_user/Lua/?.so;;'

local gnuplot = require("gnuplot")
local wx = require("wx")

gnuplot.init()
gnuplot.cmd("set terminal luacmd size 1000,700")
gnuplot.cmd("set title 'Interactive Plot'")
gnuplot.cmd("plot sin(x), cos(x)")

-- Get drawing commands
local result = gnuplot.get_commands()
gnuplot.close()

-- Render to wxLua window
-- (See examples/wxgnuplot_demo.lua for a complete example, or use the
--  wxgnuplot widget below which does the rendering for you)
```

### 4. Using wxgnuplot Widget (Reusable GUI Component)

The `wxgnuplot` module provides a reusable plotting widget that can be embedded in any wxLua application:

```lua
package.path = package.path .. ";./src/?.lua"
local wx = require("wx")
local wxgnuplot = require("wxgnuplot")

-- Create frame
local frame = wx.wxFrame(wx.NULL, wx.wxID_ANY, "My Application")
local panel = wx.wxPanel(frame, wx.wxID_ANY)

-- Create sizer
local sizer = wx.wxBoxSizer(wx.wxVERTICAL)

-- Create plot widget
local plot = wxgnuplot.new(panel, wx.wxID_ANY, wx.wxDefaultPosition,
                           wx.wxSize(800, 600))

-- Add plot to sizer (expands with window)
sizer:Add(plot:getPanel(), 1, wx.wxEXPAND + wx.wxALL, 10)

-- Add your other controls here...
-- sizer:Add(button, 0, wx.wxALL, 5)

panel:SetSizer(sizer)

-- Configure and execute plot
plot:cmd("set title 'Embedded Plot'")
plot:cmd("plot sin(x)")
plot:execute()

frame:Show(true)
wx.wxGetApp():MainLoop()
```

**Key Features:**
- Automatically resizes with window
- Can be placed in sizers like any wxWidgets control
- Command stacking for flexible plotting
- Perfect for dashboards, data analysis tools, and scientific GUIs

See `examples/wxgnuplot_demo.lua` for a complete demonstration.

## Available Terminals

The terminals compiled into this build are:

- **luacmd** - Custom terminal that captures drawing commands for Lua/wxLua rendering (see [How It Works](#how-it-works))
- **svg** - Scalable Vector Graphics (built-in)
- **canvas** - HTML5 canvas (built-in)
- **dumb** - ASCII-art plots (built-in, default terminal)
- **png** / **gif** / **jpeg** - Raster image files (require `libgd`)
- **pbm** - Portable Bitmap (built-in; also used for raw RGB access)

**Disabled in this build:** the PostScript (`post`), `pslatex`, and `tkcanvas`
terminals are turned off by `build.sh`, and Cairo-based terminals
(`pngcairo`, `pdfcairo`, …) are not enabled because Cairo support is not
compiled in. To enable them, adjust the terminal patching and `config.h` defines
in `build.sh`.

## Environment Setup

### Linux
```bash
export LD_LIBRARY_PATH=.:$LD_LIBRARY_PATH
export LUA_CPATH='./?.so;;'
```

### Windows
```bash
export PATH=.:$PATH
set LUA_CPATH=./?.dll;;
```

## Troubleshooting

### "module 'gnuplot' not found"
- Ensure `gnuplot.so` (or `.dll`) is in the current directory or in your `LUA_CPATH`
- Check: `lua -e "print(package.cpath)"`

### "libgnuplot.so: cannot open shared object file"
- Set `LD_LIBRARY_PATH` to include the current directory:
  ```bash
  export LD_LIBRARY_PATH=.:$LD_LIBRARY_PATH
  ```

### Build errors on Windows
- Run `build.sh` from a MinGW/MSYS2 shell (the same script handles Windows and Linux)
- Ensure MinGW/MSYS2 is properly installed
- Install required packages: `gcc`, `make`, `lua`
- Place the Lua headers/libraries in `build/inc/` and `build/lib/` before building (see [Building on Windows/MinGW](#building-on-windowsmingw))

## Documentation

- **[API Reference](docs/API.md)** - Complete `gnuplot` and `wxgnuplot` Lua module API documentation
- **[Advanced Topics](docs/ADVANCED.md)** - Terminal architecture, RGB feature, luacmd terminal
- **[Alternate Architecture](docs/alternate_architecture.md)** - Design notes on a callback-based terminal approach (not implemented)

## License

This project uses the gnuplot source code, which is licensed under the gnuplot license. The modifications and Lua bindings follow the same license terms.

## Credits

- **Gnuplot** - Original plotting software (http://www.gnuplot.info/); source from the official git repo at https://git.code.sf.net/p/gnuplot/gnuplot-main
- **Lua bindings** - Custom wrapper compiling gnuplot as a shared library for Lua
- **luacmd terminal** - Custom terminal that captures drawing commands for Lua/wxLua rendering
