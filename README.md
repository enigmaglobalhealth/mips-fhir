# Maritime IPS (MIPS) — FHIR package

This repository publishes the FHIR conformance package **`enigmaglobalhealth.fhir.mips`** of
**Enigma Global eHealth** at **https://fhir.enigmaglobalhealth.com**.

MIPS (Maritime International Patient Summary) extends the HL7 International Patient Summary
(IPS 2.0.1) with the context a seafarer's record needs: the ship, its flag state, its position
in time, the medical care available on board and the nearest medical care ashore.

## What is in the package (version 0.2.2)

| Resources | What they add |
| --- | --- |
| 9 `StructureDefinition` extensions on `Location` | vessel type, flag state, vessel status, position time, persons on board, medical care on board, medical stores category, nearest medical care, communication method |
| `CodeSystem` + `ValueSet` `mips-vessel-status` | at sea, at anchor, in port |
| `CodeSystem` `mips-document-type` (since 0.2.2) | the MIPS document types without a LOINC code of their own: `visit-on-board` (maritime visit on board report), used next to LOINC 34109-9 "Note" |
| `NamingSystem` `imo-ship-number` | the IMO ship identification number as an identifier system |

Licence: **CC BY 4.0** — use, share and adapt the definitions, also commercially, with credit to
Enigma Global eHealth. The licence covers these definitions only, not the MIPS app, the demo,
the clinical rules, the name or the logo.

## Using the package

```
java -jar validator_cli.jar document.json -version 4.0.1 \
  -ig hl7.fhir.uv.ips#2.0.1 -ig https://fhir.enigmaglobalhealth.com/package.tgz
```

* For a **MIPS patient summary** add `-profile http://hl7.org/fhir/uv/ips/StructureDefinition/Bundle-uv-ips`.
* For a **MIPS visit report** leave `-profile` out: it is a FHIR document, not an IPS.

HTTPS is required — the HL7 validator refuses to fetch a package over plain http.

## Status

Version 0.2.2, published 02-12-2026 (0.2.1 of 01-12-2026 stays available at `/0.2.1/package.tgz`), for the HL7 FHIR Connectathon of January 2027
(International Patient Summary track). This is a draft for testing, not a normative standard.

Enigma Global eHealth — https://www.enigmaglobalhealth.com
