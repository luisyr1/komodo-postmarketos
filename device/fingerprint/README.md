# Pixel 9 Pro XL fingerprint platform sources

The libfprint 1.94.9 aport in `pmaports/temp/libfprint` adds the Omamobile virtual driver. fprintd connects through a Unix socket owned by root with mode 0600. The bridge translates its requests into calls to the fingerprint HAL. PocketAlfred uses the system fprintd API for its lock screen.

## Build and runtime

* Build the aport in the corresponding pmaports tree with pmbootstrap for aarch64. Include its two checksum-pinned patches. The fork uses pkgrel 101. Review the fork when Alpine updates libfprint. Upstream driver tests are disabled in this aport.
* Build the bridge using `make -C device/fingerprint/bridge NDK="$NDK" CHROOT="$CHROOT"`. NDK r27d on Linux and API 35 were used for the PC link check. CHROOT must already contain the compatible Android runtime libraries from the owner's factory image. The executable runs inside that Android environment.
* The source inventory includes the device properties, startup wrapper, system service and an fprintd drop-in. The service expects the wrapper at `/usr/lib/komodo-fp/komodo-fp-arranque`. The drop-in belongs under `fprintd.service.d`.
* An administrator must separately provision a compatible root-owned chroot runner, compatibility shim, vendor HAL environment and protected storage. Access to runtime, state and socket parent directories must be restricted to root. The wrapper requires the existing provisioning approval and retains the runner's own startup checks. It does not create approval records, accept changed storage, provision a new phone or enable a service. A mismatch requires local investigation.
* The units are supplied as source examples outside boot package installation. A device that boots the reviewed runtime may already have a locally managed service. Replacing its wrapper changes handling of storage drift. Preserve its existing verified configuration until a separate device test.

## Verification boundary

On 30 November 2026 the earlier local r100 build and provisioned runtime on komodo enumerated the reader through fprintd and supported verification from the active graphical session. The candidate removes protocol payload logging from the driver and bridge and removes the bridge's optional UI state file. The wrapper delegates approval checks to the local runtime instead of automatically accepting a changed storage image. These source changes require a separate functional test on hardware.

PC checks cover package checksums, patch application to libfprint 1.94.9, shell syntax and linking the ARM64 bridge. This source delivery contains no installable APK or vendor payload. Derivative files retain their upstream notices; the bridge's upstream MIT license is adjacent.
