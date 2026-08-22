# hm8x2.xyz — Tesla Fleet API Domain Verification

> **⚠️ 重要：此 repo 請保持 Public（勿設為 Private）**

This repository exists purely to serve **GitHub Pages** at the custom domain **`https://hm8x2.xyz/`** for **[Tesla Fleet API](https://developer.tesla.com/fleet-api) domain verification**.

## Purpose

It hosts the Tesla-required verification file:

- `.well-known/appspecific/com.tesla.3p.public-key.pem` — the **public key** that proves ownership of this domain to Tesla, so the Hermes Agent can access the Tesla Fleet API.

## Why it must stay **public**

1. **Tesla must be able to fetch the `.well-known` path over the public internet** to validate domain ownership. If this repo is set to **private**, GitHub Pages stops serving it publicly and **verification breaks** → Tesla API access fails.
2. On a **free GitHub account**, private repositories **cannot** serve GitHub Pages publicly at all.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Minimal landing page (verification notice) |
| `CNAME` | `hm8x2.xyz` — the custom domain |
| `.nojekyll` | Serve `/.well-known/` as-is (disable Jekyll processing) |
| `.well-known/appspecific/com.tesla.3p.public-key.pem` | Tesla Fleet API **public key** (public by design) |

> **Note:** Only the **public key** is stored here. The matching **private key** is **never** committed to this repository — keep it in a secrets store (e.g. environment variables / credential manager) only.

## Rebuild

If the public key needs rotating (Tesla requires an ECDSA P-256 key), replace the PEM file and commit. Verify at `https://hm8x2.xyz/.well-known/appspecific/com.tesla.3p.public-key.pem`.
