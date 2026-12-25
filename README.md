# CIN and LLPIN Checker

A browser-only tool for checking the format of Indian Corporate Identification Numbers (CINs) and Limited Liability Partnership Identification Numbers (LLPINs), with basic segment decoding and bulk validation.

## Features

- Checks 21-character CINs.
- Checks LLPINs in `AAA-1234` format.
- Validates lowercase input by normalizing it automatically.
- Decodes listing status, industry code, state, incorporation year, company type, and registration number.
- Supports comma- and line-separated bulk input.
- Filters results as all, valid, or invalid.
- Copies a tab-separated results table.
- Keeps all entered data in the browser.

## CIN format

A CIN contains 21 characters:

```text
L17110MH1973PLC019786
```

| Segment | Example | Meaning |
| --- | --- | --- |
| Listing status | `L` | `L` for listed or `U` for unlisted |
| Industry code | `17110` | Five-digit NIC industry code |
| State code | `MH` | Two-letter Indian state or territory code |
| Incorporation year | `1973` | Four-digit year |
| Company type | `PLC` | Three-letter company category |
| Registration number | `019786` | Six-digit registration number |

Example CIN: `L17110MH1973PLC019786`

## LLPIN format

An LLPIN uses three letters, a hyphen, and four digits:

```text
AAA-1234
```

Lowercase letters and extra spaces are normalized before validation.

## Run locally

Open `cin-llpin-checker.html` directly in a modern browser.

No build step, package installation, or server is required.

## Using the checker

1. Open `cin-llpin-checker.html`.
2. Paste one CIN or LLPIN per line, or use comma-separated values.
3. Select **Check** or press `Ctrl+Enter`.
4. Use **Valid** or **Invalid** to filter results.
5. Use **Copy results** to copy the table.

You can also select **Try sample inputs** to test valid and invalid formats.

## Limitations

This tool checks format and partially decodes identifiers. It does not verify whether a company or LLP exists, is active, or is correctly registered. Verify results against the [MCA portal](https://www.mca.gov.in/).

The checker currently treats unknown or uncommon values conservatively and does not validate every possible authority-maintained code list.

## Privacy

All validation runs locally in the browser. Input is not submitted to or stored by a backend.
