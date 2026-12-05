# X9UInfinityX Infinity-X 4.3 COS17 local manifest

This branch combines Infinity-X 4.3 (Android 17) userspace with the existing
OPPO Find X9 Ultra COS17 device, common, camera, source-kernel, and hardware
support repositories. Every X9UInfinityX project referenced by this manifest
uses a `4.3-COS17` branch. The device, kernel, and Qualcomm branches carry the
tested COS17 sources forward; the Infinity-X userspace forks are based on 4.3.
It also includes the required SM8850 thermal/USB projects and Linux 6.12
kernel build dependencies.

## Initialize and sync

Create and enter an empty source directory:

```bash
mkdir -p ~/android/X9UINFIX
cd ~/android/X9UINFIX
```

Initialize the upstream Infinity-X Android 17 manifest:

```bash
repo init --no-repo-verify --git-lfs \
  -u https://github.com/ProjectInfinity-X/manifest \
  -b 17 \
  -g default,-mips,-darwin,-notdefault
```

Clone this local manifest after `repo init` and before `repo sync`:

```bash
git clone -b 4.3-COS17 \
  https://github.com/X9UInfinityX/local_manifests \
  .repo/local_manifests
```

Sync the source tree:

```bash
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune \
  --force-sync -j$(nproc --all)
```

To update an existing local-manifest checkout later:

```bash
git -C .repo/local_manifests pull --ff-only
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune \
  --force-sync -j$(nproc --all)
```

## Scope

`x9u-4.3.xml` and `lighthouse-kernel.xml` select `4.3-COS17` for all 42
X9UInfinityX forks. Device, camera, kernel, Qualcomm/Lineage hardware,
build/release, SettingsIntelligence, Permission, and MediaProvider retain their
tested source history on the newly named branch; they have not been rebased
onto an unrelated Infinity-X upstream repository.

The two SM8850 compatibility projects continue to track their maintained
`lineage-23.2` branches in OnePlus-SM8850-Development. The kernel-platform
manifest retains the Android 16-based Linux 6.12 revisions required by the
device while the Android userspace is based on Infinity-X 17.
