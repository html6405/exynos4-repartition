This prerelease adds the Galaxy S III GT-I9300 and GT-I9305 to the common
recovery ZIP. The download is now named `Exynos4-System-2GiB.zip`.

**System is erased. Back up your device and have a compatible ROM ready.**
Read the [installation instructions](https://github.com/html6405/exynos4-repartition/blob/v0.3.0-rc1/README.md)
before starting. The ZIP checks the model and actual partition boundaries.

1. In TWRP, leave automatic reboot disabled and install the downloaded ZIP.
2. Install the verified copy from `/tmp/N80xx-System-2GiB.zip` without
   rebooting. The temporary filename is the one used by the tested installer.
3. When the installer reports **ROM installation is ready in this TWRP
   session**, install the ROM in the same session. Otherwise, follow its
   recovery reboot instructions.

| Device / layout | Cache after repartition | Validation |
| --- | ---: | --- |
| GT-N8000, matching 16 GB and 32 GB layouts | 152 MiB | Hardware repartition tests |
| GT-N8010, reported stock 16 GB and 32 GB boundaries | 152 MiB | Host checks and community reports on 16 GB with an adapted earlier ZIP |
| GT-N8010, observed modified 16 GB layout | About 705 MiB | Repartition, same-session LOS23.2 install and boot |
| GT-N8020, observed 16 GB layout | 512 MiB | Hardware repartition and verified return to original layout |
| GT-I9300, observed 16 GB layout with 1536 MiB System | 512 MiB | Two hardware tests, TWRP 3.6.0 and 3.7.0, LOS21 installation and boot |
| GT-I9300, alternate observed 16 GB layout | 951408 KiB | Hardware test, TWRP 3.7.0, LOS21 installation and boot |
| GT-I9305, observed 16 GB layout | 512 MiB | Hardware test, TWRP 3.6.0, original LOS21 System restored and grown, Android boot |

Repartitioning prepares a 2 GiB System partition and filesystem. A ROM can
write a smaller filesystem, as the tested I9300 LOS21 packages do. Use a ROM
built for the intended filesystem size to utilize the full capacity.

See the [validation record](https://github.com/html6405/exynos4-repartition/blob/v0.3.0-rc1/VALIDATION.md)
for exact hardware coverage. The installer, profiles and packaged tools are
byte-identical to the candidate tested on all three I9300 units and the I9305.
