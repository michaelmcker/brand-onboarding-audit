# Brand Onboarding Audit

Reconcile supplied materials and accessible platform evidence before agents begin producing brand work.

![Brand Onboarding Audit system diagram](docs/system-diagram.svg)

## What it is

A verification-first onboarding process that distinguishes confirmed facts, unavailable sources, and unresolved gaps. It is intentionally provider-neutral: the operating contract remains useful whether the work is performed by a person, a script, or an AI agent.

## How it works

1. **Access map.** Establish the required evidence, scope, and owner before work begins.
2. **Source collection.** Produce a named intermediate artifact that can be inspected independently.
3. **Gap detection.** Apply the system-specific method while preserving source provenance.
4. **Reconciliation.** Run the blocking review criteria and record exceptions explicitly.
5. **Approval.** Release the result with enough evidence to verify what happened.

The detailed contract is in [docs/operating-contract.md](docs/operating-contract.md).

## Where it is useful

Designed for agencies and internal teams onboarding new accounts. It is especially useful when work repeats, crosses tools or people, produces externally visible artifacts, or needs an audit trail.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-ACCOUNT/brand-onboarding-audit.git
cd brand-onboarding-audit
```

To install the included agent skill in a project, copy the skill directory into your agent's project-level skills folder:

```bash
mkdir -p .agents/skills/brand-onboarding-audit
cp -R skill/. .agents/skills/brand-onboarding-audit/
```

The documentation can also be used without an agent runtime. Start with the operating contract and adapt its inputs, outputs, and gates to your workflow manager.

## Example

The [fictional example](examples/example-workflow.md) demonstrates the process using an invented organization and synthetic observations. It contains no production analytics or customer information.

## Repository structure

```text
docs/operating-contract.md  Portable process and quality gates
docs/system-diagram.svg     Accessible workflow diagram
examples/                   Fictional, synthetic walkthrough
skill/SKILL.md              Model-agnostic agent instructions
SECURITY.md                 Public-data and disclosure policy
```

## Design principles

- Evidence before interpretation.
- Explicit inputs and inspectable outputs.
- Blocking gates for externally visible actions.
- Missing data is reported as missing, never invented.
- Examples remain fictional and contain no credentials or production results.

## Security and privacy

Do not commit credentials, environment files, customer names, private URLs, analytics exports, commerce results, or proprietary source material. See [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
