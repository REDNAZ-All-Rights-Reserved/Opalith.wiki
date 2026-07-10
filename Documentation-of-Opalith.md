# Opalith

**Opalith** is a portable application packaging format and runtime. It compiles supported source code and application resources into a single **`.opal`** file that can be loaded and executed by the Opalith Runtime.

---

# Features

- Single-file application packages (`.opal`)
- Native executable packaging
- Manifest-driven builds
- Compiled resource bundles (CRB)
- Configurable resource encoders
- Built-in resource encoder registry
- Security scanning through Guardian
- Support for additional packaged binaries
- Architecture-aware compilation

---

# Package Structure

An OPAL package is a ZIP-based container with a defined internal layout.

Example:

```
Example.opal
│
├── opal.header
├── manifest.json
├── program.bin
│
├── resources/
│   ├── image.png.crb
│   ├── font.ttf.crb
│   └── music.ogg.crb
│
└── metadata/
    └── runtime.json
```

---

# Project Structure

Projects are distributed as ZIP archives before compilation.

Example:

```
ExampleProject.zip
│
├── manifest.json
├── Program.cs
│
├── resources/
│   ├── image.png
│   ├── font.ttf
│   └── music.ogg
│
└── data/
    └── settings.json
```

---

# Required Files

## manifest.json

Every project must contain a root `manifest.json`.

Example:

```json
{
    "name": "Example Application",
    "architecture": "x64",
    "resourceEncoder": "None"
}
```

---

# Manifest Fields

## name

Application name.

Example

```json
"name": "Calculator"
```

---

## architecture

Target machine architecture.

Supported values:

```
x64
x86
arm64
```

---

## resourceEncoder

Specifies which registered resource encoder is used when compiling resources.

Built-in values:

```
None
KA1
```

---

# Source Languages

Current built-in compiler:

| Language | Extension |
|----------|-----------|
| C# | `.cs` |

---

# Resources

Every non-source file is treated as a resource.

Examples include:

```
png
jpg
gif
bmp

wav
ogg
mp3

txt
json
xml
csv

ttf
otf

bin
dat
```

Resources are compiled into CRB files before packaging.

---

# CRB Files

CRB stands for:

```
Compiled Resource Binary
```

Each resource becomes:

```
filename.ext.crb
```

Example:

```
logo.png

↓

logo.png.crb
```

Each CRB begins with the `CRB1` header followed by the resource data.

---

# Resource Encoders

Resource encoders transform resource data before it is written into a CRB file.

## None

Stores the original bytes.

No transformation is performed.

---

## KA1

KA1 is Opalith's custom resource encoder.

It transforms resource data into an encoded representation before storage inside CRB files.

The runtime is responsible for decoding encoded resources when they are loaded.

---

# Compilation

Compilation accepts a ZIP project.

Input:

```
Project.zip
```

Output:

```
Project.opal
```

Compilation performs the following steps:

1. Extract project ZIP
2. Read manifest
3. Compile supported source code
4. Compile resources into CRB files
5. Apply the selected resource encoder
6. Create the OPAL package

---

# OPAL Header

Every package contains an `opal.header`.

Example:

```
OPAL
VERSION=1
TYPE=NATIVE_MACHINE_CONTAINER
ARCHITECTURE=x64
ENTRY=program.bin
RESOURCE_ENCODER=None
```

---

# Runtime Metadata

Each package includes:

```
metadata/runtime.json
```

Example:

```json
{
    "runtime":"Opalith",
    "architecture":"x64",
    "resourceEncoder":"None"
}
```

---

# Loader

The Loader is responsible for preparing an OPAL package for execution.

Its responsibilities include:

- verifying package existence
- invoking Guardian
- extracting the OPAL package
- validating the OPAL header
- loading the manifest
- locating `program.bin`
- locating compiled resources
- locating additional packaged binaries
- preparing runtime information

---

# Guardian

Guardian scans every OPAL package before execution.

Guardian performs structural validation of the package and analyzes its contents before allowing execution.

Guardian currently checks:

- package structure
- required files
- malformed archive paths
- metadata
- executable content
- script files
- oversized files
- package integrity

Packages exceeding the configured threat threshold are blocked.

Packages considered high-risk are delegated to Microsoft Defender for additional scanning.

---

# Additional Binaries

Packages may include additional machine-code binaries.

The Loader detects these alongside `program.bin` during package loading.

---

# Resource Encoder Registry

Resource encoders are registered through the resource encoder registry.

The compiler resolves the encoder specified by the manifest before compiling resources.

If the requested encoder is not registered, compilation fails.

---

# Supported Architectures

Current supported targets:

```
x64
x86
arm64
```

---

# File Extensions

| Extension | Purpose |
|----------|---------|
| `.opal` | Application package |
| `.crb` | Compiled Resource Binary |
| `.json` | Manifest and metadata |
| `.bin` | Compiled executable binary |

---

# Build Flow

```
ZIP Project
      │
      ▼
Read Manifest
      │
      ▼
Compile Source Code
      │
      ▼
Compile Resources
      │
      ▼
Encode Resources
      │
      ▼
Create CRB Files
      │
      ▼
Package Into OPAL
```

---

# Runtime Flow

```
Open OPAL
      │
      ▼
Guardian Scan
      │
      ▼
Extract Package
      │
      ▼
Validate Header
      │
      ▼
Load Manifest
      │
      ▼
Load Resources
      │
      ▼
Locate Additional Binaries
      │
      ▼
Prepare Runtime
```

---

# Version

Current package format:

```
OPAL Version 1
```

---

# License

Add your preferred license here (MIT, Apache-2.0, GPL-3.0, etc.).