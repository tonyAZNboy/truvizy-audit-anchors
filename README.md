# Truvizy audit anchors

Public, timestamped anchors for Truvizy's tamper-evident audit chain.

Every night, Truvizy computes a cryptographic root (sha256 fold) of the
previous day's hash-chained audit rows and publishes it here as
`anchors/YYYY-MM-DD.json`. Because this repository's commit history is
public and independently timestamped by GitHub, any later alteration of
the underlying audit data can be detected by recomputing the root and
comparing it to the anchor committed here.

In short: even if Truvizy's own database were compromised, the integrity
of any historical slice of the audit trail can still be proven against
these anchors.

No personal data, no log content, no identifiers ever appear here: each
anchor contains only a date, a hex digest, and row-range metadata.
