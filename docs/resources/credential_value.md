# apx_credential_value

Writes one credential's value to apx.

## Schema

- `credential` (String, Required)
- `value` (Map of String, Required, Write-only)
- `value_version` (String, Required)
- `public_fields` (Map of String, Optional)
- `approval_wait` (String, Optional; 30m when unset)
