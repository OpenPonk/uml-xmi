# OpenPonk: UML ↔ XMI Reader / Writer

[![Nightly](https://github.com/OpenPonk/uml-xmi/actions/workflows/nightly.yml/badge.svg)](https://github.com/OpenPonk/uml-xmi/actions/workflows/nightly.yml) [![Coverage Status](https://coveralls.io/repos/github/OpenPonk/uml-xmi/badge.svg?branch=master)](https://coveralls.io/github/OpenPonk/uml-xmi?branch=master)

XMI serialization and deserialization between [`OpenPonk/xmi`](https://github.com/OpenPonk/xmi) graphs and [`OpenPonk/uml-metamodel`](https://github.com/OpenPonk/uml-metamodel) models (including applied UML profiles).

## Installation

See [openponk.org/#direct-installation](https://openponk.org/#direct-installation) for the supported Pharo version.

```smalltalk
Metacello new
	baseline: 'OpenPonkUMLXMI';
	repository: 'github://OpenPonk/uml-xmi';
	load.
```

## Basic Usage

### Reading

Reading an XML string/stream without external references:

```smalltalk
model := OPUMLXMIReader readFrom: aXmlStringStream.
```

Reading an XML string/stream with a pathmap:

```smalltalk
pathmap := OPUMLXMIPathmap new.
pathmap add: 'http://www.omg.org/spec/UML/20131001/PrimitiveTypes.xmi'.
pathmap add: 'http://www.omg.org/spec/UML/20131001/UML.xmi' retrieveUsing: [ '/home/user/UML.xmi' asFileReference contents ].
model := OPUMLXMIReader readXmi: aXmlStringStream pathmap: pathmap.
```

### Writing

Writing a UML model to an XML string:

```smalltalk
OPUMLXMIWriter toString: aUmlModel.
```

## Documentation

Part of the [OpenPonk](https://openponk.org) platform. For architecture, the repository catalog, and contributing guidelines, see [`OpenPonk/.github`](https://github.com/OpenPonk/.github/blob/main/profile/README.md).
