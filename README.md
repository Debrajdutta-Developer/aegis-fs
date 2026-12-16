# AegisFS

AegisFS is an experimental C11 user-space storage prototype exploring content-addressed block files, chunk descriptors, run-length encoding (RLE), and metadata-based file reconstruction.

## Implemented components

- A local storage root with a `blocks/` directory.
- Deterministic 32-byte placeholder digests used to name block files.
- A bounded chunking routine and RLE compression/decompression.
- Metadata records that reference stored blocks and their logical offsets.
- File reconstruction from metadata and block files.
- Basic directory scanning for empty or unreadable block files.
- Metadata-name validation that rejects path separators and unsupported characters.

## Build and test

Requires a C11 compiler and POSIX directory APIs.

```bash
mkdir -p build
cc -std=c11 -Wall -Wextra -Werror -pedantic -I src src/engine.c tests/test_engine.c -o build/test_engine
./build/test_engine
cc -std=c11 -Wall -Wextra -Werror -pedantic -I src src/engine.c tests/test_integration.c -o build/test_integration
./build/test_integration
cc -std=c11 -Wall -Wextra -Werror -pedantic -I src src/engine.c src/main.c -o build/aegis
```

## Security and data-safety limitations

- The digest is a custom non-cryptographic placeholder, **not** BLAKE3 or SHA-256. It does not provide authenticity or adversarial tamper resistance.
- `aegis_verify_integrity()` currently performs only basic file-presence/size checks; it does not recompute and compare content digests.
- Journal recovery and garbage collection are stubs, not implemented durability or reclamation mechanisms.
- Metadata is written as native C structs, so the format is not portable across architectures or compiler ABIs.
- Writes are not transactional or crash-atomic. Do not use this prototype for important or irreplaceable data.
- Chunk descriptors are held in a fixed-size array; oversized inputs are rejected rather than silently truncated.

Use only disposable local test data. This project is a learning/research prototype, not a production filesystem or backup system.

## Repository layout

- `src/engine.c`, `src/engine.h`: storage and chunking implementation
- `src/main.c`: command-line harness
- `tests/`: unit and integration tests
