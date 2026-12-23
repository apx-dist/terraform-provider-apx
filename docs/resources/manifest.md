# apx_manifest

Applies one apx manifest.

## Schema

- `manifest` (Dynamic, Required)
- `allow_remove` (Number, Optional)
- `approval_wait` (String, Optional; 30m when unset)
- `credentials` (Map of String, Computed): opaque references; pass them to `apx_credential_value.credential` as they are.
- `changes` (List of String, Computed): display text only.
- `plan_hash` (String, Computed): opaque.
- `org` (String, Computed)
- `zone` (String, Computed)
