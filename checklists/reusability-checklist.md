# Reusability Checklist

Use this checklist before calling an AI workflow reusable.

## Output

- [ ] The final output exists.
- [ ] The output has a file path, URL, screenshot, test result, or approval record.
- [ ] The output can be inspected by someone else.

## Inputs

- [ ] Required inputs are documented.
- [ ] Example inputs are included.
- [ ] Sensitive or private inputs are removed.

## Workflow

- [ ] The successful sequence is written down.
- [ ] The sequence can be followed without the original chat history.
- [ ] Stop conditions are clear.
- [ ] Approval gates are named.

## Templates

- [ ] Reusable input templates are included.
- [ ] Reusable output templates are included.
- [ ] Naming conventions are defined.

## Memory

- [ ] Non-obvious decisions are captured.
- [ ] Failure patterns are captured.
- [ ] Reversal conditions are included.

## Quality

- [ ] QA checks are defined.
- [ ] Risk checks are defined.
- [ ] Proof requirements are defined.

## Ownership

- [ ] A recurring workflow has a clear owner.
- [ ] The owner knows when to stop or escalate.
- [ ] The workflow can survive beyond one session.

## Reuse

- [ ] The package has been tested on a second task or scenario.
- [ ] The package includes at least one real example.
- [ ] The next improvement is documented.
