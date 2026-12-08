# Security policy

XPENSIC is an end-to-end encrypted app, so we take security reports
seriously and appreciate the time you spend on them.

## Reporting a vulnerability

Please report security problems privately, not in a public issue.

1. **Preferred:** use GitHub's private vulnerability reporting. Go to the
   [Security tab](https://github.com/kismatstudio/xpensic/security) of this
   repository and choose **Report a vulnerability**.
2. **Or email** [hello@kismatstudio.com](mailto:hello@kismatstudio.com) with
   "XPENSIC security" in the subject line.

Helpful things to include:

- what the problem is and what an attacker could do with it
- steps to reproduce, or a proof of concept
- the browser, device and app version (or commit) you tested on

We'll acknowledge your report as soon as we can, keep you updated while we
work on a fix, and credit you when it ships if you'd like us to.

## What's in scope

- the web app at [app.xpensic.com](https://app.xpensic.com) and the code in
  this repository
- anything that lets someone read, change or delete another person's data
- weaknesses in the vault encryption, key wrapping, recovery phrase or
  trusted-device flows (`js/crypto/`)
- authentication and session handling in `server/`

## Out of scope

- reports from automated scanners without a working impact
- missing security headers or best-practice suggestions with no concrete
  attack
- attacks that need physical access to an unlocked device, or a device
  that's already compromised
- denial of service and rate-limit testing against the live service

Please don't access other people's data, and only test against accounts
you own.
