# Publishing `magic-home-controller` to the AUR

The AUR repository is `ssh://aur@aur.archlinux.org/magic-home-controller.git`
(web page: <https://aur.archlinux.org/packages/magic-home-controller>).
AUR package repos have a single `master` branch containing `PKGBUILD`,
`.SRCINFO`, and any local sources the PKGBUILD references
(`magic-home-controller.desktop`, `magic-home-controller.png`).

## One-time setup

1. Register at <https://aur.archlinux.org> and add your SSH public key under
   **My Account → SSH Public Key**.
2. Make sure SSH uses that key, for example in `~/.ssh/config`:

   ```text
   Host aur.archlinux.org
     User aur
     IdentityFile ~/.ssh/aur
   ```

3. Check access:

   ```bash
   ssh aur@aur.archlinux.org help
   ```

4. Push the prepared initial commit (branch `master`, remote `aur`):

   ```bash
   cd magic-home-controller-aur
   git push aur master
   ```

## Updating for a new release

1. In `packaging/arch/PKGBUILD` bump `pkgver`, reset `pkgrel=1` and set
   `_commit` to the release tag's commit (`git rev-list -n1 vX.Y.Z`).
   From the release where the tag already includes the Linux support, this is
   the tagged commit itself.
2. Refresh checksums and metadata on an Arch machine:

   ```bash
   cd packaging/arch
   updpkgsums          # pacman-contrib
   makepkg --printsrcinfo > .SRCINFO
   ```

3. Test the package:

   ```bash
   makepkg -s --noconfirm
   ```

4. Copy `PKGBUILD`, `.SRCINFO`, `magic-home-controller.desktop` and
   `magic-home-controller.png` into the AUR clone, commit, and push:

   ```bash
   git add PKGBUILD .SRCINFO magic-home-controller.desktop magic-home-controller.png
   git commit -m "Update to X.Y.Z-1"
   git push aur master
   ```

AUR rejects pushes whose `.SRCINFO` is out of date with `PKGBUILD`, so always
regenerate it and include it in the same commit.
