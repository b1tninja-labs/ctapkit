# ctapkit: a CTAP2 client and a virtual authenticator, built from the specifications

Status: **plan, unsequenced (tier 0, wave 0).** Written 2026-12-02. No code, by rule (`AGENTS.md`).

## The idea

The FIDO Client to Authenticator Protocol, in two halves that test each other: a host-side client that talks to an
authenticator (get its information, make a credential, get an assertion, manage a PIN), and a **virtual authenticator**
that answers the same commands in software. The virtual half is the reason to build the project at all: `rdpkit`'s
WebAuthn spike, and any passkey test, needs an authenticator that is repeatable, needs no person pressing a key, and
cannot lock a real device by being wrong three times.

**Decided 2026-12-02 (owner): built from the official specification.** The FIDO Alliance publishes CTAP; `primarysource`
now has a `fido` collection that reads it.

## What it must not do

- **Export or log private key material.** The virtual authenticator holds keys the way a real one does: it signs and it
  never returns the key. A test seam may inject a key at construction, not read one back.
- **Pretend to be hardware.** The virtual authenticator identifies itself as virtual in its own information response and
  in every attestation it makes, so a relying party can refuse it.
- **Touch a real device without being asked.** A real device is opened only by an explicit caller choice; enumeration
  does not send a command that could consume a PIN retry.

## Specification spine

Detail and state: `docs/sources.md`.

| Layer | Documents |
|---|---|
| Commands and data | FIDO CTAP 2.1 and 2.2 (the `fido` collection) |
| Encoding | RFC 8949 (CBOR), RFC 8610 (CDDL); CTAP defines its own canonical form |
| Keys and signatures | RFC 9052 and RFC 9053 (COSE) |
| Transports | USB HID (CTAPHID, in CTAP), NFC and BLE (in CTAP); hybrid transport is a separate item |
| What a relying party sees | W3C Web Authentication (`webauthnkit`) |

## Ladder

| Rung | Ends with |
|---|---|
| 0 | The specification read through `primarysource`, and the CBOR encoder's canonical form pinned against the text |
| 1 | The virtual authenticator answers `getInfo`, `makeCredential` and `getAssertion` over an in-process channel |
| 2 | The client drives the virtual authenticator end to end, and `webauthnkit` verifies what it makes |
| 3 | CTAPHID framing, so a real device can be spoken to |
| 4 | PIN and user-verification protocols |

## Obligations

| Id | Spec | Status | Where | Evidence | Rung |
|---|---|---|---|---|---|
| `ctap.cbor-canonical` | CTAP 2.2 (encoding rules); RFC 8949 | [ ] | `cbor` | `tests/test_cbor.py::test_ctap_canonical_form_is_byte_exact` (to be written) | 0 |
| `ctap.cddl` | RFC 8610; CTAP 2.2 | [ ] | `cbor` | `tests/test_cddl.py::test_messages_validate_against_the_specification_cddl` (to be written) | 0 |
| `ctap.getinfo` | CTAP 2.2 | [ ] | `authenticator` | `tests/test_getinfo.py::test_virtual_authenticator_reports_itself_as_virtual` (to be written) | 1 |
| `ctap.make-credential` | CTAP 2.2; RFC 9052 | [ ] | `authenticator` | `tests/test_make_credential.py::test_credential_and_attestation_object_round_trip` (to be written) | 1 |
| `ctap.get-assertion` | CTAP 2.2; RFC 9052 | [ ] | `authenticator` | `tests/test_get_assertion.py::test_assertion_verifies_under_the_credential_key` (to be written) | 1 |
| `ctap.error-codes` | CTAP 2.2 | [ ] | `errors` | `tests/test_errors.py::test_every_status_byte_in_the_specification_is_named` (to be written) | 1 |
| `ctap.no-key-export` | this document | [ ] | `authenticator` | `tests/test_keys.py::test_private_key_is_never_returned_or_logged` (to be written) | 1 |
| `ctap.virtual-flag` | this document | [ ] | `authenticator` | `tests/test_attestation.py::test_virtual_authenticator_cannot_be_mistaken_for_hardware` (to be written) | 1 |
| `ctap.client` | CTAP 2.2 | [ ] | `client` | `tests/test_client.py::test_client_against_virtual_authenticator` (to be written) | 2 |
| `ctap.hid-framing` | CTAP 2.2 (CTAPHID) | [ ] | `hid` | `tests/test_hid.py::test_initialisation_continuation_packets_round_trip` (to be written) | 3 |
| `ctap.no-pin-burn` | CTAP 2.2 | [ ] | `client` | `tests/test_pin.py::test_enumeration_never_consumes_a_pin_retry` (to be written) | 3 |
| `ctap.pin-protocols` | CTAP 2.2 | [ ] | `pin` | `tests/test_pin.py::test_pin_protocol_round_trip` (to be written) | 4 |

Spec cells name documents, not sections; sections are filled in only after they have been read through `primarysource`
and recorded in `docs/sources.md`. No test exists for any row: this directory holds no code.

## Non-goals

- Hardware, firmware, or a claim of certification. A virtual authenticator is a test instrument.
- Anything about a relying party. That is `webauthnkit`.
- Enterprise attestation and credential management, until a consumer needs them.
