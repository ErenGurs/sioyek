# Building sioyek on macOS (this fork)

Tested with Qt 6.7.2 and Xcode's command-line tools.

## 1. Install Qt (once)

```bash
mkdir -p ~/Qt && cd ~/Qt
pip install aqtinstall          # must come before the aqt command
aqt install-qt mac desktop 6.7.2 clang_64 -m all
```

## 2. Get the source

```bash
cd ~/github
git clone https://github.com/ErenGurs/sioyek.git
cd sioyek
git submodule update --init --recursive   # fills mupdf/ and zlib/
```

## 3. Build

```bash
PATH="$HOME/Qt/6.7.2/macos/bin:$PATH" MAKE_PARALLEL=$(sysctl -n hw.logicalcpu) bash build_mac.sh
```

The script produces `build/sioyek.app` (plus `build/sioyek.dmg` and `sioyek-release-mac.zip`).

## 4. Run

```bash
open build/sioyek.app
```

## Notes

- `build_mac.sh` rewrites `QMAKE_MACOSX_DEPLOYMENT_TARGET` in `pdf_viewer_build_config.pro` to the
  major version of the macOS you build on, so `git status` shows that file as modified after a
  build. Don't commit that change.
- With the macOS 27 SDK, Qt 6.7.2 needs two workarounds, already included in this repo:
  `-include arm_acle.h` on arm64 (`pdf_viewer_build_config.pro`) and removal of
  `-framework AGL` from the generated Makefile (`build_mac.sh`).
