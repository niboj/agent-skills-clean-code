# Script decision matrix

Add a script only when it improves determinism, repeatability, or validation.

## Add a script when

- the same logic would otherwise be rewritten repeatedly;
- a validation step can be automated reliably;
- a transformation is mechanical and error-prone by hand;
- the output should be structured for downstream use.

## Do not add a script when

- the task is mainly judgment and writing;
- the script would just restate the skill instructions;
- the script would shell out to another model and hide the workflow;
- the script adds setup burden without repeatable value.

## Script requirements

- non-interactive
- explicit arguments
- clear exit codes
- useful stderr messages
- documented dependencies
- deterministic output shape when possible
