# Confidential Document Sending System (UAS KID)

Final project for **Data Security and Integrity (Keamanan dan Integritas Data)**, Odd Semester 2026/2027, S-1 Sains Data, Universitas Negeri Surabaya.

This repository implements a small cryptographic workflow for sending confidential documents securely and testing it against five attack scenarios.

## Group Information

- **Group:** `Group_X` *(update with your group number)*
- **Members:**
  1. *(Name — NIM)*
  2. *(Name — NIM)*
  3. *(Name — NIM)*

## Cryptographic Primitives

| Primitive | Key Type | Security Property | Role |
|---|---|---|---|
| **AES-GCM** | Symmetric | Confidentiality & integrity | Encrypts document content |
| **SHA-256** | Keyless | Integrity | Generates document fingerprints |
| **Ed25519** | Asymmetric | Authentication & non-repudiation | Signs and verifies documents in the notebook |
| **OpenPGP** | Asymmetric + symmetric | Confidentiality & authentication | Encrypts and signs the final PDF report sent to the lecturer |

## Repository Contents

- `UAS_KID_Notebook_EN.ipynb` — Main Jupyter notebook containing Parts A–I (hashing, encryption, signing, verifier, document package, attack scenarios, and optional challenges).
- `kunci_publik_dosen_KID.asc` — Lecturer's OpenPGP public key for encrypting the final report.
- `PANDUAN_KELOMPOK_UAS_KID.md` — Internal step-by-step workflow guide for team members (Windows & macOS).
- `requirements.txt` — Python dependencies.
- `.gitignore` — Excludes `private_key.pem`, `*.enc`, `*.pkg`, and other sensitive or temporary files.
- `public_key_Group_X.pem` — *(To be added after Part C)* Group Ed25519 public key.
- `public_key_openpgp_Group_X.asc` — *(To be added after Part H)* Group OpenPGP public key.

> **Security note:** Never commit `private_key.pem`, OpenPGP secret keys, or key passphrases to this repository.

## Setup (Windows & macOS)

Requires **Python 3.10+**. You can also run the notebook directly in Google Colab.

### Windows (PowerShell)

```powershell
git clone https://github.com/rava-andika/confidental-doc-sending.git
cd confidental-doc-sending
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### macOS (Terminal)

```bash
git clone https://github.com/rava-andika/confidental-doc-sending.git
cd confidental-doc-sending
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Open `UAS_KID_Notebook_EN.ipynb` in VS Code or run `jupyter notebook` and select the `.venv` Python kernel.

## Attack Scenarios Summary

*(Update this table after completing Part F in the notebook.)*

| Code | Attack Scenario | Expected Outcome | Status |
|---|---|---|---|
| 1 | Reading an encrypted file without the key | Content is unreadable | Pending |
| 2 | Changing one byte of an encrypted file | Decryption fails (`InvalidTag`), tampering detected | Pending |
| 3 | Changing a signed document | Signature verification fails | Pending |
| 4 | Sending a document on behalf of another group | Verification with the real group's public key fails | Pending |
| 5 | Changing a document and recomputing its hash | Hash-only check is fooled; signature verification still detects tampering | Pending |
