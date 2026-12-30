# Occupied-Seat Metering of Blind Key Recovery for People Who Have Lost Every Device

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Privacy Technologies](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=privacy-technologies)

---

### Why We Invented This Technology
People who are homeless, fleeing, very poor or robbed can lose their phone and number together, and with them the email, benefits, bank, clinic and job accounts that now rely on one-time codes. In one study of 421 US adults entering supportive housing, 94% owned a phone but 56% had changed phones and 55% had changed numbers within three months ([Rhoades et al. 2017](https://www.researchgate.net/publication/315541163_No_Digital_Divide_Technology_Use_among_Homeless_Adults)). Theft victims in a small interview study struggled to get back in because codes still went to the missing handset ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-bhardwaj.pdf)). No study I found counts how many people are locked out for good. My inference is that homeless people number in the hundreds of thousands on any night in the US alone, and many more low-income phone users worldwide face the same risk. If nothing changes, each lost phone can also mean missed benefit deadlines, appointments, wages and contact with family, which makes homelessness, illness and debt harder to escape. Today's best answers are recovery codes, cloud backups, spare security keys and trusted recovery contacts. They work well for people with safe storage, a second device, a stable number or a reliable friend, which are the things this group often lacks. Passkeys, threshold cryptography, oblivious pseudorandom functions and secure hardware with strict guess limits now make it plausible to recover access without a central identity database or a biometric honeypot.

### The Innovation
## Abstract
Account recovery normally limits guessing by counting failures against an account. That requires an identifier, a central record and a lockout that an abuser can trigger. This invention moves the limit from the account to a place. A public sitting bay uses sensors that detect breathing but cannot identify anyone. It earns one blind key-recovery evaluation for every ten minutes that one living person stays there alone. The person selects eight memorised pictures on any borrowed phone, and the key servers never learn whose vault is being tried. No device, number, document, contact or biometric enrolment is needed. Guessing costs attackers unshareable human time, while the owner can regain compatible accounts within an hour.

## Background & Prior Work
PIN-recovery systems such as [SafetyPin](https://arxiv.org/pdf/2010.06712) protect weak secrets with hardware that checks attempt counts per user. [Little et al.](https://eprint.iacr.org/2024/962.pdf) hide recovery identifiers but retain a server-side counter. [US6829356](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6829356) can require evidence of a hardware token. Pinkas and Sander (2002, recalled) charged human effort through CAPTCHAs, which can be outsourced. Here, sensed solitary occupancy replaces the account counter.

The incumbent is Google's automated recovery without a second factor; the expected margin is about 86 times faster for accounts prepared in advance.

*Basis: 3–5 business days (figure attributed to Google by third-party guides found in search, [example guide](https://forpusyazilim.com/en/blog/google-account-recovery-form)), so at least 72 h. This design: 20 min travel + two 10 min attempts + 10 min logins = 50 min (estimate). 72 h ÷ 0.83 h ≈ 86.*

## Competitive Landscape & Strategic Edge
Google, Apple and government login services rely on surviving devices, numbers, codes or contacts. Password managers can be opened from memory, but remotely guessable secrets must be long, and new-device checks often send a code to the very email that is locked. Biometric identity schemes work empty-handed, but they create permanent templates and can be used on a sleeping or coerced person. Their shared blind spot is the assumption that a guess limit must know which account is being guessed. Cities already run occupancy and footfall sensors that count bodies without naming them. That supposed weakness, being unable to identify anyone, is exactly what a privacy-preserving guess meter needs.

## Core Concept
**Inversion.** The system never asks "who are you?" It asks "has one living person spent ten undisturbed minutes here?" and grants one blind guess in return. Four parts are kept separate: the **bay** (measures time and learns no secrets), the **phone** (handles the secret), five independent **custodians** (hold key shares and see only blinded values), and a public **record store** (holds unlabelled ciphertext). Custodians could be a library consortium, transit agency, clinic network, credit union and university. Any three suffice.

**The secret.** Everyone sees the same eight public panels of 16 pictures. Each person is randomly assigned one picture per panel, giving 16⁸ = 2³² combinations. Because the panels are universal, they reveal nothing about a user. They can be printed on shelter posters or pocket sheets for silent rehearsal, and they need little literacy. A handle, such as name plus birth date, separates users but is not treated as secret. The owner may skip up to two forgotten panels, leaving 28 bits with one skip or 24 bits with two.

**Bay.** A screened, wheelchair-accessible space of about 1.2 × 1.5 m contains:
- a 57–64 GHz FMCW radar (about 5 GHz bandwidth, at least 20 frames/s);
- a 32 × 24 thermal array for counting bodies;
- an overhead time-of-flight sensor at the entrance;
- a secure element for signing, an LTE-M modem and an e-paper QR display.

There is no camera or microphone, and raw sensor data are discarded after each 30-second window. Presence means body movement, or chest motion at 0.1–0.5 Hz. The timer resets if presence is absent for more than 10 s, someone enters or leaves, or a second body is detected. An entrant under 1.3 m tall who arrives with the user is allowed, so parents can bring children.

**Dwell ticket protocol.**
1. When solitary occupancy begins, the bay requests a random nonce from each custodian. Only one nonce may be open per bay.
2. After 600 s of unbroken occupancy, the bay signs the nonces and displays them as a one-time QR ticket.
3. Each custodian checks by its *own clock* that at least 600 s have passed, that the ticket is unused, and that the bay has issued no more than 60 tickets that day.
4. One ticket buys one evaluation for a zero-skip or one-skip attempt. Two-skip attempts use a different master key and cost three tickets, or 30 minutes.

The custodian-side ceiling is essential. A hacked bay, stolen signing key or mechanical breathing dummy cannot exceed the rate of one permanently occupied bay.

**Sealing without spending guesses.** If enrolment needed server evaluations for every permitted skip pattern, attackers could disguise guesses as enrolments. This design instead uses anonymous identity-based encryption, in which the picture choice *is* the encryption identity. On curve BLS12-381, let each skip class (zero, one or two) have a master secret s, shared 3-of-5, and a public key M = s·P₂. For each skip pattern and tier:

- x = Argon2id(handle, pictures with skip marks, tier), tuned to about 1 s
- Q = H₁(x), using standard hash-to-curve into G₁
- choose random r; publish U = r·P₂ and AEAD-encrypt the vault key under KDF(e(Q, M)ʳ)

There are 1 + 8 + 28 = 37 skip patterns. Two tiers give 74 records of about 160 bytes each, or roughly 12 kB per person. Enrolment uses only public keys, so it yields no guess. A public record cannot be tested offline under the bilinear Diffie–Hellman assumption.

**Recovery.** The phone opens a signed web page, takes the handle and pictures, computes Q, and sends B = b·Q with random b, plus the ticket. Three custodians return sᵢ·B with correctness proofs. The phone combines the shares by Lagrange interpolation, multiplies by b⁻¹ to obtain D = s·Q, and verifies e(D, P₂) = e(Q, M). It downloads one public bucket chosen by hashing handle, tier and skip pattern, then trial-decrypts each record using KDF(e(D, U)). With 100,000 users and 2¹⁴ buckets, a bucket holds about 452 records, or 72 kB. Early deployments fill buckets with indistinguishable dummies.

Wrong pictures and non-enrolment both produce "nothing found". Custodians cannot tell whose vault was tried or whether it opened, so there is no failure count to exploit and no vault can be locked by an attacker. A second picture set can open a plausible decoy vault under duress.

**Vault.** The vault stores passwords, vault-specific software passkeys, authenticator seeds, backup codes and carrier login details. Tier A holds first-hour accounts such as email, benefits and health. Tier B holds money and long-term accounts and needs a separate ticket, so a malicious borrowed phone that captures the pictures still cannot open Tier B without another bay session. The owner's everyday phone keeps only a public key for appending new credentials, so a thief gains nothing readable from it. After recovery, the vault guides the owner to sign out lost devices, replace credentials and enrol new pictures.

**Guessing bounds.** At 60 tickets/day, a fully compromised bay yields 21,900 tickets/year:

| Attack on one known person for one year | Success probability |
|---|---|
| One bay, one-skip records: 21,900 / 2²⁸ | 0.008% |
| One bay, two-skip records: 7,300 / 2²⁴ | 0.044% |
| 300 compromised bays, two-skip records | 13% |

The last case requires saturating every bay for a year, which would be visible in aggregate ticket rates. An honest attacker would need on average 2²³ × 0.5 h, about 4.2 million seated hours.

## Physics & Logical Feasibility
At 60 GHz the wavelength is 5 mm, so 1 mm of chest movement shifts reflected phase by 4πd/λ ≈ 2.5 radians, which is readily measurable. A 5 GHz bandwidth resolves about 3 cm in range. For 4 mm breathing at 0.5 Hz, the maximum phase step at 20 frames/s is about 0.8 radians, below the π limit for unwrapping. Published work supports [radar presence detection through respiration](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8159106/).

Decryption is correct because e(s·Q, r·P₂) = e(Q, s·P₂)ʳ. One evaluation cannot yield two keys under the one-more Diffie–Hellman assumption used for blind BLS signatures. Security assumes that fewer than three custodians collude. Three could guess offline, slowed only by Argon2id: about 194 core-days to exhaust 24 bits for one person.

## Implementation Readiness & Key Constraints
The sensors, secure elements, pairing libraries and passkeys all exist; the integration does not. An estimated roadmap is:
- **Months 0–6:** open protocol specification, formal security proof and web client.
- **Months 6–12:** three prototype bays and adversarial sensor testing.
- **Months 12–24:** about 20 bays in libraries, clinics and transit buildings, with five custodians and an independent audit.
- **Years 2–4:** expansion and native service support.

Advance enrolment is mandatory. It should happen away from an abuser, on a wiped loan tablet if the person's phone may be monitored. SMS-only services remain inaccessible until the number is reissued. The one-hour target requires a free, open bay within about 20 minutes, and a two-skip recovery uses the full hour (20 + 30 + 10). Siting, opening hours and queues therefore matter as much as cryptography.

## Utility & Purpose
The primary beneficiaries are people experiencing homelessness, survivors leaving abusive homes, evacuees, people leaving hospital or custody, and migrants whose belongings are stolen. Someone arriving with nothing borrows a phone, sits alone for ten minutes, selects familiar pictures and reaches email, benefits messages, prescriptions and job contacts. Staff can offer a phone and directions without learning or approving anything. An abusive partner who knows every biographical fact gains no useful advantage, because the pictures are random. A thief holding the old phone cannot read the vault from its append-only key. No participant holds a list of vulnerable people, their faces or their recovery attempts.

## Potential Applications & Impact
The meter is an enabling component for any service that must limit attempts without identifying the person attempting. Examples include anonymous medical-result retrieval, disaster-family message boxes, sealed legal statements, confidential complaint systems and recovery of digital identity wallets. Services could adopt it directly by accepting a vault passkey, avoiding biographical questions and phone codes.

The wider contribution is a different purpose for urban sensing. Instead of collecting information about people, city infrastructure can certify an anonymous scarce resource: attended time in a place. This could encourage standards for sensors that emit only minimal signed facts. If proven, it could also weaken the assumption that safer recovery requires stronger identification, larger biometric databases or permanent phone ownership, benefiting many people beyond the initial users.

## Market/Adoption Feasibility (If Applicable)
Estimated bay electronics cost $300–600, with screening, installation and accessibility work likely to dominate. Existing library study booths or clinic rooms could be retrofitted. A bay at its 60-ticket cap serves roughly 30 people daily at two tickets each, so 20 bays could support about 600 recoveries per day. Custodian computation is minor, and 100,000 users need only about 1.2 GB of recovery records, excluding vault contents. Likely funders are cities, libraries, health systems, domestic-violence programmes and benefits agencies seeking fewer missed appointments and support calls. No website needs to change initially, provided it accepts passkeys, authenticator codes or backup codes. Open designs prevent dependence on one vendor.

## Risk & Counterarguments
Memory is the largest uncertainty: trauma, brain injury or long gaps may defeat even two-skip recovery, so ordinary recovery routes must remain. A coercer who extracts the correct pictures can use a bay; solitude and decoys reduce this danger but do not eliminate it. A malicious borrowed phone can steal Tier A contents during use. Attackers can occupy bays to deny service, so several sites and human queue management are needed. A visible bay may also reveal that someone is seeking help, which favours ordinary shared-use booths. Custodian collusion or legal compulsion requires jurisdictional separation. Accessibility rules must cover blind users, for example through spoken object names over headphones, and people needing a carer present.

## Open Questions & Future Research Directions
Priority studies should measure picture recall after 3, 6 and 12 months among people with unstable housing, using consent and compensation designed with them. Researchers should test false resets during tremor, sleep, wheelchair use and shallow breathing. The best dwell time is unresolved: shorter waits help users but increase attack rates proportionally. Other questions include safe custodian key rotation, post-quantum replacements for pairing-based encryption, and whether carer-accompanied sessions can resist coercion. An optional embodiment could let bays share short-lived body signatures to slow repeat visitors. It is not recommended by default, because it would reintroduce tracking and biometric-data risks.

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis with a new central mechanism. The closest art found is [Little et al.](https://eprint.iacr.org/2024/962.pdf), which hides identifiers but retains a counter, and [US application 20260389990](https://patents.justia.com/patent/20260389990), which concerns evidence of physical presence and breaks in it. [BeaverDam](https://eprint.iacr.org/2026/2794.pdf) may include a counter-free variant and needs full review. New here is the combination of (1) solitary, identity-free dwell as the unit that authorises a blind key extraction, (2) a custodian-clock ceiling that bounds even compromised sensors, and (3) picture-as-identity encryption, so error-tolerant enrolment releases no guesses. Only search excerpts were examined, so this is not a legal novelty opinion.

## References & Prior Art Checks
Recalled, not searched:
- Boneh & Franklin, identity-based encryption (2001)
- Pinkas & Sander, "Securing Passwords Against Dictionary Attacks" (2002)
- Boldyreva, threshold and blind signatures from gap Diffie–Hellman groups (2003)
- Green & Hohenberger, blind identity-based encryption (2007)
- Bonneau & Schechter, "Towards Reliable Storage of 56-bit Secrets in Human Memory" (2014)
- RFC 9380, hashing to elliptic curves

**Prior art searched:**
1. "oblivious PRF PIN secret recovery rate limit guesses bound to physical presence or location kiosk instead of per-account counter, threshold servers, no lockout, no identifier"
   - Used: [Little et al.](https://eprint.iacr.org/2024/962.pdf), [US6829356](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6829356), [SafetyPin](https://arxiv.org/pdf/2010.06712), [BeaverDam](https://eprint.iacr.org/2026/2794.pdf)
2. "patent account recovery or authentication requiring continuous human presence dwell time at kiosk occupancy sensor radar breathing proof of presence limits password guessing attempts"
   - Used: [US20260389990](https://patents.justia.com/patent/20260389990), [radar breathing study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8159106/)
3. "Login.gov lost phone all authentication methods delete account 24 hours wait; Google account recovery no phone homeless locked out how long days"
   - Used: [recovery wait-time guide](https://forpusyazilim.com/en/blog/google-account-recovery-form). No Login.gov result was returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/occupied-seat-metering-of-blind-key-recovery-for-people-who-have-lost-every-device)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-occupied-seat-metering-of-blind-key-recovery-for-people-who-have-lost-every-device)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-occupied-seat-metering-of-blind-key-recovery-for-people-who-have-lost-every-device)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Occupied-Seat-Metering-of-Blind-Key-Recovery-for-People-Who-Have-Lost-Every-Device.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Occupied-Seat-Metering-of-Blind-Key-Recovery-for-People-Who-Have-Lost-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Occupied-Seat-Metering-of-Blind-Key-Recovery-for-People-Who-Have-Los.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/gqc_jSYxxF7EvXflrJfLTtrBuvesSDv9UfBalB7Bw9w)
- [View Implementation Guide on Arweave](https://arweave.net/JNQnBriT5jX5ZsufudqhsyClTWiUDI3m_LHMF6vG2JA)

**Suggested Citation:**
> Unpatentable.org (2026). *Occupied-Seat Metering of Blind Key Recovery for People Who Have Lost Every Device.* Defensive Publication Series.
> https://unpatentable.org/innovation/occupied-seat-metering-of-blind-key-recovery-for-people-who-have-lost-every-device

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Privacy Technologies",
  "published": "2026-12-30",
  "arweave_main_tx": "gqc_jSYxxF7EvXflrJfLTtrBuvesSDv9UfBalB7Bw9w",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "JNQnBriT5jX5ZsufudqhsyClTWiUDI3m_LHMF6vG2JA",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
