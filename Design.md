# Goals

1. Clean design and helpful documentation
2. Be extensible to new platforms/architectures while still providing a common set of features
3. Be a foundation that other dynamic analysis tools can be built on top of
4. Provide debugging support for the Rust language (?)

# Project Structure

### High Level

[[rdbg_design.png|alt=design image]]

### File Tree

```
./rdbg_core
  ├── Cargo.toml
  └── src
      ├── lib.rs
      ├── analysis   // In-depth analysis features
      ├── core       // Main debugger code
      ├── formats    // Code for program formats (ELF, PE, etc.)
      ├── loaders    // Loaders for the program formats
      ├── stubs      // OS specific stubs that allow rdbg to work on different systems
      └── util       // Utility files
```

