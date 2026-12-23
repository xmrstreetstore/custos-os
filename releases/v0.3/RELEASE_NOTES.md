# Custos OS v0.3 (beta)

A SeedSigner build for the Raspberry Pi Zero v1.3 that loads and saves seeds on
SeedKeeper smartcards, by contact (SEC1210 HAT) or NFC (PN532). This release brings in
the security fixes of SeedSigner 0.8.8 and fixes a correct PIN being refused.

> [!IMPORTANT]
> **Please update before you sign your next transaction.** SeedSigner 0.8.8 closes several
> ways a malicious or hacked wallet app could mislead you about what you are signing.
> These also affect Custos OS v0.1 and v0.2.

## Download and verify

Checking the download takes about five minutes. It proves the image is exactly the one
we built and signed, and that nobody swapped it on the way to you. This device will
hold your seed, so please don't skip it.

### Step 1. Install GPG (only once)

- **Windows:** install [Gpg4win](https://gpg4win.org) with the default options.
- **macOS:** install [GPG Suite](https://gpgtools.org), or run `brew install gnupg`.
- **Linux:** GPG is usually installed already. If not: `sudo apt install gnupg`.

### Step 2. Download the files

Scroll down to **Assets** on this page and download these into the same folder,
for example your Downloads folder:

| File | What it is |
|---|---|
| `custos.v0.3.img` (50 MB) | The image you will flash |
| `custos-v0.3-manifest.txt` | The image's fingerprint (checksum) |
| `custos-v0.3-manifest.txt.asc` | Our signature on that checksum |
| `custos-v0.3-manifest.txt.sig` | The same signature in binary form. You need only one of the two. |
| `xmrstreetstore-pubkey.asc` | Our public key. Step 4 can also fetch it for you; Sparrow needs the file. |

### Step 3. Open a terminal in that folder

- **Windows:** open **PowerShell** and type `cd $HOME\Downloads`
- **macOS / Linux:** open **Terminal** and type `cd ~/Downloads`

### Step 4. Import our signing key

Type this (the same on every system):

```
gpg --keyserver hkps://keys.openpgp.org --recv-keys E8C0F756E61138137DFF39BEF1FD97FD5D2AAA2C
```

If you downloaded `xmrstreetstore-pubkey.asc`, you can type `gpg --import xmrstreetstore-pubkey.asc` instead.
Either way it should say `public key "xmrstreetstore <info@xmrstreet.store>" imported`.
The same key is also published at [github.com/xmrstreetstore.gpg](https://github.com/xmrstreetstore.gpg),
[custos-os.com](https://custos-os.com/xmrstreetstore.asc), keyserver.ubuntu.com and
[in the repo](https://github.com/xmrstreetstore/custos-os/blob/master/keys/xmrstreetstore.asc),
so you can compare its fingerprint across sources.

### Step 5. Check the signature

```
gpg --verify custos-v0.3-manifest.txt.asc custos-v0.3-manifest.txt
```

If you downloaded `custos-v0.3-manifest.txt.sig` instead, type `gpg --verify custos-v0.3-manifest.txt.sig custos-v0.3-manifest.txt`.

You must see **both** of these lines:

```
Good signature from "xmrstreetstore <info@xmrstreet.store>"
Primary key fingerprint: E8C0 F756 E611 3813 7DFF  39BE F1FD 97FD 5D2A AA2C
```

A warning that the key "is not certified with a trusted signature" is normal. It only
means you have not signed our key yourself.

> [!CAUTION]
> **Stop** if it says `BAD signature`, or if the fingerprint is different. Do not use the image.

### Step 6. Check the image

- **Linux:** `sha256sum -c custos-v0.3-manifest.txt` must print `custos.v0.3.img: OK`
- **macOS:** `shasum -a 256 -c custos-v0.3-manifest.txt` must print `custos.v0.3.img: OK`
- **Windows (PowerShell):** this must print `True`:
  ```
  (Get-FileHash custos.v0.3.img).Hash -eq (Get-Content custos-v0.3-manifest.txt).Split(' ')[0]
  ```

> [!CAUTION]
> **Stop** if you get anything else. Delete the files and download them again.

For reference, the image's SHA256 is
`cac33a77e3d5205086197ae2b68f42c37a6f80f17d8c443f2638cbbd8b32add3`.

### Or: check it with Sparrow

If you use [Sparrow Wallet](https://sparrowwallet.com), it can do steps 4 to 6 for you.

1. Download `custos.v0.3.img`, `custos-v0.3-manifest.txt`, `custos-v0.3-manifest.txt.asc` and `xmrstreetstore-pubkey.asc`
   into the same folder.
2. In Sparrow, open **Tools › Verify Download**.
3. Next to **Signature**, click **Browse** and pick `custos-v0.3-manifest.txt.asc`. Sparrow fills in
   the Manifest and Release File by itself.
4. Next to **Public Key**, click **Browse** and pick `xmrstreetstore-pubkey.asc`.
5. Sparrow must report a good signature from `xmrstreetstore <info@xmrstreet.store>`
   and that the release file matched the manifest hash. If it doesn't, stop.

### Step 7. Flash the microSD card

1. Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (or
   [balenaEtcher](https://etcher.balena.io)).
2. In Raspberry Pi Imager, choose **Choose OS → Use custom** and pick `custos.v0.3.img`.
3. Choose your microSD card and write it. If it asks to apply OS customisation
   settings, choose **No**.
4. Put the card in the Raspberry Pi Zero v1.3 and power it on.

## Built from

| Repo | Tag | Commit |
|---|---|---|
| custos-seedsigner | `v0.3` | `fbe164ac` |
| custos-seedsigner-os | `v0.3` | `76ac5d9` |

The image's `version.json` reports `fbe164a`. Verifiers passed on this build:
all seven (`verify`, `verify-img`, `verify-app`, `verify-imports`,
`verify-crypto`, `verify-reader`, `verify-seed-layout`). The image was also tested
on a real device.

## What changed since v0.2

### Custos fix

- **A correct PIN is no longer refused.** Sometimes a correct PIN showed
  "Incorrect PIN" with 5/5 tries left, until you removed the card. Two parts of the
  software were setting up the card at the same time, so the card rejected the
  command before it even checked the PIN. They now take turns. If the secure session
  is still lost, Custos opens it again and resends the PIN once, which costs no try.
  Other card errors are no longer reported as a wrong PIN.

### Now based on SeedSigner 0.8.8

The app and the OS moved up to SeedSigner 0.8.8. The number in brackets is the
SeedSigner pull request.

**Transaction signing: security**
- Change is only shown as yours if it really pays your seed. False ownership claims and
  decoy keys are refused (#1013, #1032, #1044).
- Change sent to a derivation path your wallet does not use is refused, and change far
  past your inputs' addresses gets a warning (#1073).
- A multisig descriptor must match the transaction's inputs before it can verify
  change, so a forged one can't vouch for an attacker (#1087).
- Multisig change that has not been verified is titled "Unverified Change", and
  skipping the check asks you to confirm (#1088).
- Input amounts are verified, so a transaction can't hide its real fee (#995).
- Input scripts and ownership claims are checked against what the inputs commit to
  (#1047, #1060).
- Transactions that spend more than their inputs are refused (#1041).
- Every OP_RETURN output is shown, with the sats it burns. Short payloads no longer
  lose their first byte (#1042, #1043).

**Also new**
- A warning when the fee is more than 25% of the amount you send (#722).
- Nested segwit change that leaves out its redeem script, as BlueWallet does, now shows
  as your change (#1046).
- Transactions with many inputs load about twice as fast (#1002).
- Making a seed with the camera now needs 50 different, non-blank preview frames, and
  holding a button down can't skip steps (#990, #991).
- An unfinished Sign Message no longer affects the next one (#1102).
- The checksum on animated UR QR codes is checked again (#969).
- Swahili is new. Greek, Hungarian, Norwegian, Slovenian and Ukrainian are now offered
  as beta languages (#1065, #1066).

**OS and build**
- Only the compiled libsecp256k1 is shipped. The slower pure-Python fallback is gone,
  and the build checks this.
- More build dependencies are pinned and checked by hash.

> [!NOTE]
> **Multisig:** only wallets with sorted keys (`sortedmulti`, the usual kind) are
> supported. A `multi()` descriptor is now refused. Always verify change with the
> descriptor you saved when you made the wallet.

Full details: [SeedSigner 0.8.8 release notes](https://github.com/SeedSigner/seedsigner/releases/tag/0.8.8)
and [security advisories](https://github.com/SeedSigner/seedsigner/tree/dev/docs/security_advisories/0.8.8).

## Updating from v0.1 or v0.2

Flash the new image to your microSD card (step 7). Flashing erases the card, including
settings saved on it, so set those again afterwards. The seeds on your SeedKeeper card
are not touched.

## Known limitations

- **Beta.** Keep a second backup of any seed you store on a card.
- Only the pi0 image is built and tested.
- Camera dice scanning stays out. Manual dice entry (stock SeedSigner) is unchanged.
- Based on SeedSigner `0.8.8` (2026-12-06) and SeedSigner OS `main` at `e53b517`
  (2026-12-06).

## Licences

The image contains the SeedKeeper applet (AGPL-3.0, Satochip), unmodified. Its
corresponding source is the
[`v0.2-0.1` tag of Toporin/Seedkeeper-Applet](https://github.com/Toporin/Seedkeeper-Applet/tree/v0.2-0.1).
Custos and SeedSigner code is MIT; other packages keep their own licences.

---

<sub>Co-made by Claude Code.</sub>
