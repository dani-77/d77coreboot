# Third-party software and licenses

The [MIT license](LICENSE) covers only the original documentation and scripts by
Daniel Azevedo in this repository (the README files and `iPXE/netboot.ipxe`).
It does **not** cover ROM images, vendor firmware or third-party tools, which
remain under their own terms.

| Component | Where | License |
|---|---|---|
| [coreboot](https://coreboot.org) | coreboot and Libreboot ROM images | [GPL-2.0](LICENSES/GPL-2.0.txt) |
| [SeaBIOS](https://seabios.org) | SeaBIOS payload | [LGPL-3.0](LICENSES/LGPL-3.0.txt) |
| [GNU GRUB](https://www.gnu.org/software/grub/) | GRUB payload (Libreboot T400/X200 images) | [GPL-3.0](LICENSES/GPL-3.0.txt) |
| [Libreboot](https://libreboot.org) | T400/X200 `ukqwerty` images, T480/T480s builds, `libreboot_util/` | Free software under the licenses of each component |
| [flashrom](https://flashrom.org) | `libreboot_util/flashrom/` | GPL-2.0 |
| [iPXE](https://ipxe.org) | `iPXE/general.h` | GPL-2.0 or later, as upstream |
| [coreboot wiki](https://www.coreboot.org/IPXE) | `iPXE/IPXE.pdf` | Terms of the original wiki |

## Proprietary firmware (not free, not licensed by this repository)

Several images contain binary firmware owned by Intel, Lenovo, HP, Libretrend,
NVIDIA and others: Intel flash descriptor, ME, GbE, FSP, memory reference code,
microcode, VGA option ROMs and embedded controller data. This includes
`t480s/Original/bios.rom` (Lenovo stock firmware), `lt1000/` (Libretrend backup)
and the blobs in `x201/`. All rights belong to their respective owners. No
permission to redistribute them is granted here.

Lenovo, ThinkPad, HP, EliteBook, Intel, Libreboot and other names are trademarks
of their owners. This project is not affiliated with or endorsed by any of them.

## Source code for the ROM images

Upstream sources: [coreboot](https://review.coreboot.org/coreboot.git),
[SeaBIOS](https://review.coreboot.org/seabios.git),
[Libreboot (lbmk)](https://codeberg.org/libreboot/lbmk).

coreboot revision recorded in each image (`-dirty` means local changes):

| Image | coreboot revision |
|---|---|
| `HP-2560p-Coreboot/coreboot.rom` | `4.16-557-gf2234422e9` |
| `HP-8470p-Coreboot/coreboot.rom` | `4.16-1292-g46e93f91af` |
| `lt1000/bios.rom` | `v4.9.0.3` |
| `t400/1280_seabios_t400_8mb_vgarom_vesafb.rom` | `4.13-646-gd011f6f900` |
| `t400/t400_8mb_ukqwerty_vesafb.rom` | `1c84243` |
| `t420/coreboot.rom` | `4.17-177-ge4459b3961` |
| `t430/coreboot.rom` | `4.15-944-g63660592dc` |
| `t430/nVidia_T430_coreboot.rom` | `4.15-944-g63660592dc` |
| `t440p/coreboot.rom` | `4.15-1748-g95f8f92451` |
| `t440p/top.rom` | `4.15-1748-g95f8f92451` |
| `t480/Coreboot/d77coreboot.rom` | `25.06-253-ga6bfed801b59-dirty` |
| `t480/Coreboot/seabios_t480_vfsp_16mb_libgfxinit_corebootfb.rom` | `25.06-253-ga6bfed801b59-dirty` |
| `t480/Coreboot/seabios_t480_vfsp_16mb_libgfxinit_txtmode.rom` | `25.06-253-ga6bfed801b59-dirty` |
| `t480s/Coreboot/d77coreboot.rom` | `25.06-253-ga6bfed801b59-dirty` |
| `t480s/Coreboot/seabios_t480s_vfsp_16mb_libgfxinit_corebootfb.rom` | `25.06-253-ga6bfed801b59-dirty` |
| `t480s/Coreboot/seabios_t480s_vfsp_16mb_libgfxinit_txtmode.rom` | `25.06-253-ga6bfed801b59-dirty` |
| `x1-carbon-gen-1/coreboot.rom` | `4.14-321-g43aa527eec` |
| `x1-carbon-gen-1/x1_carbon_MX25L3273E_coreboot.rom` | `4.14-321-g43aa527eec` |
| `x200/1280_seabios_x200_8mb_vgarom_vesafb.rom` | `4.13-646-gd011f6f900` |
| `x200/x200_8mb_ukqwerty_vesafb.rom` | `3774c98` |
| `x201/coreboot.rom` | `4.15-414-gb049eb2d99-dirty` |
| `x220/coreboot.rom` | `4.14-2405-g6c8008283c` |
| `x220t/coreboot.rom` | `4.14-2405-g6c8008283c` |
| `x230/coreboot.rom` | `4.13-3305-g8f3e1192df-dirty` |
| `x230/top.rom` | `4.13-3305-g8f3e1192df-dirty` |
| `x230t/coreboot.rom` | `4.13-3305-g8f3e1192df-dirty` |
| `x230t/top.rom` | `4.13-3305-g8f3e1192df-dirty` |
