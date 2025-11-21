<div align="center">
    <img src="https://github.com/CrossGL/crossgl-docs/blob/main/source/_static/logo.png" alt="CrossGL Logo" width="200"/>

# CrossTL - Universal Shader Translation Framework

[![Issues](https://img.shields.io/github/issues/CrossGL/crosstl)](https://github.com/CrossGL/crosstl/issues)
[![Forks](https://img.shields.io/github/forks/CrossGL/crosstl)](https://github.com/CrossGL/crosstl/network/members)
[![Stars](https://img.shields.io/github/stars/CrossGL/crosstl)](https://github.com/CrossGL/crosstl/stargazers)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/CrossGL/crosstl/pulls)
[![PyPI Version](https://badge.fury.io/py/crosstl.svg)](https://pypi.org/project/crosstl/)
[![Discord](https://img.shields.io/discord/1240998239206113330?color=blue&label=Discord&logo=discord&logoColor=white)](https://discord.com/invite/uyRQKXhcyW)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/CrossGL/crosstl/blob/main/LICENSE)

**Write shaders once, deploy everywhere**

[Website](https://crossgl.net/) • [Documentation](https://crossgl.github.io/crossgl-docs/language.html) • [Examples](https://github.com/CrossGL/demos) • [Design](https://crossgl.github.io/crossgl-docs/design.html)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Supported Backends](#supported-backends)
- [Architecture](#architecture)
- [Installation](#installation)
- [Quick Start](#quick-start)
  - [CrossGL to Platform-Specific Translation](#crossgl-to-platform-specific-translation)
  - [Platform-Specific to CrossGL Translation](#platform-specific-to-crossgl-translation)
- [Usage Examples](#usage-examples)
- [Translation Pipeline](#translation-pipeline)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Contributing](#contributing)
- [Community](#community)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

**CrossTL** (Cross-Translation Library) is the core translation engine of the CrossGL ecosystem, enabling bidirectional shader code conversion between CrossGL's universal shader language and platform-specific graphics APIs. This powerful translation framework eliminates the complexity of maintaining multiple shader codebases, allowing developers to write shaders once and deploy them across Metal, DirectX, OpenGL, Vulkan, and Slang.

### The Problem

Modern graphics development requires supporting multiple platforms, each with its own shader language:
- **Metal** for iOS and macOS
- **HLSL** for DirectX on Windows and Xbox
- **GLSL** for OpenGL on various platforms
- **SPIR-V/GLSL** for Vulkan cross-platform
- **Slang** for advanced shader compilation

Traditionally, developers must:
- Write and maintain separate shader implementations for each platform
- Learn multiple shader languages with different syntax and semantics
- Debug platform-specific issues independently
- Manually port optimizations across implementations

### The Solution

CrossTL provides a unified approach:
1. **Forward Translation**: Write shaders in CrossGL and automatically translate to any supported backend
2. **Reverse Translation**: Convert existing platform-specific shaders to CrossGL for unified management
3. **Consistent Semantics**: Automatic mapping of types, built-in functions, and language constructs
4. **Optimized Output**: Generated code follows platform best practices and conventions

---

## Key Features

### 🔄 Bidirectional Translation
- **CrossGL → Platform-Specific**: Translate universal shaders to DirectX, Metal, OpenGL, Vulkan, and Slang
- **Platform-Specific → CrossGL**: Convert existing HLSL, Metal, GLSL, and Slang shaders to CrossGL

### 🎯 Type and Semantic Mapping
- Automatic type conversion (e.g., `float4` ↔ `vec4`, `float4x4` ↔ `mat4`)
- Semantic mapping (e.g., `SV_POSITION` → `gl_Position`)
- Built-in function translation across platforms

### 🏗️ Robust Architecture
- **Lexical Analysis**: Platform-specific lexers for accurate tokenization
- **Syntax Parsing**: Comprehensive parsers building abstract syntax trees (AST)
- **Code Generation**: Optimized code generators for each target platform
- **AST-Based**: Intermediate representation enables advanced optimizations

### ⚡ Production-Ready
- Comprehensive test suite with 26+ test modules
- Clean, maintainable codebase (~6,500+ lines)
- Apache 2.0 licensed for commercial use
- Active development and community support

### 🔧 Developer-Friendly
- Simple Python API with intuitive interface
- File-based or string-based input
- Optional output file saving
- Detailed error reporting

---

## Supported Backends

### Current Support

| Backend | Forward Translation | Reverse Translation | Status |
|---------|-------------------|-------------------|---------|
| **DirectX (HLSL)** | ✅ | ✅ | Stable |
| **Metal** | ✅ | ✅ | Stable |
| **OpenGL (GLSL)** | ✅ | ✅ | Stable |
| **Vulkan (SPIR-V)** | ✅ | ⚠️ | Experimental |
| **Slang** | ✅ | ✅ | Stable |

**Legend:**
- ✅ Fully Supported
- ⚠️ Experimental/Partial Support
- ❌ Not Yet Supported

### Language Coverage

**CrossGL Syntax** (`.cgl` files):
```glsl
shader main {
    vertex { /* vertex shader */ }
    fragment { /* fragment shader */ }
}
```

**Supported Input Formats**:
- `.cgl` - CrossGL universal shader format
- `.hlsl` - DirectX High-Level Shader Language
- `.metal` - Apple Metal Shading Language
- `.glsl` - OpenGL Shading Language
- `.slang` - Slang shading language

---

## Architecture

CrossTL employs a multi-stage compilation pipeline:

```
┌─────────────────────────────────────────────────────────────┐
│                      CrossTL Pipeline                        │
└─────────────────────────────────────────────────────────────┘

                    Input Shader Code
                           │
                           ▼
                   ┌───────────────┐
                   │  Lexer        │  ◄── Platform-specific tokenization
                   │  (Tokenize)   │      (DirectX/Metal/OpenGL/Slang)
                   └───────┬───────┘
                           │
                           ▼
                   ┌───────────────┐
                   │  Parser       │  ◄── Build Abstract Syntax Tree
                   │  (AST Build)  │      (Universal representation)
                   └───────┬───────┘
                           │
                           ▼
                   ┌───────────────┐
                   │  AST Node     │  ◄── Intermediate representation
                   │  (Optimize)   │      (Type checking, validation)
                   └───────┬───────┘
                           │
                           ▼
                   ┌───────────────┐
                   │  Code Gen     │  ◄── Target-specific generation
                   │  (Emit)       │      (DirectX/Metal/OpenGL/Vulkan)
                   └───────┬───────┘
                           │
                           ▼
                    Output Shader Code
```

### Core Components

#### 1. **Lexical Analyzers** (`lexer.py`, `*Lexer.py`)
   - Tokenize input shader source code
   - Platform-specific lexers for each supported backend
   - Handle language-specific keywords, operators, and literals

#### 2. **Parsers** (`parser.py`, `*Parser.py`)
   - Construct Abstract Syntax Trees from token streams
   - Validate syntax according to language specifications
   - Support for complex shader constructs (structs, functions, control flow)

#### 3. **Abstract Syntax Tree** (`ast.py`, `*Ast.py`)
   - Universal intermediate representation
   - Node types: `ShaderNode`, `FunctionNode`, `VariableNode`, `StructNode`, etc.
   - Platform-independent representation enables cross-compilation

#### 4. **Code Generators** (`*_codegen.py`, `*CrossGLCodeGen.py`)
   - Generate optimized platform-specific code from AST
   - Apply type and semantic mappings
   - Emit idiomatic code following platform conventions

### Directory Structure

```
crosstl/
├── crosstl/                      # Main package
│   ├── __init__.py
│   ├── _crosstl.py              # Main translation API
│   └── src/
│       ├── translator/           # CrossGL → Platform translation
│       │   ├── lexer.py         # CrossGL lexer
│       │   ├── parser.py        # CrossGL parser
│       │   ├── ast.py           # AST node definitions
│       │   └── codegen/         # Platform-specific code generators
│       │       ├── directx_codegen.py
│       │       ├── metal_codegen.py
│       │       ├── opengl_codegen.py
│       │       ├── vulkan_codegen.py
│       │       └── slang_codegen.py
│       └── backend/              # Platform → CrossGL translation
│           ├── DirectX/         # HLSL to CrossGL
│           ├── Metal/           # Metal to CrossGL
│           ├── Opengl/          # GLSL to CrossGL
│           └── slang/           # Slang to CrossGL
├── tests/                        # Comprehensive test suite
│   ├── test_translator/         # Forward translation tests
│   └── test_backend/            # Reverse translation tests
├── examples/                     # Example shaders
├── README.md                     # This file
├── setup.py                      # Package configuration
└── requirements.txt              # Dependencies
```

---

## Installation

### Prerequisites

- **Python**: 3.8 or higher
- **pip**: Latest version recommended

### Install from PyPI

```bash
pip install crosstl
```

### Install from Source

```bash
# Clone the repository
git clone https://github.com/CrossGL/crosstl.git
cd crosstl

# Install in development mode
pip install -e .

# Or install directly
python setup.py install
```

### Verify Installation

```python
import crosstl
print(crosstl.__version__)
```

---

## Quick Start

### CrossGL to Platform-Specific Translation

**Step 1**: Create a CrossGL shader file (`shader.cgl`)

```glsl
shader main {
    vertex {
        input vec3 position;
        input vec2 texCoord;
        output vec2 vTexCoord;

        void main() {
            vTexCoord = texCoord;
            gl_Position = vec4(position, 1.0);
        }
    }

    fragment {
        input vec2 vTexCoord;
        output vec4 fragColor;

        void main() {
            fragColor = vec4(vTexCoord, 0.0, 1.0);
        }
    }
}
```

**Step 2**: Translate to target platform

```python
import crosstl

# Translate to Metal
metal_code = crosstl.translate('shader.cgl', backend='metal', save_shader='shader.metal')
print(metal_code)

# Translate to DirectX (HLSL)
hlsl_code = crosstl.translate('shader.cgl', backend='directx', save_shader='shader.hlsl')
print(hlsl_code)

# Translate to OpenGL (GLSL)
glsl_code = crosstl.translate('shader.cgl', backend='opengl', save_shader='shader.glsl')
print(glsl_code)
```

### Platform-Specific to CrossGL Translation

**From HLSL:**

```python
import crosstl

# Convert DirectX shader to CrossGL
crossgl_code = crosstl.translate('shader.hlsl', backend='cgl', save_shader='shader.cgl')
print(crossgl_code)
```

**From Metal:**

```python
import crosstl

# Convert Metal shader to CrossGL
crossgl_code = crosstl.translate('shader.metal', backend='cgl')
print(crossgl_code)
```

**From OpenGL:**

```python
import crosstl

# Convert GLSL shader to CrossGL
crossgl_code = crosstl.translate('shader.glsl', backend='cgl')
print(crossgl_code)
```

---

## Usage Examples

### Example 1: Perlin Noise Shader

**CrossGL Implementation** (`PerlinNoise.cgl`):

```glsl
shader PerlinNoise {
    vertex {
        input vec3 position;
        output vec2 vUV;

        void main() {
            vUV = position.xy * 10.0;
            gl_Position = vec4(position, 1.0);
        }
    }

    float perlinNoise(vec2 p) {
        return fract(sin(dot(p, vec2(12.9898, 78.233))) * 43758.5453);
    }

    fragment {
        input vec2 vUV;
        output vec4 fragColor;

        void main() {
            float noise = perlinNoise(vUV);
            float height = noise * 10.0;
            vec3 color = vec3(height / 10.0, 1.0 - height / 10.0, 0.0);
            fragColor = vec4(color, 1.0);
        }
    }
}
```

**Translate to all platforms:**

```python
import crosstl

backends = ['metal', 'directx', 'opengl']
for backend in backends:
    output_file = f'PerlinNoise.{backend}'
    code = crosstl.translate('PerlinNoise.cgl', backend=backend, save_shader=output_file)
    print(f"Generated {output_file}")
```

### Example 2: Reverse Translation Workflow

Convert existing platform-specific shaders to CrossGL for unified management:

```python
import crosstl
import os

# Define shader collection
shaders = {
    'lighting.hlsl': 'directx',
    'pbr.metal': 'metal',
    'terrain.glsl': 'opengl'
}

# Convert all to CrossGL
for shader_file, source_platform in shaders.items():
    if os.path.exists(shader_file):
        base_name = os.path.splitext(shader_file)[0]
        output_file = f'{base_name}.cgl'

        # Convert to CrossGL
        crossgl_code = crosstl.translate(shader_file, backend='cgl', save_shader=output_file)
        print(f"Converted {shader_file} → {output_file}")

        # Now can translate to any other platform
        for target in ['metal', 'directx', 'opengl']:
            target_file = f'{base_name}_{target}.{target}'
            crosstl.translate(output_file, backend=target, save_shader=target_file)
            print(f"  Generated {target_file}")
```

### Example 3: Batch Translation

```python
import crosstl
from pathlib import Path

def batch_translate(input_dir, output_dir, target_backend):
    """Translate all CrossGL shaders in a directory to target backend."""
    input_path = Path(input_dir)
    output_path = Path(output_dir)
    output_path.mkdir(exist_ok=True)

    for cgl_file in input_path.glob('*.cgl'):
        output_file = output_path / f"{cgl_file.stem}.{target_backend}"

        try:
            code = crosstl.translate(
                str(cgl_file),
                backend=target_backend,
                save_shader=str(output_file)
            )
            print(f"✓ {cgl_file.name} → {output_file.name}")
        except Exception as e:
            print(f"✗ {cgl_file.name}: {e}")

# Usage
batch_translate('shaders/crossgl', 'shaders/metal', 'metal')
batch_translate('shaders/crossgl', 'shaders/hlsl', 'directx')
```

---

## Translation Pipeline

### Forward Translation (CrossGL → Platform)

1. **Input Validation**: Verify `.cgl` file format
2. **Lexical Analysis**: Tokenize CrossGL source using `Lexer`
3. **Parsing**: Build AST using `Parser`
4. **Code Generation**: Generate platform-specific code using appropriate codegen:
   - `metal_codegen.MetalCodeGen()` for Metal
   - `directx_codegen.HLSLCodeGen()` for DirectX
   - `opengl_codegen.GLSLCodeGen()` for OpenGL
   - `vulkan_codegen.VulkanSPIRVCodeGen()` for Vulkan
   - `slang_codegen.SlangCodeGen()` for Slang
5. **Output**: Return generated code and optionally save to file

### Reverse Translation (Platform → CrossGL)

1. **Input Detection**: Identify shader type by file extension
2. **Platform Lexing**: Use platform-specific lexer:
   - `HLSLLexer` for `.hlsl`
   - `MetalLexer` for `.metal`
   - `GLSLLexer` for `.glsl`
   - `SlangLexer` for `.slang`
3. **Platform Parsing**: Use corresponding parser
4. **CrossGL Conversion**: Use platform-specific converter:
   - `HLSLToCrossGLConverter()`
   - `MetalToCrossGLConverter()`
   - `GLSLToCrossGLConverter()`
   - `SlangToCrossGLConverter()`
5. **Output**: Return CrossGL code

### Type Mapping Examples

| CrossGL | DirectX (HLSL) | Metal | OpenGL (GLSL) |
|---------|---------------|--------|---------------|
| `vec2` | `float2` | `float2` | `vec2` |
| `vec3` | `float3` | `float3` | `vec3` |
| `vec4` | `float4` | `float4` | `vec4` |
| `mat2` | `float2x2` | `float2x2` | `mat2` |
| `mat3` | `float3x3` | `float3x3` | `mat3` |
| `mat4` | `float4x4` | `float4x4` | `mat4` |
| `sampler2D` | `Texture2D` | `texture2d<float>` | `sampler2D` |

### Semantic Mapping Examples

| CrossGL | DirectX (HLSL) | OpenGL (GLSL) | Metal |
|---------|---------------|---------------|--------|
| `gl_Position` | `SV_POSITION` | `gl_Position` | `[[position]]` |
| `gl_FragColor` | `SV_TARGET` | `gl_FragColor` | Return value |
| `gl_VertexID` | `SV_VertexID` | `gl_VertexID` | `[[vertex_id]]` |

---

## Project Structure

### Module Organization

```
crosstl/
├── crosstl/                          # Main package
│   ├── __init__.py                  # Package exports
│   ├── _crosstl.py                  # Main API: translate()
│   └── src/
│       ├── translator/               # Forward translation (CrossGL → Platform)
│       │   ├── __init__.py
│       │   ├── lexer.py             # CrossGL tokenizer (134 lines)
│       │   ├── parser.py            # CrossGL parser (886 lines)
│       │   ├── ast.py               # AST definitions (149 lines)
│       │   └── codegen/             # Code generators
│       │       ├── __init__.py
│       │       ├── directx_codegen.py   # 288 lines
│       │       ├── metal_codegen.py     # 377 lines
│       │       ├── opengl_codegen.py    # 295 lines
│       │       ├── vulkan_codegen.py    # 332 lines
│       │       └── slang_codegen.py     # 22 lines
│       └── backend/                  # Reverse translation (Platform → CrossGL)
│           ├── DirectX/             # HLSL → CrossGL (1,102 lines)
│           │   ├── DirectxLexer.py
│           │   ├── DirectxParser.py
│           │   ├── DirectxAst.py
│           │   └── DirectxCrossGLCodeGen.py
│           ├── Metal/               # Metal → CrossGL (1,131 lines)
│           │   ├── MetalLexer.py
│           │   ├── MetalParser.py
│           │   ├── MetalAst.py
│           │   └── MetalCrossGLCodeGen.py
│           ├── Opengl/              # GLSL → CrossGL (1,250 lines)
│           │   ├── OpenglLexer.py
│           │   ├── OpenglParser.py
│           │   ├── OpenglAst.py
│           │   └── openglCrossglCodegen.py
│           ├── slang/               # Slang → CrossGL (1,264 lines)
│           │   ├── SlangLexer.py
│           │   ├── SlangParser.py
│           │   ├── SlangAst.py
│           │   └── SlangCrossGLCodeGen.py
│           └── Mojo/                # Future: Mojo support
```

### Key Files

- **`_crosstl.py`**: Main entry point, `translate()` function
- **`lexer.py`**: CrossGL tokenization rules
- **`parser.py`**: CrossGL grammar and AST construction
- **`ast.py`**: AST node classes (ShaderNode, FunctionNode, etc.)
- **`*_codegen.py`**: Platform-specific code emission
- **`*CrossGLCodeGen.py`**: Platform → CrossGL converters

---

## Testing

CrossTL includes a comprehensive test suite covering all translation paths.

### Running Tests

```bash
# Run all tests
pytest tests/

# Run with coverage
pytest tests/ --cov=crosstl --cov-report=html

# Run specific test module
pytest tests/test_translator/test_codegen/test_directx_codegen.py

# Run backend tests
pytest tests/test_backend/

# Verbose output
pytest tests/ -v
```

### Test Structure

```
tests/
├── test_translator/              # Forward translation tests
│   ├── test_lexer.py            # CrossGL lexer tests
│   ├── test_parser.py           # CrossGL parser tests
│   └── test_codegen/            # Code generation tests
│       ├── test_directx_codegen.py
│       ├── test_metal_codegen.py
│       ├── test_opengl_codegen.py
│       └── test_slang_codegen.py
└── test_backend/                 # Reverse translation tests
    ├── test_directx/            # HLSL → CrossGL
    ├── test_metal/              # Metal → CrossGL
    ├── test_opengl/             # GLSL → CrossGL
    └── test_slang/              # Slang → CrossGL
```

### Test Coverage

- **26 test modules** covering all major components
- Lexer correctness for each platform
- Parser validation and error handling
- Code generation output verification
- Round-trip translation tests (Platform → CrossGL → Platform)
- Edge cases and error conditions

---

## Contributing

We welcome contributions from the community! Whether you're fixing bugs, adding features, improving documentation, or writing tests, your help is appreciated.

### How to Contribute

1. **Fork** the repository on GitHub
2. **Clone** your fork locally
3. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
4. **Make** your changes
5. **Write** tests for new functionality
6. **Run** the test suite to ensure everything passes
7. **Commit** your changes (`git commit -m 'Add amazing feature'`)
8. **Push** to your branch (`git push origin feature/amazing-feature`)
9. **Open** a Pull Request

### Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/crosstl.git
cd crosstl

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -e .
pip install pytest pytest-cov

# Run tests
pytest tests/
```

### Code Standards

- Follow PEP 8 style guidelines
- Write docstrings for public functions and classes
- Add type hints where applicable
- Include unit tests for new features
- Update documentation as needed

### Pull Request Guidelines

- Provide a clear description of the changes
- Reference any related issues
- Ensure all tests pass
- Update documentation if needed
- Keep commits focused and atomic

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Community

### Stay Connected

Join our community to stay updated, ask questions, and share your projects:

- **Website**: [https://crossgl.net/](https://crossgl.net/)
- **Documentation**: [https://crossgl.github.io/crossgl-docs/](https://crossgl.github.io/crossgl-docs/)
- **Twitter**: [@crossGL_](https://x.com/crossGL_)
- **LinkedIn**: [CrossGL](https://www.linkedin.com/company/crossgl/)
- **Discord**: [Join our server](https://discord.com/invite/uyRQKXhcyW)
- **YouTube**: [CrossGL Channel](https://www.youtube.com/channel/UCxv7_flRCHp7p0fjMxVSuVQ)

### Getting Help

- **Issues**: Report bugs and request features on [GitHub Issues](https://github.com/CrossGL/crosstl/issues)
- **Discussions**: Ask questions and share ideas
- **Discord**: Real-time community support
- **Examples**: Check out the [demos repository](https://github.com/CrossGL/demos)

### Resources

- **Getting Started Notebook**: [Interactive Tutorial](https://colab.research.google.com/drive/1reF8usj2CA5R6M5JSrBKOQBtU4WW-si2?usp=sharing#scrollTo=D7qkQrpcQ7zF)
- **Language Specification**: [CrossGL Language Guide](https://crossgl.github.io/crossgl-docs/language.html)
- **Design Philosophy**: [Architecture Overview](https://crossgl.github.io/crossgl-docs/design.html)

---

## License

CrossTL is licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for full details.

```
Copyright 2024 CrossGL Team

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

## Acknowledgments

### Contributors

We thank all our contributors who have helped shape CrossTL:

<a href="https://github.com/CrossGL/crosstl/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=CrossGL/crosstl" />
</a>

### Dependencies

CrossTL is built with:
- **gast**: Generic AST manipulation library
- **pytest**: Testing framework

### Inspiration

CrossTL draws inspiration from successful cross-platform compilation projects and the growing need for shader portability in modern graphics development.

---

## Roadmap

### Current Status

- ✅ CrossGL language specification
- ✅ Bidirectional translation for DirectX, Metal, OpenGL, Slang
- ✅ Comprehensive type and semantic mapping
- ✅ Production-ready Python API
- ⚠️ Experimental Vulkan SPIR-V support

### Future Plans

- Enhanced Vulkan SPIR-V generation
- Mojo backend support
- Advanced optimization passes
- Shader validation and analysis tools
- IDE integration and language server
- WebGPU backend support
- Performance profiling and metrics

---

## Support CrossTL

If you find CrossTL useful, consider:
- ⭐ **Starring** the repository
- 🐛 **Reporting** bugs and issues
- 💡 **Suggesting** features and improvements
- 📖 **Improving** documentation
- 🔀 **Contributing** code
- 📢 **Sharing** with others

---

<div align="center">

**Thank you for using CrossTL!**

Made with ❤️ by the CrossGL Team

[⬆ Back to Top](#crosstl---universal-shader-translation-framework)

</div>
