# ctapkit roadmap: follow-ups, as documents

ctapkit is a plan directory. Its obligation matrix is the table in [PLAN.md](PLAN.md); this file adds nothing to it.
Everything below is a proposal or an owner decision, written as prose so that no row here is read by the planning tools
as an obligation before the owner accepts it. The deliverable of every item is a document or a decision, never a
package (`AGENTS.md`).

Written 2026-12-02.

## State

- Plan only: `AGENTS.md`, `PLAN.md`, `docs/sources.md`, this file.
- The matrix has 12 rows, `ctap.cbor-canonical` to `ctap.pin-protocols`, all `[ ]`, every Evidence name recorded as
  **`deferred: no code directory`**.
- Registered with no tier and no wave.

## Owner decisions still open

- **D1, the name.** `ctapkit` was the requested name. Checked 2026-12-02 against the snapshot of 936,266 names: both PyPI
  signals 404, and one keystroke from the live packages `capkit`, `chapkit`, `crapkit` and `tapkit`. The directory keeps
  the name; a release waits on one with no live neighbour.
- **D2, the language.** Shares `rdpkit`'s decision (D2 there), because the virtual authenticator is linked into it.
- **D3, whether `webauthnkit` depends on this project.** A relying party verifies what an authenticator made and needs no
  CTAP. A client platform talks CTAP. They may be one dependency in one direction, or none; no arrow is recorded until a
  consumer needs one.
- **D4, hybrid transport and BLE.** Out of the ladder; each needs a radio or a tunnel server.
- **D5, which CTAP versions.** The `fido` collection reads 2.1 and 2.2; the Alliance's pages do not offer 2.0 today.
- **D6, U2F (CTAP1).** The `fido` collection lists U2F among its documents. Whether the older U2F framing and its
  register and authenticate commands belong in this project's ladder, and at which rung, is open. Recorded 2026-12-20 when
  the owner chose to keep Yubico-specific interfaces in their own project (`ykit`) and leave FIDO standards here. Nothing
  has been read yet.
