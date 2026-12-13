> Imported copy of [cgsecurity/testdisk](https://github.com/cgsecurity/testdisk) by cgsecurity, kept for reference.

> Fork maintained by Conor Gomes / 208 Fence and Gate LLC.

License: GPL-2.0, see COPYING.

# TestDisk and PhotoRec

TestDisk and PhotoRec are open-source data recovery tools for partition repair and file recovery. TestDisk focuses on lost partitions and boot-sector repair; PhotoRec recovers files by scanning storage media for known file signatures.

## Purpose

This repository provides the TestDisk, PhotoRec, QPhotoRec, and fidentify source tree for forensic and recovery-support workflows. It is maintained in the Autonomous Agentic Workflows organization as a public utility dependency for disk, image, and storage recovery operations.

## Installation and setup

Prefer packaged releases when you only need the tools. Build from source when you are developing, auditing, or integrating the recovery utilities.

Common Linux build dependencies include:

- C compiler and build tools
- `autoconf` / `automake`
- `pkg-config`
- ncurses development headers
- optional libraries for ext2/ext3/ext4, EWF, iconv, JPEG, NTFS, zlib, and Qt/QPhotoRec support

Debian/Ubuntu example:

```bash
sudo apt-get update
sudo apt-get install build-essential libncurses5-dev libncursesw5-dev ntfs-3g-dev libjpeg-dev uuid-dev zlib1g-dev qtbase5-dev qttools5-dev-tools pkg-config dh-autoreconf git
```

Generate the configure script and build:

```bash
mkdir -p config
autoreconf --install -W all -I config
./configure
make
```

Optional install step:

```bash
sudo make install
```

## Usage examples

Run TestDisk interactively:

```bash
./src/testdisk
```

Run PhotoRec interactively:

```bash
./src/photorec
```

Identify recoverable file formats in a path:

```bash
./src/fidentify /path/to/file-or-directory
```

Review bundled documentation before operating on valuable media:

- `documentation.html`
- `INSTALL`
- manpage templates under `man/`

For recovery work, image the source disk first and operate on the image whenever possible.

## Contributing

1. Branch from the default branch.
2. Keep changes scoped to one tool, file format, platform build fix, or documentation update.
3. Build the affected binaries locally and note the platform used for validation.
4. Do not commit recovered private data, disk images, credentials, wallet secrets, or personally identifiable files.
5. Open a pull request with a concise summary and test/build notes.

## Organization

Part of [Autonomous Agentic Workflows](https://github.com/Autonomous-Agentic-Workflows), a collection of public utilities, skills, and recovery-support tooling for autonomous agent workflows.

## License

See [COPYING](COPYING), [AUTHORS](AUTHORS), and [THANKS](THANKS).
