<div align="center">
  <h1>confidental-doc-sending</h1>
  <p><strong>Confidential Document Sending System with Applied Cryptography</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Course-Data_Security_%26_Integrity-blue?style=flat-square" alt="Course">
    <img src="https://img.shields.io/badge/Group-6-0A66C2?style=flat-square" alt="Group 6">
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+">
    <img src="https://img.shields.io/badge/Status-In_Progress-yellow?style=flat-square" alt="Status">
  </p>

  <p align="center">
    A Python-based cryptographic workflow for encrypting, hashing, signing, and verifying confidential documents, tested against five attack scenarios for the Data Security and Integrity final project at S-1 Sains Data, Universitas Negeri Surabaya (Odd Semester 2026/2027).
  </p>
</div>

## Team Members (Group 6)

| No | Name | Student ID (NIM) |
|---|---|---|
| 1 | Rava Dwi Andika | `25031554039` |
| 2 | Welfee Putri Sukardi | `25031554205` |
| 3 | Tabrizzi Aqlia | `25031554008` |

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

Core Python libraries declared in [requirements.txt](requirements.txt):

- `cryptography` for AES-GCM authenticated encryption and Ed25519 digital signatures
- `hashlib` (Python standard library) for SHA-256 document fingerprinting
- `dilithium-py` for optional post-quantum ML-DSA signature benchmarking
- `pandas` and `jupyter` for tabular output and notebook execution

## System Pipeline

The notebook implements document protection across five stages:

1. **Document Fingerprinting (SHA-256):** Computes a keyless SHA-256 digest for each test file (`.txt`, `.csv`, `.pdf`) to detect content modification.
2. **Authenticated Encryption (AES-GCM):** Encrypts each file using a 256-bit symmetric key and a fresh 12-byte random nonce, binding confidentiality with an authentication tag.
3. **Digital Signatures (Ed25519):** Generates an asymmetric key pair so the sender signs files with a local private key while recipients verify authenticity using only the published `.pem` public key.
4. **Combined Document Package:** Combines encryption and signing into `send_package` and `open_package` routines so a single package guarantees both secrecy and origin verification.
5. **Final Report Delivery (OpenPGP):** Encrypts the final PDF report with the lecturer's OpenPGP public key ([kunci_publik_dosen_KID.asc](kunci_publik_dosen_KID.asc)) and signs it with the group's OpenPGP private key prior to email submission.

## Repository Structure

```text
confidental-doc-sending/
├── .gitattributes                # Enforces LF line endings across Windows and macOS
├── .gitignore                    # Excludes private keys, encrypted outputs, and local environments
├── README.md                     # Project overview, setup instructions, and scenario tracker
├── UAS_KID_Notebook_EN.ipynb     # Main notebook covering Parts A through I
├── kunci_publik_dosen_KID.asc    # Lecturer's OpenPGP public key for final report encryption
└── requirements.txt              # Python dependencies
```

Planned public key artifacts to be added once generated:

- `public_key_Group_6.pem` (Ed25519 public key from Part C)
- `public_key_openpgp_Group_6.asc` (OpenPGP public key exported in Part H)

## Setup and Usage

Requires **Python 3.10+** and **Git 2.29+** (this repository uses Git's SHA-256 object format). You can also upload [UAS_KID_Notebook_EN.ipynb](UAS_KID_Notebook_EN.ipynb) directly to Google Colab.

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

### Running the Notebook

Open [UAS_KID_Notebook_EN.ipynb](UAS_KID_Notebook_EN.ipynb) in VS Code with the Python and Jupyter extensions enabled, or launch Jupyter locally:

```bash
jupyter notebook UAS_KID_Notebook_EN.ipynb
```

Select the `.venv` interpreter as the kernel and execute the cells sequentially from top to bottom.

## Attack Scenarios Tracker

Update the status and observed results after completing Parts B, D, and F in [UAS_KID_Notebook_EN.ipynb](UAS_KID_Notebook_EN.ipynb).

| Code | Attack Scenario | Expected Behavior | Status |
|---|---|---|---|
| 1 | Reading an encrypted file without the key | Ciphertext is unreadable | Pending |
| 2 | Modifying one byte of an encrypted file | AES-GCM decryption fails with `InvalidTag` | Pending |
| 3 | Modifying a signed document | Ed25519 signature verification fails | Pending |
| 4 | Sending a document signed with another key pair | Verification against the group's public key fails | Pending |
| 5 | Modifying a document and recomputing its SHA-256 hash | Hash-only check passes (fooled), while signature verification fails | Pending |

## Security Guidelines

- Never commit `private_key.pem`, OpenPGP secret keys, or key passphrases to Git.
- Verify that [.gitignore](.gitignore) remains intact before staging new files.
- Before encrypting the final report, verify the lecturer's OpenPGP key fingerprint (`9427 8645 31E9 6A90 354F 8C54 1DBE 118E AB88 6731`, `sabrina <sabrinaamelialevi@unesa.ac.id>`).
