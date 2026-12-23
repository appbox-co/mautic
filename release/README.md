# Releasing mautic 5.2.3-4

The image is the released 5.2.3-3 image with two start-up files replaced (see
Dockerfile.release):

- `scripts/mautic.sh` runs `mautic:install` before the web server starts and
  checks its exit status. It marks Mautic installed only when the owner's
  account is the only one, is an administrator and has the right password. If
  not, the container stops and the next start tries again.
- `scripts/30_installer.sh` no longer traces its commands, which copied the
  callback token into the container log.

Existing installs have the `mautic_installed` marker, so neither the install nor
the check runs for them. Images up to 5.2.3-3 also wrote that marker when the
install had failed; updating does not repair such an install.

## Build, gate, push

From a clean checkout of branch `mautic-5.2.3-4` on the Mac, after pushing:

    release/build-on-builder.sh trial      # build and gate, never pushes
    release/build-on-builder.sh release    # build, gate, push, print digest

`release/release-gate.py` is the gate; its docstring lists the checks. It pushes
nothing; the build script pushes only after it passes and the registry reports
the tag absent.

The 5.2.3-1 release (PHP security update) used `release/verify-image.sh`.
