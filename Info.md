# Basic Information

`Opalith` is a program that uses the MonoLithos engine to compile and execute `OPALs`. Each `OPAL` is a ZIP that has been compiled, which contains raw machine code versions of scripts and, optionally, encoded resources. You can choose, in the ZIP manifest, whether to use the `Kelyphite-A1`, or `KA-1`, encoder, or to use no encoder, to leave the compiled resources in readable plaintext.

## Extra Information

The `MonoLithos` engine is the backend of Opalith. The engine is a `Windows Forms` application and has many hooks specifically designed to make it easily modifiable, primarily having hooks for `CRB` encoders and for defining how to detect, read, and compile languages other than `C#`, which is the programming language used to create Opalith and the MonoLithos engine.

### Documentation

For more info on Opalith and the MonoLithos engine, please refer to the _[documentation](https://github.com/purpleparrotpartpradime/Opalith/wiki/Documentation-of-Opalith)_

#### Currently Supported Programming Languages

These are the programming languages that Opalith currently supports:

- C#
- +C++
- +Java