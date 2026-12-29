# CIN and LLPIN validation review

- **Source:** [Shared Claude conversation](https://claude.ai/share/5cb5e605-5c11-4ce0-bc34-de5c1c14f384)
- **Shared by:** Sumit Shingne
- **Date:** Dec 25, 9:49 PM

## User

Review my CIN & LLPIN checker implementation for Indian corporate identifiers:
1. Verify my validation rules for 21-character CINs (Listing status U/L, 5-digit NIC industry code, 2-letter state code, 4-digit incorporation year, 3-letter company category like PTC/PLC/OPC, and 6-digit registration number) and 7-character LLPINs (3 letters + 4 digits, e.g., AAA-1234).
2. Point out any edge cases I should handle (lowercase input, whitespace, invalid state codes, or future years).
3. Suggest any clean UI/UX or error-message improvements and generate a concise README.md for the repository.

## Claude

I'll run your validator against some awkward inputs and check the code lists against public references before writing the review and README.

Searched the web, ran a command, and 2 more steps

Your core format rules are sound: the CIN segments and positions are right, and so is the `AAA-1234` LLPIN pattern (7 letters and digits, 8 characters with the hyphen). The main problems are in input handling and one CSS line. I tested the validator function on sample inputs and wrote `README.md` to match the current code.

### 1. Validation rules

- **Type codes:** your 12 codes match commonly published lists, which are mostly private guides rather than an MCA specification. For FLC, one recent guide says public subsidiary of a foreign company and others say financial lease company, so your caveat is worth keeping.
- **Loose but reasonable:** `AAA-0000` and industry code `00000` both pass. I'd add an "unusual, verify" note rather than reject them.
- **Foreign LLPs:** MCA issues a separate FLLPIN, which your code doesn't specifically handle. I couldn't confirm its format, so check that before adding a rule.

### 2. Edge cases

You already handle lowercase, spaces, unknown state codes, future years and duplicates. These still fail:

| Input | What happens now |
| --- | --- |
| CIN and LLPIN separated by a tab (pasted from Excel) | Merged into one, reported as "A CIN has no hyphens" |
| `CIN: L17110…` | Rejected because of the colon |
| "AAA-1234" (curly quotes) | Rejected |
| Invisible soft hyphen (from PDFs or Word) | Rejected, and the offending character can't be seen |
| Truncated CIN such as `L17110MH` | Described as a bad LLPIN |

In `check()`, these changes cover the first four:

```js
line.split(/[,;\t]/).forEach(raw=>{
  const id=raw.replace(/^\s*(CIN|LLPIN)\s*[:#]\s*/i,"")
    .replace(/[\s\u00AD\u200B-\u200D\u2060\uFEFF"'“”‘’]/g,"")
    .replace(/[\u2010-\u2015\u2212]/g,"-").toUpperCase();
```

With tab splitting, a pasted company-name column will show up as invalid rows, so tell users to paste only the number column. For truncated CINs, test `/^[LU]\d/` before the `id.length<=10` branch.

### 3. UI and error messages

- **Button font bug:** `font:600 .95rem inherit` is invalid CSS, so the size and weight are ignored. Use `font:inherit;font-size:.95rem;font-weight:600`.
- **Lost input:** "Try sample inputs" and "Clear" wipe the user's list without warning. Confirm first, or offer Undo.
- **Stale results:** after editing the text box, old results stay visible. Hide them or show "Input changed, check again".
- **Partial decoding:** a CIN with one bad segment shows no details. Highlight that segment in red and still decode the others.
- **Friendlier messages:** say what to do next, for example "Year 2O15 has a letter O. Did you mean 2015?" Suggest the correction, but don't apply it automatically.
- **Export:** a "Download CSV" button would help with long lists.

I haven't edited your HTML; I can apply these fixes if you like.

README
Document · MD
