---
title: "Upgrading SSH keys"
date: "2026-12-23T08:38:09Z"
tags: ["security", "ssh"]
featureAlt:
  "Two metal keys from Viipuri County Prison, tied together with off-white string. Each
  has a round, hollow shaft with a ring at the end; the longer key's shaft is shaped in
  the middle."
---

[There's](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
[a](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)
[lot](https://words.filippo.io/nsa-advisory/)
[going](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
[on](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
[in](https://letsencrypt.org/2026/12/03/crypto-algorithms)
[cryptography](https://blog.cloudflare.com/project-quantum-leap)
[right](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)
[now](https://unmitigatedrisk.com/2026/12/why-your-ca-is-about-to-have-a-busy-december/),
and we should start moving to post-quantum algorithms and making keys stronger.

Post-quantum isn't quite ready, but I expect we'll need to get into the habit of
rotating keys. So let's get started with stronger keys!

## Terminology

- [RSA](https://en.wikipedia.org/wiki/RSA_cryptosystem): the Rivest–Shamir–Adleman
  cryptosystem, one of the oldest public-key cryptosystems.
  - RSA-4096: a 4,096-bit RSA key. Much bigger and slower than elliptic-curve keys.
    Recommended fallback when P-384 isn't supported.
- [EdDSA](https://en.wikipedia.org/wiki/EdDSA): Edwards-curve Digital Signature
  Algorithm, based on twisted Edwards curves, designed to be faster than existing
  digital signature schemes without sacrificing security.
  - [Ed25519](https://en.wikipedia.org/wiki/EdDSA#Ed25519): signature scheme using
    SHA-512 and an elliptic curve related to Curve25519. Much faster than RSA.
    Previously recommended as the fastest and most secure option.
- [ECDSA](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm):
  Elliptic Curve Digital Signature Algorithm, uses elliptic-curve cryptography.
  - [P-256](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm#Curves):
    a 256-bit curve, being phased out.
  - [P-384](https://en.wikipedia.org/wiki/P-384): a 384-bit curve, more secure than
    P-256. Smaller and faster than RSA-4096. Recommended today.

Roughly: prefer P-384, fall back to RSA-4096 if your tools don't yet support it, and
avoid P-256 and Ed25519.

## Find your keys

Here's how I upgraded my SSH key.

First find what keys need upgrading:

- Seth Larson:
  [How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys)
  on your machine.
- Jamie Tanna:
  [Finding usages of SSH and GPG keys, and their algorithms, on GitHub](https://www.jvt.me/posts/2026/12/10/github-keys/)
  and [on GitLab](https://www.jvt.me/posts/2026/12/10/gitlab-keys/).

Seth's commands:

```console
$ ssh-add -L | grep -E '^[^ ]*(nistp256|25519)' | grep -vE '^[^ ]*ml-?dsa'
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGTTCyZejfWSW277j177F09VOt8dctuFRpDnsLe+7Ifw

$ gpg -k --keyid-format long | grep -E '^(pub|sub|sec|ssb)[#>]? +[^/ ]*(25519|256)' | grep -viE 'ky[0-9]|dil[0-9]|ml-?kem|ml-?dsa'
[no output]

$ ssh -Q key | grep -i mldsa
[no output]
```

This shows I have an Ed25519 SSH key that needs upgrading, no GPG keys that need
upgrading, and I can't create quantum-safe SSH keys yet.

## Create new key

Both Seth and
[GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
(as of
[9th December 2026](https://github.com/github/docs/commit/fc210608563fa9aa1a5a0d46d64148116291baf9#diff-78f7a8d1b7682e487c4ba53816c7dda1935628f62d8d8326030ccf62525e83e4))
recommend ECDSA with the P-384 curve as first choice, or if not supported by your
system, then RSA-4096 as a fallback.

I first tried to switch to P-384, which GitHub supports. But, just like Seth found
Bitwarden doesn't yet support it, I discovered neither does
[1Password](https://www.1password.dev/ssh/manage-keys#if-you-see-a-message-that-your-ssh-key-isnt-supported):

> Unsupported SSH Key
>
> The key you chose was not a supported SSH key: unsupported key type:
> ecdsa-sha2-nistp384.

Today,
[1Password supports](https://www.1password.dev/ssh/manage-keys#supported-ssh-key-types)
Ed25519 and RSA (2048, 3072, and 4096-bit). They have
[post-quantum plans for Q1 2027](https://1password.com/blog/what-nsas-post-quantum-guidance-means-for-1password-customers).

Instead, I went for RSA-4096.

You can generate a key directly with
[1Password](https://www.1password.dev/ssh/manage-keys#generate-an-ssh-key) or via the
command line. `-C` takes a comment to help you distinguish the key from others, you can
put anything in there:

```console
$ ssh-keygen -t rsa -b 4096 -C "hugovk-rsa4096"
Generating public/private rsa key pair.
Enter file in which to save the key (~/.ssh/id_rsa):
Enter passphrase for "~/.ssh/id_rsa" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in ~/.ssh/id_rsa
Your public key has been saved in ~/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:60m5suYuz4wqVhYaks3p5n4gJ/1LbbzkFTDCEGCa9iY hugovk-rsa4096
The key's randomart image is:
+---[RSA 4096]----+
|.oo.             |
|o. o             |
|o= .o o          |
|+.=. . o         |
|.Eoo.   S        |
|o.Oo o   +       |
| *oo. = =        |
|....+Bo= o       |
|.ooooBXo+        |
+----[SHA256]-----+
```

I store my private SSH key in
[1Password](https://www.1password.dev/ssh/manage-keys#import-an-ssh-key) and not on
disk. Import the new key:

- 1Password > File > New Item > SSH Key

Add to [GitHub](https://github.com/settings/ssh/new):

- Key type: Authentication Key
- Paste in contents of public key `id_rsa.pub`
- Click "Add SSH key"

Verify:

```console
$ ssh -T -o IdentitiesOnly=yes -i ~/.ssh/id_rsa.pub git@github.com
Hi hugovk! You've successfully authenticated, but GitHub does not provide shell access.
```

Now that it works, delete the private key from disk:

```sh
rm ~/.ssh/id_rsa
```

If you use the old key for PSF infra, rotate:
[python/psf-salt#683](https://github.com/python/psf-salt/pull/683).

## Remove the old key

If you're keeping the old key around for a while, before removing it from GitHub, add
this to `~/.ssh/config` so it only uses the new one:

```
Host github.com
  IdentityFile ~/.ssh/id_rsa.pub
  IdentitiesOnly yes
```

Then do some Git stuff to check it works, and finally delete the old key from
[github.com/settings/ssh](https://github.com/settings/ssh).

---

<small>Header photo:
[Keys](https://suomenkansallismuseo.finna.fi/Record/museovirasto.223B0A06-29D5-4A82-9991-6C1E627244DE)
to Viipuri County Prison, in use until 1944 at the latest, from the Prison Museum
collection of the National Museum of Finland. Photo by Anni Minkkinen
(<a target="_blank" rel="noopener noreferrer" href="https://creativecommons.org/licenses/by/4.0/">CC
BY 4.0</a>).</small>
