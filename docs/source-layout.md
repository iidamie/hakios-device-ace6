# Source layout and provenance

The base is [HakiOS at `63fc2b4633bac3af8e57dadab9f5a8d4cb940438`](https://github.com/oosexgang/hakios-xnu-kernel/tree/63fc2b4633bac3af8e57dadab9f5a8d4cb940438), using open-source XNU `8796.121.2`. The base repository is referenced by commit rather than duplicated here.

| Path | Contents |
| --- | --- |
| [`device.conf`](../device.conf), [`configs/`](../configs/), [`soc/`](../soc/) | HakiOS device registration and status, defconfig, board options and the SM8750 layer. |
| [`drivers/`](../drivers/), [`gpu/`](../gpu/), [`uefi/`](../uefi/) | Board drivers and host fixtures, including the V271 desktop driver; the Mu-Silicium UEFI port and its source. |
| [`patches/kernel-common.patch`](../patches/kernel-common.patch), [`patches/kernel-files/`](../patches/kernel-files/) | Changes and files for the pinned common tree, including the loader and XNU adaptation. |
| [`metal-frontend/`](../metal-frontend/) | AdrenoMetal source snapshot with the V270 frontend used in the V271 run. The accompanying MIT notice applies. |
| [`research-tools/`](../research-tools/) | Selected source transforms and the V271 log analysis utility. The historical tool inputs are not included. |
| [`evidence/`](../evidence/) | Aggregate hardware results, with no raw logs or device identifiers. |
| [`SOURCE-SHA256.json`](../SOURCE-SHA256.json) | Byte hashes of the exported source, license notices and evidence. |

Start with a clean checkout of the pinned HakiOS commit. From its root, use:

```sh
git clone https://github.com/iidamie/hakios-device-ace6.git devices/ace6
bash devices/ace6/apply-kernel-patches.sh
python3 tools/hakios-device.py check ace6
```

For manifest-based sync, the [manifest example](manifest.conf.example) goes in the common tree's `devices/manifest.conf`; replace the revision placeholder with the archive commit you want to use. The archive has not been added to the upstream manifest. [GPU dependency pins](../gpu/source-pins.json) describe the AdrenoMetal, metal2vulkan, Turnip and supporting kit inputs. Upstream notices are retained under [`docs/`](.).

`bash devices/ace6/pull-firmware.sh` reads the GPU and ADSP firmware from the owner's rooted PLQ110 while it is in Android. Its output stays in the ignored `firmware/` directory. The [UEFI notes](../uefi/README.md) identify the source and inputs that are not bundled.

This is a source archive, not a bit-for-bit build environment. The original intermediate build trees, firmware, Apple SDK/userland, and RAM-boot images are not redistributed. Some older bring-up notes refer to evidence and scripts from the original workspace that are not in this archive. The index in the root README supersedes those older status notes.

The desktop VM, IOKit client, CPU cache and memory code, framebuffer and IOSurface sources were taken from the sealed kernel build snapshots where available. The standalone runtime planner header matches the hash of the host-checked input used by that kernel. This archive does not include the unfinished packed-command change after V271. [Bring-up history](../bring-up-history.md) is retained as originally written.
