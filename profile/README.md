<p align="center">
  <img src="https://raw.githubusercontent.com/zerocost-dev/.github/master/profile/logo.svg" width="90" alt="zerocost-dev logo">
</p>

# zerocost-dev

C++ and Python libraries and developer tools.

🌐 **Website:** [zerocost-dev.github.io](https://zerocost-dev.github.io)

A recurring goal is a plain `pip install`: [mermaidx](https://github.com/zerocost-dev/mermaidx), [mmdr](https://github.com/zerocost-dev/mmdr), [libstb](https://github.com/zerocost-dev/libstb), [libspeech](https://github.com/zerocost-dev/libspeech), [httpp](https://github.com/zerocost-dev/httpp) and [phasma](https://github.com/zerocost-dev/phasma) need no system packages to be installed first.

![C, C++, Python, Rust, CMake, GitHub Actions](https://skillicons.dev/icons?i=c,cpp,python,rust,cmake,githubactions)

## ⭐ Flagship: [connective](https://github.com/zerocost-dev/connective)

**Reproducible C++ dependencies and builds, shared through PyPI or Git.** Python-powered, Python-optional.

- Declare a dependency once; what was resolved is recorded in `connective.lock`.
- With a vendored resolver, consumers can build from Git or system packages without Python.
- Keeps one version across C++, Python and Cargo files.

```bash
pip install connective
connective init
```

Used by [httpp](https://github.com/zerocost-dev/httpp), [libgsp](https://github.com/zerocost-dev/libgsp), [libstb](https://github.com/zerocost-dev/libstb), [liburlparser](https://github.com/zerocost-dev/liburlparser), [mbedtls-python](https://github.com/zerocost-dev/mbedtls-python), [novasvg](https://github.com/zerocost-dev/novasvg).

## Highlights

<p align="center">
  <a href="https://github.com/zerocost-dev/connective"><img src="https://github-stats-extended.vercel.app/api/pin?username=zerocost-dev&repo=connective&theme=transparent" width="400" alt="connective"></a>
  <a href="https://github.com/zerocost-dev/mermaidx"><img src="https://github-stats-extended.vercel.app/api/pin?username=zerocost-dev&repo=mermaidx&theme=transparent" width="400" alt="mermaidx"></a>
  <a href="https://github.com/zerocost-dev/pygixml"><img src="https://github-stats-extended.vercel.app/api/pin?username=zerocost-dev&repo=pygixml&theme=transparent" width="400" alt="pygixml"></a>
  <a href="https://github.com/zerocost-dev/ctoon"><img src="https://github-stats-extended.vercel.app/api/pin?username=zerocost-dev&repo=ctoon&theme=transparent" width="400" alt="ctoon"></a>
</p>

## Which one do you need?

| I want to… | Try |
|---|---|
| manage C++ dependencies with a lock file | `pip install connective` |
| turn Mermaid text into an image | `pip install mermaidx` |
| render or rasterize SVG | `pip install novasvg` |
| process XML | `pip install pygixml` |
| save tokens with TOON instead of JSON | `pip install ctoon` |
| split a URL into subdomain, domain and suffix | `pip install liburlparser` |
| make HTTP requests or run a small server | `pip install httpp` |
| know how big a package really is | `pip install pip-size` |

## How the projects connect

```mermaid
flowchart LR
  libstb --> novasvg
  novasvg --> mmdr
  novasvg --> mermaidx
  mmdr -. optional .-> mermaidx
  liburlparser --> httpp
  mbedtls["mbedtls-python"] --> httpp
  httpp --> pipsize["pip-size"]
  httpp --> libgsp
  ctoon -. optional .-> pygixml
```

An arrow points from a project to one that uses it. Dotted arrows are optional extras.

## Diagrams and graphics

| Project | What it does | Stars | PyPI |
|---|---|---|---|
| [**mermaidx**](https://github.com/zerocost-dev/mermaidx) | Mermaid diagrams to SVG, PNG, JPG and PDF from Python, without a browser or Node.js | [![Stars](https://img.shields.io/github/stars/zerocost-dev/mermaidx?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/mermaidx/stargazers) | [![PyPI](https://img.shields.io/pypi/v/mermaidx)](https://pypi.org/project/mermaidx/) |
| [**mmdr**](https://github.com/zerocost-dev/mmdr) | Mermaid rendering to SVG, PNG or raw pixels from Python or the command line | [![Stars](https://img.shields.io/github/stars/zerocost-dev/mmdr?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/mmdr/stargazers) | [![PyPI](https://img.shields.io/pypi/v/mmdr)](https://pypi.org/project/mmdr/) |
| [**novasvg**](https://github.com/zerocost-dev/novasvg) | C++17 SVG renderer with Python bindings: parse, query, restyle, rasterize | [![Stars](https://img.shields.io/github/stars/zerocost-dev/novasvg?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/novasvg/stargazers) | [![PyPI](https://img.shields.io/pypi/v/novasvg)](https://pypi.org/project/novasvg/) |
| [**libstb**](https://github.com/zerocost-dev/libstb) | Decode, encode, resize, edit, draw text and compress, from Python and C++ | [![Stars](https://img.shields.io/github/stars/zerocost-dev/libstb?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/libstb/stargazers) | [![PyPI](https://img.shields.io/pypi/v/libstb)](https://pypi.org/project/libstb/) |

## Data and parsing

| Project | What it does | Stars | PyPI |
|---|---|---|---|
| [**pygixml**](https://github.com/zerocost-dev/pygixml) | XML processing in Python (Cython, pugixml and yxml), including constant-memory streaming | [![Stars](https://img.shields.io/github/stars/zerocost-dev/pygixml?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/pygixml/stargazers) | [![PyPI](https://img.shields.io/pypi/v/pygixml)](https://pypi.org/project/pygixml/) |
| [**ctoon**](https://github.com/zerocost-dev/ctoon) | TOON serialization with a C core and bindings for several languages | [![Stars](https://img.shields.io/github/stars/zerocost-dev/ctoon?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/ctoon/stargazers) | [![PyPI](https://img.shields.io/pypi/v/ctoon)](https://pypi.org/project/ctoon/) |
| [**liburlparser**](https://github.com/zerocost-dev/liburlparser) | URL parsing and domain extraction in C++ and Python | [![Stars](https://img.shields.io/github/stars/zerocost-dev/liburlparser?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/liburlparser/stargazers) | [![PyPI](https://img.shields.io/pypi/v/liburlparser)](https://pypi.org/project/liburlparser/) |

## Signal processing

| Project | What it does | Stars | PyPI |
|---|---|---|---|
| [**libgsp**](https://github.com/zerocost-dev/libgsp) | Graph signal processing: C++17 core, Python bindings, WebGL viewer | [![Stars](https://img.shields.io/github/stars/zerocost-dev/libgsp?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/libgsp/stargazers) | [![PyPI](https://img.shields.io/pypi/v/libgsp)](https://pypi.org/project/libgsp/) |
| [**libspeech**](https://github.com/zerocost-dev/libspeech) | Audio I/O, signal processing and ONNX speech models for Python and C++ | [![Stars](https://img.shields.io/github/stars/zerocost-dev/libspeech?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/libspeech/stargazers) | [![PyPI](https://img.shields.io/pypi/v/libspeech)](https://pypi.org/project/libspeech/) |

## Web and security

| Project | What it does | Stars | PyPI |
|---|---|---|---|
| [**httpp**](https://github.com/zerocost-dev/httpp) | HTTP client and server for Python and C++ | [![Stars](https://img.shields.io/github/stars/zerocost-dev/httpp?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/httpp/stargazers) | [![PyPI](https://img.shields.io/pypi/v/httpp)](https://pypi.org/project/httpp/) |
| [**mbedtls-python**](https://github.com/zerocost-dev/mbedtls-python) | Python bindings and C/C++ SDK for Mbed TLS | [![Stars](https://img.shields.io/github/stars/zerocost-dev/mbedtls-python?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/mbedtls-python/stargazers) | [![PyPI](https://img.shields.io/pypi/v/mbedtls)](https://pypi.org/project/mbedtls/) |
| [**phasma**](https://github.com/zerocost-dev/phasma) | Headless browser automation with a bundled PhantomJS | [![Stars](https://img.shields.io/github/stars/zerocost-dev/phasma?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/phasma/stargazers) | [![PyPI](https://img.shields.io/pypi/v/phasma)](https://pypi.org/project/phasma/) |

## Developer tools

| Project | What it does | Stars | PyPI |
|---|---|---|---|
| [**connective**](https://github.com/zerocost-dev/connective) | Reproducible C++ dependencies and builds, shared through PyPI or Git | [![Stars](https://img.shields.io/github/stars/zerocost-dev/connective?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/connective/stargazers) | [![PyPI](https://img.shields.io/pypi/v/connective)](https://pypi.org/project/connective/) |
| [**pip-size**](https://github.com/zerocost-dev/pip-size) | Install size of a PyPI package and its dependencies, without downloading them | [![Stars](https://img.shields.io/github/stars/zerocost-dev/pip-size?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/pip-size/stargazers) | [![PyPI](https://img.shields.io/pypi/v/pip-size)](https://pypi.org/project/pip-size/) |
| [**julialang**](https://github.com/zerocost-dev/julialang) | Install and switch Julia versions with pip | [![Stars](https://img.shields.io/github/stars/zerocost-dev/julialang?style=flat&label=%E2%AD%90)](https://github.com/zerocost-dev/julialang/stargazers) | [![PyPI](https://img.shields.io/pypi/v/julialang)](https://pypi.org/project/julialang/) |
