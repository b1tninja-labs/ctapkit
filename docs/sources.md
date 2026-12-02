# ctapkit sources: the specification spine

Written 2026-12-02. **Read** means read through `primarysource`; **catalogued** means present but not read for this project;
**unverified** means a secondary source said so.

| Document | Used for | State |
|---|---|---|
| FIDO CTAP 2.1 and 2.2 | Commands, data structures, errors, CTAPHID | in the `fido` collection (branch `claude/rdp-collections` in `primarysource`); all 59 documents fetched and indexed 2026-12-02 (2,768 sections); `authenticatorMakeCredential` located; the CDDL blocks and CBOR hex examples were checked by that session to survive conversion; not otherwise read |
| RFC 8949, CBOR | Encoding | in the local RFC library, status Internet Standard (read 2026-12-02); body not read |
| RFC 8610, CDDL | The notation CTAP's messages are written in | Proposed Standard (read 2026-12-02); body not read |
| RFC 9052, RFC 9053, COSE | Key and signature structures | Internet Standard and Informational respectively (read 2026-12-02); body not read |
| W3C Web Authentication, Levels 1 to 3 | What the client hands a relying party | in the `w3c` collection; 316 of 318 Recommendations fetched 2026-12-02 (`dom` and `html` are refused: WHATWG-hosted); not read |
| USB HID specification | The carrier for CTAPHID | not checked; USB-IF's `usb` collection coverage is unknown |

## Unverified

- Whether CTAP 2.0 is obtainable from an official page.
- Whether the HID class specification is needed beyond what CTAP restates.
