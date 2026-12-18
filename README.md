# n8n

[n8n](https://n8n.io) template for Runway. Workflow automation with a visual
editor and hundreds of integrations.

Single instance. Data is in your own PostgreSQL database. n8n 3.6.8.

## Deploy

WIP

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `postgres_host` | required | PostgreSQL hostname |
| `postgres_port` | `5432` | PostgreSQL port |
| `postgres_database` | required | Database name; n8n creates its tables on first start |
| `postgres_user` | required | Must be allowed to create tables |
| `postgres_password` | required | Stored as a secret |
| `license_key` | empty | Optional n8n license key; empty runs the community edition |

In the deploy UI, pick a Runway Postgres service and all five are filled in.

## Outputs

None.

## Connecting

This one **is** routed. It gets a public HTTPS URL:

```
https://<app>.pqapp.dev
```

Open it and create the owner account. Do this right after deploy: until
then, anyone who finds the URL can claim it.

Webhooks are at `https://<app>.pqapp.dev/webhook/<path>`.

## Notes

- **Do not change `N8N_ENCRYPTION_KEY`.** It encrypts saved credentials.
  A new key makes them all unreadable. Back it up with the volume.
- The volume holds the n8n config, installed community nodes and files
  that workflows store. Everything else is in PostgreSQL.
- Diagnostics and version notifications are off.

## License

n8n is under the
[Sustainable Use License](https://docs.n8n.io/sustainable-use-license/),
which is not an OSI open-source license. This template is maintained by
Runway.
