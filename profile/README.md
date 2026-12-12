<div align="center">
  <img src="../assets/mt6768-community-banner.png" alt="Transsion MT6768 Community Development — Infinix, TECNO and itel" width="100%" />

  <br />

  <p>
    <img src="https://img.shields.io/badge/PLATFORM-MT6768-F57C00?style=for-the-badge&labelColor=171A1F" alt="Platform: MT6768" />
    <img src="https://img.shields.io/badge/FOCUS-ANDROID%20DEVELOPMENT-3DDC84?style=for-the-badge&labelColor=171A1F" alt="Focus: Android development" />
    <img src="https://img.shields.io/badge/COMMUNITY-OPEN%20COLLABORATION-168BFF?style=for-the-badge&labelColor=171A1F" alt="Community: open collaboration" />
  </p>

  <h3>Independent Android development for the MT6768 platform</h3>
  <p><b>Build · Port · Debug · Document · Share</b></p>
</div>

---

<div align="center">
  <a href="#about">ABOUT</a> &nbsp; ◆ &nbsp;
  <a href="#development-areas">DEVELOPMENT</a> &nbsp; ◆ &nbsp;
  <a href="#get-involved">GET INVOLVED</a> &nbsp; ◆ &nbsp;
  <a href="#contribution-guidelines">CONTRIBUTE</a> &nbsp; ◆ &nbsp;
  <a href="#reporting-issues">SUPPORT</a>
</div>

## <img src="https://img.shields.io/badge/01-ABOUT-168BFF?style=flat-square&labelColor=171A1F" alt="01 About" /> About

**Transsion MT6768 Community Development** is an independent, community-driven space for Android developers, device maintainers, testers, researchers, and enthusiasts working with Transsion devices built around the **MediaTek MT6768 platform**.

Our aim is to make device development more accessible through practical source code, careful hardware investigation, reproducible fixes, testing, and clear technical documentation.

> **Our principle:** understand the problem, verify the hardware, fix the root cause, and document the result.

## <img src="https://img.shields.io/badge/02-DEVELOPMENT-00A86B?style=flat-square&labelColor=171A1F" alt="02 Development" /> Development areas

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📱 Android & device trees</h3>
      Device configuration, product definitions, init setup, partition layouts, overlays, framework integration, and device bring-up.
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Kernel & drivers</h3>
      Kernel configuration, driver/source research, hardware interfaces, compatibility analysis, and kernel debugging.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧩 ROM development</h3>
      Android-based ROM bring-up, build integration, vendor adaptation, compilation, and device-specific fixes.
    </td>
    <td width="50%" valign="top">
      <h3>🛠️ Recovery & firmware</h3>
      Recovery configuration, boot and partition research, flashing documentation, and firmware investigation.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔬 Testing & debugging</h3>
      Boot analysis, log collection, SELinux investigation, hardware validation, and reproducible test reports.
    </td>
    <td width="50%" valign="top">
      <h3>📚 Documentation & tools</h3>
      Build guides, scripts, technical notes, known limitations, troubleshooting references, and maintenance tools.
    </td>
  </tr>
</table>

## <img src="https://img.shields.io/badge/03-PLATFORM-F57C00?style=flat-square&labelColor=171A1F" alt="03 Platform" /> Platform scope

The organization focuses on work related to **MediaTek MT6768-based Transsion devices**, including the Infinix, TECNO, and itel families where a device is confirmed to use the target platform.

| Check before using a repository | Why it matters |
|---|---|
| Device model and codename | Similar product names can have different hardware variants. |
| SoC/platform and board configuration | A shared SoC does not guarantee identical device support. |
| Firmware/vendor base | Vendor components and firmware requirements can differ. |
| Branch and development status | Experimental, untested, and maintained branches must be distinguished. |

**Important:** platform association does not guarantee compatibility across every model, region, firmware, or hardware revision. Always follow the repository's device-specific documentation.

## <img src="https://img.shields.io/badge/04-GET%20INVOLVED-168BFF?style=flat-square&labelColor=171A1F" alt="04 Get involved" /> Get involved

<table>
  <tr>
    <td align="center" width="25%"><h3>💻</h3><b>Developers</b><br /><sub>Code, device trees, kernel work, build fixes, and tools.</sub></td>
    <td align="center" width="25%"><h3>🧪</h3><b>Testers</b><br /><sub>Hardware validation, regression checks, and clear test reports.</sub></td>
    <td align="center" width="25%"><h3>🔍</h3><b>Researchers</b><br /><sub>Driver research, boot investigation, and compatibility studies.</sub></td>
    <td align="center" width="25%"><h3>📝</h3><b>Documenters</b><br /><sub>Guides, troubleshooting notes, and technical references.</sub></td>
  </tr>
</table>

You do not need to be an expert to contribute. Start with a focused issue, a verified observation, a documentation improvement, or a small reproducible test.

## <img src="https://img.shields.io/badge/05-CONTRIBUTE-00A86B?style=flat-square&labelColor=171A1F" alt="05 Contribute" /> Contribution guidelines

1. **Choose the correct repository.** Read its README, supported device list, branch details, and existing issues.
2. **Avoid duplicate work.** Search open and closed issues and pull requests before starting.
3. **Keep changes focused.** Use a dedicated branch and make each change easy to review.
4. **Explain the reason.** Describe the problem, root cause, implementation, and expected impact.
5. **Test honestly.** State the exact device, firmware, build environment, and test result. Mark untested work clearly.
6. **Document limitations.** Include known regressions, dependencies, and anything reviewers should verify.

### Pull request checklist

- [ ] The change is relevant to the repository and target device.
- [ ] The root cause or motivation is explained.
- [ ] Device, firmware, branch, and build details are included where relevant.
- [ ] Testing performed is documented accurately.
- [ ] Logs are trimmed to relevant evidence and sensitive data is removed.
- [ ] Licensing and original author credits are preserved.

## <img src="https://img.shields.io/badge/06-ISSUES-EA580C?style=flat-square&labelColor=171A1F" alt="06 Issues" /> Reporting issues

A useful report should include:

- Device model, codename, and hardware variant
- SoC/platform and firmware or vendor version
- ROM/recovery name, branch, build date, and installation method
- Exact reproduction steps, expected behaviour, and actual behaviour
- Relevant logs, screenshots, and whether the issue occurs on a clean setup

For boot failures, attach the relevant boot, kernel, recovery, or SELinux evidence where available. Remove passwords, access tokens, private keys, IMEI numbers, serial numbers, and other personal or sensitive information before sharing logs.

## <img src="https://img.shields.io/badge/07-COMMUNITY-64748B?style=flat-square&labelColor=171A1F" alt="07 Community" /> Community standards

- Be respectful, constructive, and welcoming.
- Credit original authors and respect repository licenses.
- Prefer verified root-cause fixes over unexplained workarounds.
- Keep technical discussions evidence-based and reproducible.
- Distinguish tested, partially tested, and experimental work.
- Do not claim official support or endorsement without authorization.

## <img src="https://img.shields.io/badge/08-ALBINOVA-64748B?style=flat-square&labelColor=171A1F" alt="08 Albinova" /> Part of Albinova

This community is part of **Albinova — The Complete Tech**. It is an independent development initiative intended to support open collaboration, technical learning, and responsible software development.

---

<div align="center">
  <img src="../assets/mt6768-community-footer.svg" alt="Build, Port, Debug, Document, Share — MT6768 Community Development" width="100%" />
  <br /><br />
  <sub><b>Infinix · TECNO · itel | MT6768 Development</b></sub>
  <br />
  <sub>Independent community project. Not an official Transsion, Infinix, TECNO, itel, or MediaTek project, and not endorsed by those companies. Product and company names are trademarks of their respective owners.</sub>
</div>
