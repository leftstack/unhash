<div align="center">

![screenshot](https://github.com/leftstack/unhash/blob/main/unhash.png)
# Unified Hash Extractor

</div>

`unhash` is a high-performance CLI utility designed to simplify the extraction of cryptographic hashes from supported file formats. Instead of managing multiple disparate scripts (like `7z2john.py`, `office2hashcat.py`, etc.), `unhash` provides a single command-line tool for the work.

## Key Features

* **Unified Interface**: Access 120+ high-performance extractors through a single tool.
* **Recovery Tool Ready**: Outputs hashes in standard formats (e.g., `$7z$`, `$bitcoin$`, `$krb5pa$`).
* **Broad Support**: Handles archives, wallets, disk images, documents, databases, and password managers.
* **Auto-Detection**: Built-in intelligence to detect file versions and KDF parameters.
* **Built-in Verification**: Test candidate passwords directly with the `--pass` flag where supported.
* **Standalone & Fast**: Written in Rust for maximum performance; no external dependencies (like Python or Perl) are required.

## Supported Formats

`unhash` includes extractors for:

* **Archives**: 7-Zip, AESCrypt, Apple Encrypted Archive (password profile 5), AxCrypt, BorgBackup (1.x), Inno Setup (6.4+), Kopia, RAR (3/5), Restic, Veeam VBK, ZIP, Zed.

* **Wallets**: Atomic Wallet, Bisq, Bitcoin (Core, Android, BIP-38), BitGo, BitShares, Block.io, Blockchain.com, Brave Wallet, Cardano (Daedalus and EMIP-003), Coinomi, Copay / BitPay, Dogechain.info, Electrum, Ethereum, Exodus, Jaxx Liberty, Lace/Nami, MetaMask, Monero, MultiBit, Phantom, Polkadot.js / SubWallet / Talisman, Samourai / Ashigaru, Sollet, Sparrow, Tezos, TronLink.

* **System Security**: AIX, Android ADB Backup, Android FDE, APFS (Apple File System), BestCrypt (Container/JBC), BestCrypt Volume Encryption, BitLocker, CryptoLoop, DiskCryptor, DMG, DPAPI Masterkeys, eCryptfs, EncFS, FileVault 2, FreeBSD GELI, GNOME Keyring, gocryptfs / DroidFS, Google fscrypt, iOS Keybag, iOS Restrictions (iOS 7-12/Screen Time), KDE KWallet, LUKS (v1/v2), macOS (User Passwords/Keychain), OpenBSD softraid, TrueCrypt, VeraCrypt, VirtualBox, VMware, WD Security, Windows Hello PIN, OpenVMS SYSUAF.

* **Identity & Network**: Adobe AEM, Apache Shiro, ArubaOS, Atlassian, Cisco (Type 4/5/7/8/9, including convoluted $14$), Domino Internet/HTTP, Ejabberd, Gitea, Grafana, Htdigest, IKE-Scan (PSK), IBM iSeries (ibmiscanner), Kerberos (Keytabs/ccache/Kirbi/PDML/KDC dumps), LDAP LDIF, Microsoft ConfigMgr Media Variables, MikroTik RouterOS, Mosquitto, mRemoteNG, NetIQ SSPR, OSDP Secure Channel, pfSense/OPNsense, Prosody IM, Radmin Server 3.x, RADIUS, rclone, SecureCRT, SIP, SNMPv3 (PCAP/PCAPng), SSH (including Known Hosts), TeamSpeak 3 server databases, WinSCP, WPA/WPA2 (PCAP/PCAPng), PuTTY Private Key, PeopleSoft PS_TOKEN.

* **Databases**: IBM RACF, MongoDB (SCRAM-SHA-1/256), Oracle (7-10g, 11g, 12c+/APEX), Progress OpenEdge, SAP (CODVN B/F/G/H), SAP SQL Anywhere 17, SQLCipher.

* **Documents & Apps**: 2FAS, Aegis, andOTP, Apple Notes (including Secure Notes), Apple iWork, Bitwarden (including v2026.1.1+ client data, LevelDB, Firefox session data, Server / Vaultwarden exports, and PIN unlock records), Dashlane (legacy & modern Argon2d vaults), ENCsecurity DataVault/SanDisk PrivateAccess, Enpass, Evernote, FileZilla (client & server), iTunes Backup, Android Backup, Joplin, KeePass (v1-v4), LastPass, LibreOffice / OpenOffice, Lotus Notes/Domino IDs, Matrix (Megolm room key exports & Secret Storage), McAfee ePO, Microsoft Account, Mozilla (Firefox/Thunderbird), MS Office (97-2013, Access 2007+), 1Password (including v8), PasswordSafe, PDF, Signal (Android backups & legacy preferences), Standard Notes, Telegram, Threema (ID backups & Safe), STRIP, Wire backups.

* **Encryption**: age, Ansible Vault, bcrypt-encrypted .bfe files, BKS / Uber keystores, Cryptomator, GPG, PGP (Virtual Disk/WDE/SDA), Picocrypt / Picocrypt-NG (v1/v2 headers), Java KeyStore (JKS), Kremlin, OpenSSL, PEM (PKCS#8), PKCS#12 (.pfx/.p12).

## Usage

### Installation

Download the latest pre-compiled binary for your system from the [Releases](https://github.com/leftstack/unhash/releases) page.

### Examples

```bash
# List commands by category
unhash

# List Hashcat categories and browse a category
unhash --help
unhash --help password

# Extract a hash from a KeePass database
unhash keepass MyDatabase.kdbx

# Extract a hash from a Bitcoin wallet.dat
unhash bitcoin wallet.dat

# Extract WPA handshakes/PMKID from a capture file
unhash wpa capture.pcapng
```

For specific options and Hashcat mode information for any command:

```bash
unhash [COMMAND] --help
```

---

*Note: This repository contains binary releases only.*
