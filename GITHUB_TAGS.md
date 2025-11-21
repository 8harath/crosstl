# GitHub Repository Tags and Categories

This document provides recommended tags, topics, and categories for the CrossTL repository to improve discoverability and accurately represent the project's domain and technologies.

---

## Primary GitHub Topics

Use these as GitHub repository topics (up to 20 allowed):

### Core Technology
```
shader
shader-compiler
shader-translator
cross-platform
graphics
gpu
opengl
metal
directx
vulkan
hlsl
glsl
spir-v
```

### Language & Framework
```
python
compiler
transpiler
ast
code-generation
cross-compilation
```

### Domain & Use Cases
```
game-development
graphics-programming
computer-graphics
3d-graphics
rendering
shader-development
```

### Development Tools
```
developer-tools
build-tools
translation
code-conversion
```

---

## Recommended GitHub Topics (Prioritized)

### Tier 1: Essential (Must Have)
1. `shader`
2. `shader-compiler`
3. `cross-platform`
4. `graphics`
5. `opengl`
6. `metal`
7. `directx`
8. `vulkan`
9. `python`
10. `compiler`

### Tier 2: Important (Should Have)
11. `transpiler`
12. `hlsl`
13. `glsl`
14. `graphics-programming`
15. `game-development`
16. `code-generation`

### Tier 3: Supplementary (Nice to Have)
17. `ast`
18. `spir-v`
19. `rendering`
20. `cross-compilation`

---

## Repository Description

### Short Description (Max 350 characters)
```
Universal shader translation framework for cross-platform graphics development. Bidirectional translation between CrossGL and DirectX (HLSL), Metal, OpenGL (GLSL), Vulkan (SPIR-V), and Slang. Write shaders once, deploy everywhere.
```

### Alternative Descriptions

**Concise Version:**
```
Universal shader translator. Write CrossGL shaders once, deploy to DirectX, Metal, OpenGL, Vulkan, and Slang. Supports bidirectional translation.
```

**Technical Version:**
```
AST-based shader compiler and transpiler supporting bidirectional translation between CrossGL universal shader language and platform-specific APIs (Metal, DirectX/HLSL, OpenGL/GLSL, Vulkan/SPIR-V, Slang).
```

---

## Category Mapping

### GitHub Explore Categories
- **Primary Category**: Developer Tools
- **Secondary Categories**:
  - Graphics
  - Compilers
  - Game Development

### Package Registries

#### PyPI Classifiers
```python
classifiers=[
    "Development Status :: 4 - Beta",
    "Intended Audience :: Developers",
    "Topic :: Software Development :: Code Generators",
    "Topic :: Software Development :: Compilers",
    "Topic :: Multimedia :: Graphics",
    "Topic :: Multimedia :: Graphics :: 3D Rendering",
    "License :: OSI Approved :: Apache Software License",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.8",
    "Programming Language :: Python :: 3.9",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Programming Language :: Python :: 3.13",
    "Operating System :: OS Independent",
    "Environment :: Console",
]
```

#### PyPI Keywords
```python
keywords=[
    "shader",
    "compiler",
    "transpiler",
    "graphics",
    "opengl",
    "metal",
    "directx",
    "hlsl",
    "glsl",
    "vulkan",
    "spir-v",
    "cross-platform",
    "game-development",
    "rendering",
    "gpu",
    "cross-compilation",
]
```

---

## Search Optimization Keywords

### Primary Keywords (High Search Volume)
- shader compiler
- shader translator
- cross-platform shaders
- HLSL to GLSL converter
- Metal shader converter
- DirectX shader
- OpenGL shader

### Long-Tail Keywords (Specific Use Cases)
- convert HLSL to Metal
- translate GLSL to DirectX
- universal shader language
- shader cross-compilation
- bidirectional shader translation
- shader code generator
- multi-platform shader development

### Technical Keywords
- AST-based compiler
- shader intermediate representation
- shader type mapping
- shader semantic mapping
- shader code generation

---

## Social Media Hashtags

### Twitter/X
```
#ShaderDev #GraphicsProgramming #GameDev #OpenGL #Metal #DirectX #Vulkan
#CrossPlatform #HLSL #GLSL #Rendering #GPU #CompilerDesign #DevTools
```

### LinkedIn
```
#GraphicsProgramming #GameDevelopment #SoftwareDevelopment #OpenSource
#3DGraphics #ShaderProgramming #CrossPlatform #DeveloperTools
```

### Reddit Communities
- r/GraphicsProgramming
- r/gamedev
- r/OpenGL
- r/vulkan
- r/programming
- r/Python
- r/opensource

---

## Awesome Lists to Target

Suggest CrossTL for inclusion in:
- [Awesome Graphics](https://github.com/ericjang/awesome-graphics)
- [Awesome Game Development](https://github.com/ellisonleao/magictools)
- [Awesome Shader](https://github.com/radixzz/awesome-glsl)
- [Awesome Python](https://github.com/vinta/awesome-python)
- [Awesome Compilers](https://github.com/aalhour/awesome-compilers)
- [Awesome Vulkan](https://github.com/vinjn/awesome-vulkan)

---

## Project Metadata

### Language Badges
```markdown
![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![HLSL](https://img.shields.io/badge/HLSL-Supported-green.svg)
![GLSL](https://img.shields.io/badge/GLSL-Supported-green.svg)
![Metal](https://img.shields.io/badge/Metal-Supported-green.svg)
![Vulkan](https://img.shields.io/badge/Vulkan-Experimental-yellow.svg)
```

### Technology Badges
```markdown
![DirectX](https://img.shields.io/badge/DirectX-Compatible-blue.svg)
![OpenGL](https://img.shields.io/badge/OpenGL-Compatible-blue.svg)
![Cross-Platform](https://img.shields.io/badge/Cross--Platform-Yes-brightgreen.svg)
```

---

## Open Graph Metadata

For website and social sharing:

```html
<meta property="og:title" content="CrossTL - Universal Shader Translation Framework">
<meta property="og:description" content="Write shaders once, deploy everywhere. Bidirectional translation between CrossGL and DirectX, Metal, OpenGL, Vulkan, and Slang.">
<meta property="og:type" content="website">
<meta property="og:url" content="https://github.com/CrossGL/crosstl">
<meta property="og:image" content="https://github.com/CrossGL/crossgl-docs/blob/main/source/_static/logo.png">
```

---

## Comparison Tags

### Similar Projects/Technologies
Tag CrossTL in relation to:
- SPIRV-Cross
- glslang
- DXC (DirectX Shader Compiler)
- shaderc
- ANGLE

### Differentiation
CrossTL's unique position:
- **Unlike SPIRV-Cross**: Supports bidirectional translation to/from high-level languages
- **Unlike glslang**: Not just GLSL, supports multiple source languages
- **Unlike platform compilers**: Universal source language with multi-target support

---

## Documentation Tags

### Documentation Site Categories
- Getting Started
- API Reference
- Language Specification
- Tutorials
- Examples
- Architecture
- Contributing
- FAQ

### Search Terms for Documentation
- How to convert shaders
- CrossGL syntax
- Shader translation guide
- Multi-platform shader development
- HLSL to Metal conversion
- GLSL to DirectX conversion

---

## NPM Tags (If JavaScript wrapper created)

```json
{
  "keywords": [
    "shader",
    "compiler",
    "graphics",
    "webgl",
    "webgpu",
    "cross-platform",
    "transpiler"
  ]
}
```

---

## Academic Classification

### ACM Computing Classification System
- **Software and its engineering** → Software creation and management → Software verification and validation
- **Software and its engineering** → Software notations and tools → Compilers
- **Computing methodologies** → Computer graphics → Graphics systems and interfaces
- **Computing methodologies** → Computer graphics → Rendering

### arXiv Categories (if publishing paper)
- cs.GR (Graphics)
- cs.PL (Programming Languages)
- cs.SE (Software Engineering)

---

## Implementation Checklist

- [ ] Add topics to GitHub repository settings
- [ ] Update repository description
- [ ] Add badges to README.md
- [ ] Update setup.py with PyPI classifiers and keywords
- [ ] Submit to Awesome lists
- [ ] Create social media posts with hashtags
- [ ] Add Open Graph metadata to website
- [ ] Register on relevant package registries
- [ ] Update documentation with searchable keywords
- [ ] Create comparison documentation vs. similar tools

---

## Monitoring and Analytics

### Track These Metrics
- GitHub stars/forks growth
- PyPI download statistics
- Search ranking for key terms
- Inbound link sources
- Community engagement (issues, PRs, discussions)
- Documentation page views

### SEO Monitoring Tools
- Google Search Console (for crossgl.net)
- GitHub Traffic Analytics
- PyPI Statistics
- Social media analytics

---

**Document Version**: 1.0
**Last Updated**: 2024
**Maintained By**: CrossGL Team
