# Using the Compliance Relay with Gemara

[Gemara](https://gemara.openssf.org/) is OpenSSF's GRC Engineering Model for Automated Risk Assessment. Its Layer 3 Policy has an `implementation-plan` with an evaluation timeline and an enforcement timeline. The Compliance Relay checks whether those dates can be reached from where the work stands today.

The calculator's **Export to Gemara** panel turns any scenario into that `implementation-plan`:

- `enforcement-timeline.start` is the regulatory deadline.
- `evaluation-timeline` runs from the start of evidence preparation to the deadline.
- The `notes` carry the Relay's results: the verdict, the real engineering deadline, the latest start for the first handoff, the handoffs and the ask.

The dates stay what the regulation says. The notes say what the calendar says about reaching them.

## Example

[`gemara/example-implementation-plan.yaml`](gemara/example-implementation-plan.yaml) is the export of the guide's worked example (sample numbers, not data from any organization). The policy's dates look fine, but the notes show the work is 3.7 weeks short, and that running the handoffs in parallel makes it fit.

## Validating an export

The export validates against `#ImplementationPlan` in Gemara's [`policy.cue`](https://github.com/ossf/gemara/blob/main/policy.cue). To check one yourself, with [CUE](https://cuelang.org/) v0.15.1:

```sh
git clone https://github.com/ossf/gemara.git
cp /path/to/compliance-relay/gemara/relay_fragment.cue gemara/
cd gemara
cue vet -c -d '#RelayFragment' . /path/to/compliance-relay-gemara-plan.yaml
```

No output means the file is valid. The export was tested against Gemara's main branch (v0.17.0-dev9) on 15 December 2026.

## Limits

- Gemara marks its Layer 3 schema as experimental, so field names may change.
- The export covers the `implementation-plan` only. Paste it into a full Policy document with your own metadata, contacts, scope, imports and adherence.
- How the Relay's results map onto the evaluation and enforcement timelines is a proposal for discussion with the Gemara community, not an agreed convention.
