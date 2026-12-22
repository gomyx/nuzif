# nuzif

Certificate expiry checker: nuzif inspects TLS endpoints and local PEM files and tells you which ones will stop working soon.

## Usage

```sh
nuzif api.corp.internal:443 mail.corp.internal:587/smtp /etc/ssl/private/ldap.pem
```

```
TARGET                          DAYS  ISSUER            NOTE
api.corp.internal:443             61  Corp Issuing CA 2
mail.corp.internal:587            12  Corp Issuing CA 1  intermediate expires first (9d)
/etc/ssl/private/ldap.pem         -3  self              EXPIRED
```

## Why the whole chain matters

Most home grown scripts read the leaf certificate and stop. An outage is just as complete when an intermediate lapses, and nobody has a calendar reminder for a certificate they never requested. nuzif walks every certificate the server sends, reports the earliest end date in the set, and says which link it came from.

It also notes when the server omits an intermediate altogether. Desktop browsers often paper over that by fetching the missing piece themselves, while `curl`, Java clients and phones fail outright.

## Install

Requires Python 3.9 and the `cryptography` package.

```sh
python3 -m venv .venv && .venv/bin/pip install ./nuzif
```

## Targets

- `host:port` performs an ordinary TLS handshake with SNI set to the host.
- Append `/smtp`, `/imap` or `/postgres` to negotiate STARTTLS first.
- A file path reads every certificate block in the file.
- `@hosts.txt` reads targets from a list, one per line, with `#` comments.
- `host:port=name` sends a different SNI value than the address you dial, which is how you examine one virtual host behind a shared balancer.

## Thresholds

`--warn 30` and `--crit 7` are the defaults. Exit status follows the familiar monitoring convention: 0 fine, 1 warning, 2 critical, 3 unknown. Unknown covers refused connections and handshakes that never complete, and those are kept separate so a firewall change does not masquerade as an expired certificate.

For short lived certificates fixed day counts make little sense. A seven day certificate is always inside a thirty day warning. Use `--warn 33%` to warn when less than a third of the validity period remains.

## Machine output

`--json` prints an array with `target`, `days_left`, `not_after`, `serial`, `subject_alt_names` and `chain_depth`. Feed it to whatever draws your dashboards.

## What nuzif will not tell you

It does not check revocation, cipher strength or protocol versions. A host that passes here can still be badly configured. Verification against your trust store is reported in the NOTE column but never changes the exit code unless you add `--require-trust`, because internal authorities are common and the tool cannot know which ones you meant to rely on.

## Scheduling

Run it once a day from whatever scheduler you have. Twenty concurrent connections is the default, so a few hundred targets finish in well under a minute. Add `--timeout 4` if some of them sit behind a link that drops packets instead of refusing them.
