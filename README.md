# 🌊 OceanBox HEN

**OceanBoxKIT** is an OceanBox-branded, offline PS5 homescreen WebKit autoloader installer based on the ElNino exploit chain and the PS5 WebKit Autoloader project.

The installer packages the exploit page for local AppCache use, allowing the installed homescreen entry to launch without an external web server or an active internet connection.

> **Compatibility:** The underlying project lists PS5 firmware **14.00, 14.10, 14.20, 14.22, 14.23, 14.40 and 14.42**. Actual compatibility depends on the OceanBoxKIT build and has not been independently verified here.

## What OceanBoxKIT provides

- **Homescreen access:** An installed entry for launching the cached WebKit exploit page.
- **Offline operation:** The exploit page is bundled with the installer and loaded from the console's local cache after installation.
- **ELF payload loading:** Integration with `elfldr` on `127.0.0.1:9021`.
- **Automatic payload handoff:** The underlying installer bundles a unified autoloader and Payload Manager.
- **Optional payload list:** When `ps5_autoloader/autoload.txt` is available on supported USB paths or in `/data`, the autoloader processes its entries; otherwise, Payload Manager opens.

## Installation and activation

1. Start with a PS5 on supported firmware **that already has an active jailbreak and can run ELF payloads**.
2. Run the **OceanBoxKIT installer ELF** through your existing ELF loader or Payload Manager.
3. Allow the installer to cache the page and add its homescreen entry.
4. Restart the console after installation.
5. Open the installed OceanBoxKIT entry from the homescreen to launch the offline exploit flow.

If an exploit attempt fails, fully power off the console before retrying. The installer is **not** an initial entry point for an unmodified console: installation requires existing ELF execution access.

## OceanBox HEN: online version

For the browser-based OceanBox modification and activation experience, see the separate repository:

**[OceanBox-HEN](https://github.com/EmirHasan443/OceanBox-HEN)**

OceanBox-HEN documents its own browser-based activation flow and supported firmware. Its requirements and firmware coverage should not be assumed identical to the offline OceanBoxKIT installer.

## Project identity and modifications

OceanBoxKIT is the OceanBox presentation and distribution of the offline installer concept. This README focuses on its installation, offline activation and payload handoff rather than the original fork's release history, donation links or developer-only diagnostic switches.

The underlying exploit, installer and payload components remain credited to their respective authors. OceanBox branding does not imply that the underlying exploit chain was originally developed by OceanBox.

## Credits

- **BreadJS, Ascend, GK1899** and ElNino contributors: ElNino exploit project.
- **eymenhuda**: ElNino fork and offline autoloader integration.
- **itsPLK**: PS5 WebKit Autoloader, unified autoloader and related loader work.
- **OceanBox Repack**: OceanBox project identity and modification.
- Other upstream contributors and third-party license holders are acknowledged in the repository's existing notices.

## License and notices

See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for applicable license terms and third-party acknowledgements.

---

**OceanBoxKIT** | Offline homescreen installer  
**OceanBox-HEN** | [Online browser-based version](https://github.com/EmirHasan443/OceanBox-HEN)
