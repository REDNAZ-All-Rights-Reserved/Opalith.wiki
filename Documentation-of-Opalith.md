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

# Multi-Tiered Restricted Share License (MTRSL)
**Version 1.0**

This License Agreement ("License") is a legally binding contract between the Copyright Holder and any individual or entity ("Recipient") who obtains, possesses, executes, or modifies the software binary or its underlying source code architecture. This License governs all versions, sub-components, and derived works of the software.

---

### Section 1: Definitions and Core Architectural Provisions

1. **Software:** The compiled binary executable, installer packages, assets, and underlying human-readable source code architecture collectively designated under the public-facing identifier **[Opalith]**.
2. **Internal Engine / Technical Nomenclature:** The internal, functional backend processing pipelines, namespaces, class structures, or debugging console outputs designated as **[MonoLithos]**. Recipient explicitly acknowledges that the use of this internal technical nomenclature is functional and descriptive of the underlying software architecture. It does not constitute a public-facing brand identifier or usage "in commerce" under applicable trademark statutes.
3. **Commercial Use:** Any activity intended to generate economic value, revenue, or financial profit, including but not limited to selling, renting, leasing, subscription-based distribution, or bundling the Software with commercial services or advertisements.
4. **Advertising Restriction:** No Recipient may use the Software, its source code, or its associated trademarks to promote, market, or endorse any third-party commercial product, service, or platform without explicit written authorization from the Copyright Holder.
5. **Attribution:** Any authorized preservation, transmission, or viewable manifestation of the Software must retain all original copyright notices, authorship credits, version metadata, and cryptographic verification parameters intact.

---

### Section 2: The Multi-Tiered Distribution Framework

Possession, execution, and transmission rights are strictly partitioned into three distinct operational tiers. A Recipient’s lawful authorization is limited exclusively to the specific tier granted to them.

#### Tier 1: Personal Use License
A Tier 1 License is automatically passed to any secondary party who receives this software bundle directly via an authorized Tier 2 hand-off.
* **Permitted Actions:** The Recipient is granted a non-exclusive, non-transferable, revocable license to possess, execute, test, and privately modify the Software strictly for individual, non-commercial purposes on local computing environments.
* **Prohibited Actions:** The Recipient possesses **zero distribution rights**. The Recipient is strictly prohibited from sharing, sending, or transferring the Software to any third party, transmitting it via peer-to-peer networks, or uploading the binary or source code to any public website, forum, or repository. The chain of distribution terminates completely upon the Recipient's acquisition of the file.

#### Tier 2: Peer-to-Peer Share License
A Tier 2 License is granted exclusively and directly by the original Copyright Holder to verified developers and trusted parties.
* **Permitted Actions:** The Recipient is granted the right to use, modify, and privately transfer an unmodified version of this software package directly to an individual peer. Upon executing this direct, private hand-off, the Recipient automatically delegates a **Tier 1: Personal Use License** to the new recipient.
* **Prohibited Actions:** Distribution rights are restricted strictly to direct, private, individual hand-offs. The Recipient is explicitly prohibited from hosting, mirroring, publishing, or uploading the Software or its source code to any public platform, public repository, cloud storage network, or community forum.

#### Tier 3: Public Share License
A Tier 3 License is retained exclusively by the original Copyright Holder, unless explicitly assigned or transferred to another entity via a formal, written instrument signed by the Copyright Holder.
* **Permitted Actions:** Unrestricted authorization to execute, modify, privately distribute, and publicly publish, host, distribute, or license the Software across open marketplaces and public distribution networks.

---

### Section 3: Intellectual Property and Reverse-Engineering Restrictions

1. **Closed-Source / Source-Available Protections:** The underlying source code of the Software is closed-source and proprietary. When shared under an authorized Tier 2 agreement, it is communicated under a strict expectation of confidentiality. Pursuant to the **Florida Uniform Trade Secrets Act (FUTSA), Florida Statutes Chapter 688**, and corresponding trade secret statutes, unauthorized public disclosure, leaking, or sharing of the source code constitutes a statutory misappropriation of trade secrets.
2. **Reverse-Engineering Ban:** Recipients holding a Tier 1 or Tier 2 license are explicitly prohibited from decompiling, disassembling, reverse-engineering, or using resource-hacking utilities to extract, inspect, or modify the underlying source code, assets, or functional logic of the compiled binary executable, unless explicitly authorized in writing by the Copyright Holder.
3. **Copyright Enforcement:** The compiled binary and human-readable source code are protected under federal and international copyright laws from the moment of creation. Publicly hosting or distributing this Software outside an authorized Tier 3 license constitutes immediate **Federal Copyright Infringement**, enabling the Copyright Holder to execute expedited, non-negotiable DMCA takedown actions against the hosting entity or platform.

---

### Section 4: Absolute Disclaimer of Warranty and Limitation of Liability

1. **Disclaimer of Warranty ("AS IS"):** THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE SOFTWARE IS WITH THE RECIPIENT.
2. **Limitation of Liability:** IN NO EVENT SHALL THE COPYRIGHT HOLDER OR AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES, LOSS OF DATA, SYSTEM FAILURE, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

---

### Section 5: Cryptographic Integrity Verification

To establish immutable proof of ownership and prevent the proliferation of unauthorized or altered forks, authorized distributions of the Software are cataloged via cryptographic hashes. Identical bit-for-bit matches between a disputed binary and the Copyright Holder’s published registry serve as definitive, objective proof of replication in any digital forensics or distribution dispute. 

Modifying the file signature, altering embedded assembly metadata, or stripping copyright variables while leaving the core functional architecture intact does not bypass this License and will be prosecuted under applicable statutory trade secret and copyright frameworks.
