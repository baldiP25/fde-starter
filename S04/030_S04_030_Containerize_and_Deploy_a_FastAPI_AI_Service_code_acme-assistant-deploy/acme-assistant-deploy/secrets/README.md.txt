# secrets/ (git-ignored, except this file)

Compose mounts these files into the containers under `/run/secrets/` (see `compose.yaml`):

- `db_password.txt` -- the Postgres password (random; created by `make secrets`)
- `nvidia_api_key.txt` -- your NVIDIA API key (`make secrets` asks for it without echoing, or takes `NVIDIA_API_KEY` from the environment)

Never commit them, never bake them into an image. On AWS, Secrets Manager plays this role.
