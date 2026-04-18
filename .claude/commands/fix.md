# /project:fix

Invoke skill `13-fix` (known bug) or `14-fix-hard` (complex bug).

## Routing
- Bug with clear root cause → `13-fix`
- Complex/mysterious bug → `12-bugfinder-hard` → `14-fix-hard`
- Runtime error with traceback → `15-debug`

## Process
Read the appropriate skill file. After fix, run `/project:test`.

## Input
Bug description or error: $ARGUMENTS
