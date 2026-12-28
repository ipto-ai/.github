# Cross-project delivery walkthrough (phone export → independent verification)

This worked example shows a synthetic DMT Mobile sample CSV treated as a phone export, then verified independently with `dmt-cli`. It includes a changed-file control (one-byte edit) to show how a tampered delivery fails.

**Status:** worked example using public/synthetic material only. No real personal data, QR codes, LAN addresses, or private session links.

## Primary sources (reviewed 2026-12-27)

| Source | Version / review |
|---|---|
| [DMT Mobile README](https://github.com/ipto-ai/dmt-mobile/blob/main/README.md) (sample CSV flow: "Try a sample CSV", "Save a copy", "Draft an offer", "Verify delivery") | `ipto-ai/dmt-mobile` `main` README, reviewed 2026-12-27 |
| [dmt-cli release](https://github.com/ipto-ai/dmt-cli/releases/tag/v0.1.0-alpha.1) / README (standalone verification, exit codes, sample fixtures) | `dmt-cli` v0.1.0-alpha.1 (published 2026-12-26 UTC) |
| Sample fixture used as the exported file (`observations.csv`) and offer (`observations-offer.json`) | `dmt-cli` v0.1.0-alpha.1 release archive (`dmt-cli-0.1.0-alpha.1-linux-arm64.tar.gz`, SHA256 verified against `SHA256SUMS`) |

## Scenario

1. **Phone export (DMT Mobile).** On DMT Mobile, select **Try a sample CSV**, then **Save a copy**. The saved file is the synthetic `observations.csv` (4 records, 3 columns, one duplicate row, one missing cell; expected score 89/100 per DMT Mobile README). Optionally draft an offer on the phone; in this example we use the matching synthetic offer fixture (`observations-offer.json`) that carries the file hash/statistics.
2. **Independent verification (dmt-cli).** On another machine, verify the saved CSV against the offer with `dmt-cli` (no phone session or desktop required).
3. **Changed-file control.** Flip one byte in a copy of the CSV and verify again. The verifier must reject it.

## Reproducible check

Commands run on Linux (aarch64) with `dmt-cli 0.1.0-alpha.1` from the release's bundled `examples/` directory:

```sh
cd examples/

# 1) Independent verification of the exported sample (expected: match)
dmt-cli verify observations-offer.json observations.csv
echo "exit:$?"

# 2) Renamed copy control (filename is not the proof; content is)
cp observations.csv renamed-export.csv
dmt-cli verify observations-offer.json renamed-export.csv
echo "exit:$?"

# 3) Changed-file control (flip one byte, then verify)
python3 -c "b=bytearray(open('observations.csv','rb').read()); b[0]^=1; open('changed.csv','wb').write(b)"
dmt-cli verify observations-offer.json changed.csv; echo "exit:$?"
```

Expected result (observed 2026-12-27):

```text
$ dmt-cli verify observations-offer.json observations.csv
{"matches":true,"reason":"match"}
exit:0

$ dmt-cli verify observations-offer.json renamed-export.csv
{"matches":true,"reason":"match"}
exit:0

$ dmt-cli verify observations-offer.json changed.csv
{"matches":false,"reason":"fingerprint"}
exit:1
```

The changed-file control differs by exactly 1 byte (offset 0: `0x73` `s` -> `0x72` `r`, same size), so the fingerprint mismatch is attributable to content change, not metadata.

## Limitation

This proves **byte/statistics delivery integrity** for a synthetic file: the verifier can confirm the received bytes match the offered fingerprint (and detect a one-byte change). It does **not** prove seller identity, consent, payment, rights to use the data, or model/training quality. A real phone-to-desktop transfer would also depend on device/network conditions and human approval steps not exercised by this local fixture check.

## Credit

Credit: anonymous contributor (AI-assisted; no personal details). Role: documentation/example contributor.
