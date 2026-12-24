## InstallerLab 6.0.0 — Native MSIX packaging

InstallerLab 6 adds a new Windows desktop Application build target: MSIX. It provides a path from a prepared, self-contained Windows application (including B4J portable builds) to a package suitable for Microsoft Partner Center submission.

### What's new
- Build MSIX packages with the native Windows AppX Packaging API, without requiring an installed Windows SDK or MakeAppx for packaging.
- Configure Package/Identity Name, Publisher (the exact CN= value), and Publisher Display Name independently in App Information.
- Explicit confirmation of the MSIX payload-only workflow. Classic installer file rules, registry, prerequisites, services and custom installer actions are not applied to MSIX.
- CLI MSIX builds using the explicit MsixPayloadOnly=True setting.
- Keep existing output packages; subsequent builds receive a unique filename.

### Microsoft Store workflow
Prepare the application's complete runtime folder, verify the identity values from Partner Center, build the MSIX, and upload it for validation and certification. Ribbon UI Studio 5.0.0 was successfully accepted by Partner Center's package validation and submitted for certification using InstallerLab's MSIX output. Certification is still pending.

The generated MSIX is unsigned unless separately signed by an appropriate signing workflow. For local sideloading, a trusted matching certificate is required. Microsoft signs eligible Store packages following its certification and distribution process; security software continues to scan apps. InstallerLab does not bypass antivirus, SmartScreen or Store certification.

Existing EXE, portable, B4J portable, MSI and Bundle build targets remain available.

Documentation: https://installerlab.website/docs/
Comparison: https://installerlab.website/comparison/
