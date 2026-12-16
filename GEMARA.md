# Using the Compliance Relay with Gemara

[Gemara](https://gemara.openssf.org/) is OpenSSF's GRC Engineering Model for Automated Risk Assessment. Its Layer 3 Policy has an `implementation-plan` with an evaluation timeline and an enforcement timeline. The Compliance Relay checks whether those dates can be reached from where the work stands today.

The calculator's **Export to Gemara** panel turns any scenario into that `implementation-plan`:

- `enforcement-timeline.start` is the regulatory deadline.
- `evaluation-timeline` runs from the start of evidence preparation to the deadline.
- The `notes` carry the Relay's results: the verdict, the real engineering deadline, the latest start for the first handoff, the handoffs and the ask.

The dates stay what the regulation says. The notes say what the calendar says about reaching them.

## Machine-readable results

Gemara's schema is closed: a field it does not define fails validation. So the YAML keeps the Relay's results in `notes`, where people can read them but tools cannot.

**Download results as JSON** saves the same results as values a tool can read: the dates, the latest start, the weeks short or spare, whether the work fits, each handoff, what each decision buys and the ask. [`gemara/relay-results.schema.json`](gemara/relay-results.schema.json) describes the file, and its `evaluation-start` and `deadline` match the YAML's timelines. [`gemara/example-results.json`](gemara/example-results.json) is the worked example.

Whether Gemara should hold some of these values itself, for example a latest start on the implementation plan, is an open question for the Gemara community.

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

## Staying compatible

The Gemara team has nothing to maintain. A [weekly check](.github/workflows/gemara-compat.yml) in this repository validates the example export against Gemara's latest main branch, using the CUE version Gemara asks for. If a Gemara change breaks the export, the check fails here and the fix happens in the Relay.

## Limits

- Gemara marks its Layer 3 schema as experimental, so field names may change.
- The YAML covers the `implementation-plan` only. Paste it into a full Policy document with your own metadata, contacts, scope, imports and adherence.
- How the Relay's results map onto the evaluation and enforcement timelines is a proposal for discussion with the Gemara community, not an agreed convention.
