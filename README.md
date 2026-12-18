# libntruprime
Streamlined NTRU Prime cryptosystem - a copy from https://libntruprime.cr.yp.to

This repository is the submodule `cbits/libntruprime` of [simplexmq](https://github.com/simplex-chat/simplexmq).

- [libntruprime-20260717](./libntruprime-20260717): the release tarball, extracted unmodified, with its symbolic links.
- [SOURCE](./SOURCE): the URL and the SHA-256 of the tarball.
- [generate.py](./generate.py): the generator of `simplex_libntruprime`, from the release folder.
- `simplex_libntruprime`: the output of the generator, never edited by hand.
- [check.yml](./.github/workflows/check.yml): the checks of the release and of the generated files.

## Generated files

simplexmq compiles one implementation of each primitive that sntrup761 uses, without libntruprime's dispatch.
For each implementation, the generator writes the files that the build of libntruprime prepares for it
(the comments of generate.py name the lines of the release's `configure`):

- `<operation>_<primitive>_<implementation>/`: the `.c` and `.h` files of the implementation,
  with symbolic links resolved: on Windows, git checks links out as text files;
- `<operation>_<primitive>_<implementation>/crypto_<operation>.h`: the header of the implementation's build directory;
- `crypto_<operation>_<primitive>.h`: the header of `include-build`, with the prefix `simplex_libntruprime`;
- `<operation>_<primitive>.c`: the symbol prefix of the primitive (`CRYPTO_NAMESPACE`)
  and the `.c` file of its implementation.

The KEM implementation also includes `crypto_kem.h`, `crypto_hash_sha512.h` and `randombytes.h`.
They are not generated: they are in `cbits` of simplexmq, with its SHA-512 and the randomness of its calls.

## Verification of the release

- The tarball is identified by its URL and SHA-256 in [SOURCE](./SOURCE).
- libntruprime's releases are published without signatures.
- The release folder equals Debian's copy of the release,
  [`libntruprime_0~20260717.orig.tar.xz`](https://snapshot.debian.org/file/8e15991cbf1eb7a3738f16d859f9f2bfafeb06a3)
  of Debian unstable since 21 July 2026, with SHA-256 fc373ae1d5cbc672012a1d20beb056104dc2aac079d51aff300dd3f9c55bca68.
  Its extraction has the git tree ef9515884cd82ede682bbcb073bd1ca050454a46, the tree of the release folder.
- Debian's files of a version are listed at
  `https://snapshot.debian.org/mr/package/libntruprime/0~<version>-1/srcfiles?fileinfo=1`.

The comparison with Debian's copy is repeated from the root of this repository.
The last two commands print the same tree:

```sh
curl -fsSL -o /tmp/libntruprime-debian.tar.xz https://snapshot.debian.org/file/8e15991cbf1eb7a3738f16d859f9f2bfafeb06a3
echo "fc373ae1d5cbc672012a1d20beb056104dc2aac079d51aff300dd3f9c55bca68  /tmp/libntruprime-debian.tar.xz" \
  | shasum -a 256 -c
mkdir -p /tmp/libntruprime-debian
tar -xJf /tmp/libntruprime-debian.tar.xz -C /tmp/libntruprime-debian
git -C /tmp/libntruprime-debian init -q
git -C /tmp/libntruprime-debian add -A -f
git -C /tmp/libntruprime-debian write-tree --prefix='libntruprime-0~20260717/'
git rev-parse HEAD:libntruprime-20260717
```

## Checks

In CI, on each push and pull request, in steps of one job per platform:

| Platform | Runner | Steps |
|---|---|---|
| x86-64 | ubuntu-24.04 | on the runner |
| aarch64 | ubuntu-24.04-arm | on the runner |
| i686 | ubuntu-24.04 | in a debian:bookworm container for linux/386 |
| armv7 | ubuntu-24.04-arm | in a debian:bookworm container for linux/arm/v7, executed natively by the runner's CPU, or under qemu-user-static on CPUs without 32-bit mode |

In the containers, Python's `platform.machine()`, from which the configure scripts guess the architecture,
returns the kernel's, x86_64 or aarch64: so in steps 4 and 5, `--host=x86` and `--host=arm32` are passed to them.
On armv7, Debian's gcc compiles Thumb code and its clang Arm code:
the inline assembly of cryptoint for 32-bit Arm is tested with clang, its C code with gcc.
Some arm64 runners have CPUs without 32-bit mode, as Neoverse-V3: a linux/arm/v7 process exits there with
`exec format error`. On them, the container is run under qemu-user-static, a warning is shown, and step 7 is skipped,
as valgrind exits under qemu-user with "I failed to allocate space for the application's stack".

1. the tarball of SOURCE is downloaded, its SHA-256 is checked,
   and its extraction is compared with the release folder by `diff -r --no-dereference`;
2. generate.py is run, and the step fails when git shows a changed, new or deleted file in `simplex_libntruprime`;
3. valgrind and python3-capstone are installed from the archive of Ubuntu on the runners, of Debian in the containers,
   the prerequisites of the build in `doc/install.md` of the release;
4. librandombytes 20240318 and libcpucycles 20260901 are built and installed from their release tarballs,
   pinned by SHA-256;
5. the release is built and installed with its `./configure --no-trim` and `make`:
   with `--no-trim`, every implementation that compiles stays in the library (`doc/internals.md`, "Trimming"),
   those of `simplex_libntruprime` included;
6. `ntruprime-test <operation> <primitive> <implementation>` is run for each implementation of `simplex_libntruprime`,
   narrowed by its arguments as in `ntruprime-fulltest` (`doc/test.md` of the release);
   the step fails unless each run exits 0 with the last line `all tests succeeded`,
   and unless each implementation was tested with clang and gcc;
7. the same runs are repeated under valgrind, as the data-flow tests of `doc/test.md`;
8. `simplex_libntruprime` is compared with the files that the build wrote, byte for byte:
   - the files of each implementation, with those of `build/0/<operation>/<primitive>/<implementation>/<compiler>`;
   - `crypto_<operation>_<primitive>.h`, with those of `build/0/include-build`,
     with the prefix `simplex_libntruprime_` read as `ntruprime_`.

   Not compared: `<operation>_<primitive>.c`, as `CRYPTO_NAMESPACE` is defined on the compiler command line
   in the build (`scripts-build/compile`, lines 16 and 22), and the `crypto_kem.h` of the KEM's build directory,
   as the KEM functions are declared static in simplexmq.

The two tarballs of step 4 are byte for byte the original tarballs of Debian's packages, whose SHA-1 names the files:
[`librandombytes_0~20240318.orig.tar.gz`](https://snapshot.debian.org/file/eb2c85976831aa81fc1a04495036336d60de38b5)
and [`libcpucycles_0~20260901.orig.tar.gz`](https://snapshot.debian.org/file/9332665093e34f1182811eb611fc1bbd4df6c05b).

## Moving to another release

From the root of this repository:

1. the new release is extracted into `libntruprime-<version>`, and the previous folder is removed;
   when Debian has the new release, the folder is compared with Debian's copy,
   and section "Verification of the release" is updated;
2. SOURCE is set to the URL and the SHA-256 of the new tarball, and `SRC` of the generator to the new folder;
3. generate.py is run, and the changes are committed.

Then the submodule of simplexmq is set to the new commit, as its cbits/README.md states.
