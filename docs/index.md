# apx Provider

The apx provider manages apx settings and credential values.

## Schema

- `zone` (String, Required)
- `org` (String, Required)

## Sign-in

- Laptop: run `apx login`.
- GitHub Actions: give the job `permissions: id-token: write`.
- Machine key: set `APX_ACCESS_CLIENT_ID` and `APX_ACCESS_CLIENT_SECRET`.
- Order: machine key, apx workload socket, GitHub, apx CLI.
