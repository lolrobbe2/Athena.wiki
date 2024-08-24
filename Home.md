# Athena Documentation

Welcome to the Athena documentation wiki! Athena is a C++ library designed for efficient binary data handling with advanced features such as compression and sectioning. This wiki provides comprehensive information on how to use Athena effectively.

## Overview

Athena allows you to:
- **Write and Read Binary Data:** Serialize and deserialize structs and classes in a binary format.
- **Compress Data:** Utilize LZ4 compression for efficient storage.
- **Section Data:** Divide files into independent sections that can be managed separately.
- **Ensure Compatibility:** Handle trivially copyable types to ensure backward and forward compatibility.

## Key Features

- **LZ4 Compression:** Efficiently compress data using the LZ4 algorithm.
- **Section Management:** Independently manage sections of a file. Note that with `fileStreamReader`, each section is decompressed only when it is accessed for the first time.
- **Compatibility:** Trivially copyable types ensure backward and forward compatibility, making it easier to evolve data structures over time.

## Getting Started

1. **Installation:** Follow the build instructions to compile Athena and its dependencies.
2. **Usage Examples:** Check out examples for writing and reading binary data with Athena.
3. **API Reference:** Explore the available API methods and their usage.

## Documentation

- [Build Instructions](build.md): How to build Athena from source.
- [File Stream Writer/Reader](Streams): Examples for using [`fileStreamWriter`](fileStreamWriter) and [`fileStreamReader`](fileStreamReader). Note that [`fileStreamReader`](fileStreamReader) decompresses each section only when it is first accessed.
- [Trivially Copyable Types](#trivially-copyable-structs-and-classes): Learn about trivially copyable structs and classes and how they ensure compatibility.

## Contributing

We welcome contributions to Athena! If you have suggestions or improvements, please refer to our [contributing guidelines](contributing.md).

## Support

If you encounter any issues or have questions, feel free to open an issue in the [GitHub repository](https://github.com/lolrobbe2/Athena/issues).

Thank you for using Athena!
