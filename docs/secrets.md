# Secrets and encrypted vault

This is the canonical operator guide for the portable credential vault. The
encrypted vault protects configuration at rest; encryption is not credential
rotation and does not change credentials already used by applications.

Handle secret values only in the password manager and the encrypted-vault
editor. Do not put credentials in chat, command-line `-e` arguments, shell
history, logs, tickets, or pull requests. Do not paste them into diagnostic
output.

Phase 1 provider/indexer fields and Bazarr preferences are credentials, and
belong in the Arr service's vault file beside every other credential.
`inventory/group_vars/all/service_arr.yml` carries them as empty lists so a
target that has declared nothing starts without unattended acquisition; a
declaration in `inventory/group_vars/all/vault_arr.yml` is loaded after that
file and overrides it. Never commit a plaintext provider configuration or place
its fields directly on the command line.

They were previously kept in an encrypted file outside the repository. Nothing
was gained by it: the vault is encrypted with 384 random bits that never enter
the repository, so its ciphertext being public discloses nothing, while an
out-of-repo artifact is invisible to the deployment poller and made automatic
deployment and configured acquisition mutually exclusive.

## Start here: choose fresh or recovery

A fresh platform has no deployed users, databases, agents, tokens, keys, or
integrations. Only that completely new platform may use the starter generator.

If any deployed user, database, agent, token, key, or integration exists—or if
you are unsure—go to [Existing deployment recovery](#existing-deployment-recovery)
and **do not run the generator**. Recover every identity and integration
exactly. Encryption protects the configuration file; it does not rotate or
replace any deployed credential.

## Brand-new platform starter

Run repository commands from the repository root. Create a project-local
operator environment, install the exact supported Ansible tools and repository
collections, and confirm the playbook executable:

```sh
prepare_operator_environment() {
  if [ ! -d .venv ]; then
    python3 -m venv .venv || {
      printf 'STOP: could not create .venv\n' >&2
      return 1
    }
  fi
  if [ ! -f .venv/bin/activate ]; then
    printf 'STOP: .venv is not a usable Python virtual environment\n' >&2
    return 1
  fi
  . .venv/bin/activate || {
    printf 'STOP: could not activate .venv\n' >&2
    return 1
  }
  .venv/bin/python -m pip install --upgrade pip || return 1
  .venv/bin/python -m pip install \
    -r controller-requirements.txt || return 1
  .venv/bin/ansible-galaxy collection install -r requirements.yml || return 1
  .venv/bin/ansible-playbook --version || return 1
}

if ! prepare_operator_environment; then
  printf 'STOP: operator environment setup failed; do not continue\n' >&2
fi
unset -f prepare_operator_environment
```

`.venv` is the operator environment for this project. `pipx` is not required.
Stop if any setup command fails.

Prepare protected paths outside the checkout, and generate the Ansible Vault
password only when none of the protected or repository artifacts already
exists:

```sh
export PLATFORM_VAULT_DIR="$HOME/.config/nas-platform"
export PLATFORM_VAULT_FILE="$PLATFORM_VAULT_DIR/vault.yml"
export PLATFORM_VAULT_PASSWORD_FILE="$PLATFORM_VAULT_DIR/vault-password"

create_vault_password() {
  umask 077
  if [ -L "$PLATFORM_VAULT_DIR" ] || \
     { [ -e "$PLATFORM_VAULT_DIR" ] && [ ! -d "$PLATFORM_VAULT_DIR" ]; }; then
    printf 'STOP: protected directory is not a real directory: %s\n' \
      "$PLATFORM_VAULT_DIR" >&2
    return 1
  fi
  mkdir -p "$PLATFORM_VAULT_DIR" || return 1
  chmod 700 "$PLATFORM_VAULT_DIR" || return 1

  if [ -e "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ -e "$PLATFORM_VAULT_FILE" ] || \
     [ -L "$PLATFORM_VAULT_FILE" ] || \
     [ -e inventory/group_vars/all/vault-plain.yml ] || \
     [ -L inventory/group_vars/all/vault-plain.yml ] || \
     [ -e inventory/group_vars/all/vault.yml ] || \
     [ -L inventory/group_vars/all/vault.yml ]; then
    printf 'STOP: existing vault material found; inspect it without overwriting it\n' >&2
    return 1
  fi

  platform_vault_password_tmp=$(mktemp \
    "$PLATFORM_VAULT_DIR/vault-password.tmp.XXXXXX") || return 1
  if ! openssl rand -base64 48 > "$platform_vault_password_tmp" || \
     [ ! -s "$platform_vault_password_tmp" ] || \
     ! chmod 600 "$platform_vault_password_tmp"; then
    printf 'STOP: password generation failed; final path was not created\n' >&2
    rm -f "$platform_vault_password_tmp"
    unset platform_vault_password_tmp
    return 1
  fi

  if [ -e "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ]; then
    printf 'STOP: vault password target appeared; refusing to overwrite it\n' >&2
    rm -f "$platform_vault_password_tmp"
    unset platform_vault_password_tmp
    return 1
  fi
  if ! mv -n "$platform_vault_password_tmp" "$PLATFORM_VAULT_PASSWORD_FILE" || \
     [ -e "$platform_vault_password_tmp" ] || \
     [ -L "$platform_vault_password_tmp" ]; then
    printf 'STOP: password could not be published without overwriting a target\n' >&2
    rm -f "$platform_vault_password_tmp"
    unset platform_vault_password_tmp
    return 1
  fi
  unset platform_vault_password_tmp

  if [ ! -f "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ]; then
    printf 'STOP: final vault password file is not a nonempty regular file\n' >&2
    return 1
  fi
}

if ! create_vault_password; then
  printf 'STOP: vault password preparation failed; do not continue\n' >&2
fi
unset -f create_vault_password
```

The vault password is not an SSH key. Before generating any secrets or
encrypting the vault, store this password in the password manager and confirm
that backup can be retrieved. Never overwrite or regenerate it: losing every
copy makes the encrypted vault unrecoverable.

Run the generator only after confirming the password backup and checking again
that no external vault artifact, repository plaintext output, or repository
vault artifact exists:

```sh
brand_new_generation_ready=false
generate_brand_new_secrets() {
  if [ ! -f "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ]; then
    printf 'STOP: vault password must be a nonempty regular, non-symlink file\n' >&2
    return 1
  fi
  if [ -e "$PLATFORM_VAULT_FILE" ] || \
     [ -L "$PLATFORM_VAULT_FILE" ] || \
     [ -e inventory/group_vars/all/vault-plain.yml ] || \
     [ -L inventory/group_vars/all/vault-plain.yml ] || \
     [ -e inventory/group_vars/all/vault.yml ] || \
     [ -L inventory/group_vars/all/vault.yml ]; then
    printf 'STOP: existing external, plaintext, or repository vault material found\n' >&2
    return 1
  fi
  if ansible-playbook generate-secrets.yml -e generate_brand_new_platform=true; then
    brand_new_generation_ready=true
    printf 'Plaintext generation completed; encrypt it immediately\n'
  else
    printf 'STOP: secret generation failed; do not continue\n' >&2
    return 1
  fi
}

generate_brand_new_secrets
unset -f generate_brand_new_secrets
```

The generator creates independent passwords, matching clear-password/bcrypt
pairs where both forms are required, distinct
32-character lowercase hexadecimal acquisition-service API keys, a permanent
Beszel universal token, an Ed25519 public/private keypair, and a Paperless
Django secret key. The Radarr, Sonarr, Prowlarr, Bazarr, and SABnzbd
administrator passwords are generated independently. Its output is temporary
mode-0600 plaintext. Do not inspect that plaintext in a terminal, attach it
anywhere, or leave it in the checkout.

In the same shell, move that plaintext into a protected temporary directory,
encrypt its task-specific child file, and only then publish it at the external
vault path. This guard refuses to replace an external vault and will not proceed
without a successful generator, the protected password file, or generated
plaintext:

```sh
platform_vault_encryption_dir=
platform_vault_encryption_input=

report_platform_vault_encryption_temp() {
  printf 'STOP: protected temporary directory remains for manual inspection: %s\n' \
    "$platform_vault_encryption_dir" >&2
}

protect_generated_vault() {
  if [ "${brand_new_generation_ready:-false}" != true ]; then
    printf 'STOP: generation did not complete successfully in this shell\n' >&2
    return 1
  fi
  if [ ! -f "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
     [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ]; then
    printf 'STOP: vault password must be a nonempty regular, non-symlink file\n' >&2
    return 1
  fi
  if [ -e "$PLATFORM_VAULT_FILE" ] || [ -L "$PLATFORM_VAULT_FILE" ]; then
    printf 'STOP: external vault path already exists: %s\n' \
      "$PLATFORM_VAULT_FILE" >&2
    return 1
  fi
  if [ ! -f inventory/group_vars/all/vault-plain.yml ] || \
     [ -L inventory/group_vars/all/vault-plain.yml ] || \
     [ ! -s inventory/group_vars/all/vault-plain.yml ]; then
    printf 'STOP: generated plaintext must be a nonempty regular, non-symlink file\n' >&2
    return 1
  fi
  if ! platform_vault_encryption_dir=$(mktemp -d "$PLATFORM_VAULT_DIR/.vault-encryption.XXXXXX"); then
    printf 'STOP: protected temporary encryption directory was not created\n' >&2
    return 1
  fi
  if ! chmod 700 "$platform_vault_encryption_dir" || \
     [ ! -d "$platform_vault_encryption_dir" ] || \
     [ -L "$platform_vault_encryption_dir" ]; then
    printf 'STOP: temporary encryption directory is not a protected real directory: %s\n' \
      "$platform_vault_encryption_dir" >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  platform_vault_encryption_input="$platform_vault_encryption_dir/vault.yml"
  if [ -e "$platform_vault_encryption_input" ] || \
     [ -L "$platform_vault_encryption_input" ]; then
    printf 'STOP: temporary encryption child already exists or is a symlink\n' >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  if ! mv -n inventory/group_vars/all/vault-plain.yml \
       "$platform_vault_encryption_input" || \
     [ -e inventory/group_vars/all/vault-plain.yml ] || \
     [ -L inventory/group_vars/all/vault-plain.yml ] || \
     [ ! -f "$platform_vault_encryption_input" ] || \
     [ -L "$platform_vault_encryption_input" ] || \
     [ ! -s "$platform_vault_encryption_input" ] || \
     ! chmod 600 "$platform_vault_encryption_input"; then
    printf 'STOP: plaintext was not safely moved into %s\n' \
      "$platform_vault_encryption_input" >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  if ! ansible-vault encrypt \
       --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
       "$platform_vault_encryption_input"; then
    printf 'STOP: encryption failed; protected plaintext remains at %s\n' \
      "$platform_vault_encryption_input" >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  if ! chmod 600 "$platform_vault_encryption_input" || \
     [ ! -f "$platform_vault_encryption_input" ] || \
     [ -L "$platform_vault_encryption_input" ] || \
     [ ! -s "$platform_vault_encryption_input" ]; then
    printf 'STOP: encrypted artifact permissions could not be secured\n' >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  if ! IFS= read -r platform_vault_header < "$platform_vault_encryption_input"; then
    printf 'STOP: cannot read encrypted temporary vault header\n' >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  case "$platform_vault_header" in
    '$ANSIBLE_VAULT;'*) ;;
    *)
      printf 'STOP: temporary vault did not pass the encrypted header check\n' >&2
      unset platform_vault_header
      report_platform_vault_encryption_temp
      return 1
      ;;
  esac
  unset platform_vault_header
  if ! mv -n "$platform_vault_encryption_input" "$PLATFORM_VAULT_FILE" || \
     [ -e "$platform_vault_encryption_input" ] || \
     [ -L "$platform_vault_encryption_input" ] || \
     [ ! -f "$PLATFORM_VAULT_FILE" ] || \
     [ -L "$PLATFORM_VAULT_FILE" ] || \
     [ ! -s "$PLATFORM_VAULT_FILE" ]; then
    printf 'STOP: encrypted vault was not safely published; inspect both paths\n' >&2
    report_platform_vault_encryption_temp
    return 1
  fi
  printf 'Encrypted vault header confirmed and published at %s\n' \
    "$PLATFORM_VAULT_FILE"
  if ! rmdir -- "$platform_vault_encryption_dir"; then
    printf 'WARNING: published vault is valid, but its empty temporary directory could not be removed: %s\n' \
      "$platform_vault_encryption_dir" >&2
  fi
}

if ! protect_generated_vault; then
  printf 'STOP: vault protection failed; do not review or continue\n' >&2
fi
unset -f protect_generated_vault
unset -f report_platform_vault_encryption_temp
unset brand_new_generation_ready
unset platform_vault_encryption_input
unset platform_vault_encryption_dir
```

Only after that encrypted-header confirmation, review the result privately.
This independent guard prevents the editor from opening an unconfirmed
artifact:

```sh
if [ ! -f "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ ! -f "$PLATFORM_VAULT_FILE" ] || \
   [ -L "$PLATFORM_VAULT_FILE" ]; then
  printf 'STOP: protected vault inputs are unavailable or unsafe\n' >&2
elif ! IFS= read -r platform_vault_header < "$PLATFORM_VAULT_FILE"; then
  printf 'STOP: cannot read external vault header\n' >&2
else
  case "$platform_vault_header" in
    '$ANSIBLE_VAULT;'*)
      ansible-vault edit \
        --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
        "$PLATFORM_VAULT_FILE"
      ;;
    *) printf 'STOP: vault is not confirmed encrypted; editor did not open\n' >&2 ;;
  esac
  unset platform_vault_header
fi
```

Review and replace the generated identity defaults with the intended
administrator usernames and emails. Also review every external integration
value, especially the Paperless Gmail account and Google app password. Quote
all YAML text scalars with single quotes by default. Represent apostrophes
inside them as doubled apostrophes. Keep every bcrypt `$` literal. Enter the
OpenSSH private key as a YAML `|` block with each key line indented by two
spaces.

Continue with [Validate without disclosure](#validate-without-disclosure), then
complete the checksum, backup, Mac proof, and repository-install steps below.

## Individual secret recipes

These recipes are for preparing an individual value for a completely new
service. They do not authorize rotating or replacing a value in an existing
deployment. Transfer generated values directly to the encrypted-vault editor
and password manager, and do not copy them through chat, logs, tickets, or
command arguments.

### Password and bcrypt-hash pairs

Read the repository's pinned Nextcloud image directly from its Compose YAML,
without evaluating the runtime environment interpolation in the rest of that
file, then use that image's PHP interpreter as the bcrypt hasher. The image is
used only for `password_hash` with `PASSWORD_BCRYPT`, which is exactly what
`generate-secrets.yml` runs:

```sh
resolve_hasher_image() {
  .venv/bin/python - <<'PY'
import sys
from pathlib import Path

import yaml

try:
    document = yaml.safe_load(Path("services/nextcloud/compose.yml").read_text())
    image = document["services"]["nextcloud"]["image"]
except (OSError, KeyError, TypeError, yaml.YAMLError):
    print("STOP: could not read the pinned Nextcloud image", file=sys.stderr)
    raise SystemExit(1)

if not isinstance(image, str) or not image.strip():
    print("STOP: the pinned Nextcloud image is empty or invalid", file=sys.stderr)
    raise SystemExit(1)

print(image.strip())
PY
}

if platform_hasher_image=$(resolve_hasher_image) && \
   [ -n "$platform_hasher_image" ]; then
  printf 'Password to hash: ' >&2
  stty -echo
  IFS= read -r platform_clear_password
  stty echo
  printf '\n' >&2
  printf '%s\n' "$platform_clear_password" |
    docker run --rm -i --entrypoint php "$platform_hasher_image" \
      -r 'echo password_hash(rtrim(fgets(STDIN), "\n"), PASSWORD_BCRYPT), "\n";'
  unset platform_clear_password
else
  printf 'STOP: pinned Nextcloud image was not resolved; hasher did not run\n' >&2
fi
unset platform_hasher_image
unset -f resolve_hasher_image
```

The password is read without echo and reaches the container on standard input,
so it is never in the command line, the process list or shell history; `printf`
is a shell builtin, so piping it spawns no process carrying the value. The output
is a 60-character `$2y$` bcrypt, the same family `htpasswd -B` writes. Run the
recipe separately for each clear-password/hash pair. Dozzle's protected users
file and Trailarr's `WEBUI_PASSWORD` both require bcrypt. The clear
administrator passwords remain necessary for login and verification. Never
replace only one side of a deployed clear-password and hash pair.

Do not put the clear password in the command, and do not redirect the exchange
to a log.

### Beszel token and Ed25519 keypair

The current contract has two hub users, a **permanent** universal token, the
agent's two-field Ed25519 public key, and the matching hub private key. There is
no separate Beszel agent API secret. The role uses the universal token plus the
public key for the agent; separate old or deprecated authentication mechanisms
are outside the current secret contract.

Generate the two hub-user clear passwords in the password manager whenever
possible: one for the superuser and a different one for the application user.
These are clear login passwords, not bcrypt hashes. If the password manager
cannot generate them, this guarded CLI recipe uses existing tooling and refuses
to display empty or identical results:

```sh
if platform_beszel_superuser_password=$(openssl rand -base64 48) && \
   platform_beszel_app_user_password=$(openssl rand -base64 48) && \
   [ -n "$platform_beszel_superuser_password" ] && \
   [ -n "$platform_beszel_app_user_password" ] && \
   [ "$platform_beszel_superuser_password" != \
     "$platform_beszel_app_user_password" ]; then
  printf 'Beszel superuser clear password:\n%s\n' \
    "$platform_beszel_superuser_password"
  printf 'Beszel application-user clear password:\n%s\n' \
    "$platform_beszel_app_user_password"
else
  printf 'STOP: two distinct Beszel hub-user passwords were not generated\n' >&2
fi
unset platform_beszel_superuser_password platform_beszel_app_user_password
```

The commands necessarily display the generated clear passwords. Transfer each
one immediately to the password manager and encrypted editor; never copy the
output into logs or chat. No password is supplied in a command argument.

The universal token is deliberately permanent rather than ephemeral. Its
persistence across service restarts makes Ansible reconciliation stable and
restart-safe. For a fresh platform, author a lowercase RFC 4122 UUID with the
documented Python environment and its standard library:

```sh
generate_beszel_universal_token() {
  .venv/bin/python - <<'PY'
import sys
import uuid

token = str(uuid.uuid4())
parsed = uuid.UUID(token)
if (not token or token != token.lower() or str(parsed) != token or
        parsed.variant != uuid.RFC_4122):
    print("STOP: generated Beszel universal token is invalid", file=sys.stderr)
    raise SystemExit(1)

print(token)
PY
}

if platform_beszel_universal_token=$(generate_beszel_universal_token) && \
   [ -n "$platform_beszel_universal_token" ]; then
  printf '%s\n' "$platform_beszel_universal_token"
else
  printf 'STOP: Beszel universal token was not generated; nothing was displayed\n' >&2
fi
unset platform_beszel_universal_token
unset -f generate_beszel_universal_token
```

Transfer the displayed token immediately to the encrypted editor and password
manager, never to logs or chat. This authored vault value is what the Ansible
role uses to create and reconcile the hub's permanent universal-token record;
creating an unrelated token only in the hub UI is not sufficient. Do not
generate a new token during ordinary reconciliation. Existing deployments must
retain and recover their deployed permanent token rather than replacing it.

Generate a keypair only for a new Beszel deployment. A task-specific protected
temporary directory keeps both files private while they are transferred:

```sh
umask 077
platform_beszel_key_dir=
platform_beszel_key_dir_created=
if platform_beszel_key_dir=$(mktemp -d) && \
   [ -n "$platform_beszel_key_dir" ] && \
   [ -d "$platform_beszel_key_dir" ]; then
  platform_beszel_key_dir_created=$platform_beszel_key_dir
  if ! ssh-keygen -t ed25519 -N '' -C 'beszel hub' \
       -f "$platform_beszel_key_dir/id_ed25519"; then
    printf 'STOP: Beszel key generation failed; inspect the protected directory\n' >&2
  fi
else
  printf 'STOP: protected Beszel temporary directory was not created\n' >&2
fi
```

For the agent public value, copy only fields 1 and 2 of the `.pub` file: the
`ssh-ed25519` type and its base64 payload, without the comment. Enter the hub
private value in the encrypted editor as an indented YAML block scalar. Never
print the private key.

Only after both the two-field public agent key and the private hub key have been
transferred into the encrypted vault, the vault has been validated, and its
backup has been confirmed, remove exactly the two generated files and the
now-empty directory:

```sh
if [ -z "${platform_beszel_key_dir:-}" ] || \
   [ -z "${platform_beszel_key_dir_created:-}" ] || \
   [ "$platform_beszel_key_dir" != "$platform_beszel_key_dir_created" ] || \
   [ ! -d "$platform_beszel_key_dir" ]; then
  printf 'STOP: Beszel temporary directory is not the created directory\n' >&2
elif [ ! -f "$platform_beszel_key_dir/id_ed25519" ] || \
     [ ! -f "$platform_beszel_key_dir/id_ed25519.pub" ]; then
  printf 'STOP: expected Beszel key files are unavailable; cleanup did not run\n' >&2
elif rm -f -- \
       "$platform_beszel_key_dir/id_ed25519" \
       "$platform_beszel_key_dir/id_ed25519.pub" && \
     rmdir -- "$platform_beszel_key_dir"; then
  unset platform_beszel_key_dir platform_beszel_key_dir_created
else
  printf 'STOP: narrow Beszel temporary-key cleanup failed\n' >&2
fi
```

For an existing deployment, discover the actual host source without displaying
the key:

```sh
sudo docker inspect beszel \
  --format '{{range .Mounts}}{{println .Type .Name .Source "->" .Destination}}{{end}}'
```

The actual source mounted at `/beszel_data` is authoritative for the hub private
key. For example, an observed source of `/volume1/Docker/beszel/hub` means that
the existing private key is `/volume1/Docker/beszel/hub/id_ed25519`. Recover it;
never print, regenerate, or replace it.

The first authoritative choice for the public half is the deployed agent's
public KEY value or its protected agent configuration. Read only that named
value; do not dump all container environment variables. If that public value is
unavailable, it is safe to derive—not regenerate—the public half from the
recovered private key. This public-only command locates the actual private path
from the inspected mount, derives its public half, and normalizes it to fields 1
and 2:

```sh
platform_beszel_data_source=$(
  sudo docker inspect beszel \
    --format '{{range .Mounts}}{{if eq .Destination "/beszel_data"}}{{println .Source}}{{end}}{{end}}'
)
if [ -z "$platform_beszel_data_source" ]; then
  printf 'STOP: Beszel data source was not resolved; derivation did not run\n' >&2
else
  platform_beszel_private_key=$platform_beszel_data_source/id_ed25519
  if platform_beszel_public_key=$(
       sudo ssh-keygen -y -f "$platform_beszel_private_key"
     ); then
    if ! printf '%s\n' "$platform_beszel_public_key" | \
         awk '$1 == "ssh-ed25519" && NF >= 2 { print $1, $2; found=1; exit }
              END { if (!found) exit 1 }'; then
      printf 'STOP: derived Beszel public key was not valid Ed25519 output\n' >&2
    fi
  else
    printf 'STOP: Beszel public-key derivation failed\n' >&2
  fi
fi
unset platform_beszel_public_key platform_beszel_private_key
unset platform_beszel_data_source
```

If both the deployed agent value and the derived public value are available,
compare their normalized two-field forms and stop on any mismatch. Preserve the
existing pair; deriving a public half from its recovered private half does not
create a new keypair.

### Paperless signing and mail values

The Django signing key becomes `PAPERLESS_SECRET_KEY`; it is application
signing material, not a Paperless login password. For a fresh service, generate
it with:

```sh
openssl rand -base64 48
```

This command displays the new value. Move it immediately into the encrypted
editor and password manager without copying it into logs or chat. An existing
Paperless service must recover its current `PAPERLESS_SECRET_KEY` from its
protected Compose environment or environment file rather than generating a new
one.

Paperless mail account and rule names are stable labels from the Paperless UI,
not passwords. The Gmail address identifies the account. The Google app
password is the credential for that identity and is not the account's normal
Google password.

## Existing deployment recovery

Run every repository command from the repository root. Use the guarded operator
environment setup block from the starter before handling any private material,
and stop if it reports `STOP`. Do not run any of the starter's generation
blocks. Collect the existing private values from the password manager,
the deployed Compose environment and configuration, application and
database configuration, Beszel, and Paperless. Copy identities, hashes,
tokens, database values, keys, and external integrations exactly; do not
normalize, rotate, or regenerate them. A missing deployed value is a stop
condition: recover it or resolve the migration source before proceeding.

`generate-secrets.yml` is forbidden for migration. It creates new identities
that will not match existing applications, databases, agents, or integrations;
do not run the generator.

### Completed encrypted acquisition-credential migration

The encrypted repository vault migration is complete. Its reviewed one-use
utility and synthetic behavior audit were removed after the ciphertext-only
change was validated and committed. Future credential changes must follow the
normal encrypted-vault workflow described above; do not recreate or reuse the
retired migration path.

### Vault contract inventory

Use `inventory/group_vars/all/vault.yml.example` as the schema, never as a
source of values. Every key below is required.

- Audiobookshelf: `vault_audiobookshelf_admin_username`, `vault_audiobookshelf_admin_password`. Recover the deployed administrator identity from the current application and its matching password from the password manager; preserve the pair unchanged.
- Dozzle: `vault_dozzle_admin_username`, `vault_dozzle_admin_password`, `vault_dozzle_admin_password_hash`, `vault_dozzle_alert_relay_token`, `vault_dozzle_agent_certificate`, `vault_dozzle_agent_private_key`. Recover the administrator identity and clear password from the password manager/current Dozzle login, and recover its stored bcrypt hash from the deployed protected users file or the deployed Compose configuration. The clear password and hash must be the matching pair for that login; do not replace one independently. The hash is a 60-character bcrypt value: a `$2a$`, `$2b$`, or `$2y$` marker, a two-digit cost, and the bcrypt payload. The alert relay token is the shared secret Dozzle presents to the alert relay, 64 lowercase hexadecimal characters, and it is required: the vault is its only source, nothing derives it, and a vault that omits it is refused by the credential contract, which names the key. It is not read back from anywhere. Recover it from the deployed Dozzle dispatcher's `Authorization: Bearer` header or the relay's `ALERT_RELAY_TOKEN`, which hold the same value. The 64-zero stand-in in the example file is refused by the credential contract, the way the OpenSubtitles and ComicVine stand-ins are and unlike the other zero-filled placeholders here: it is a value that would otherwise work, because both ends of this secret are configured by the platform from this one entry, so a copied example would deploy a published secret in silence. Mint a new one with `openssl rand -hex 32` only for a brand-new platform or a deliberate rotation; converging configures both ends from the new value. Keep it a credential of its own and never reuse another token for it: Dozzle persists this value in its `/data` volume and serves it back in cleartext over its own API, so whatever it holds is disclosed to anyone who can read that volume or that API (#172). It also authenticates Beszel to the relay's `/beszel` route: `roles/beszel` puts it, URL-encoded as an `@Authorization` header, into the notification webhook it stores in Beszel's hub database. So it is visible in two more places: Beszel's notification settings page, to anyone signed in as the managed application user, and Beszel's log whenever a send fails, because shoutrrr includes the full URL in the error. That is a weaker exposure than the Pushover Alerts token Beszel stored before, which could publish to the household's phones. This token can only POST to the relay, under the relay's daily ceiling; the relay is published on the NAS's loopback alone and reached from the tailnet only through the Tailscale Serve TCP forward `roles/dozzle` places for golem, whose Dozzle agent holds this token in memory because the hub pushes the dispatcher to it. Rotating it means converging both roles, Beszel's for its stored webhook and Dozzle's for the relay and dispatcher; a Beszel hub still holding the old value has every alert refused with 401 until it converges. The agent pair is the mTLS credential between this Dozzle and golem's Dozzle agent: a PEM certificate and its PKCS#8 PEM key, one self-signed pair that each end presents and trusts as its only CA. The image ships a built-in pair that is identical in every copy of it, so leaving these unset is not an option the platform offers; a vault without them is refused by name. They are copied, under the same names, into golem-platform's own vault, and the two copies must stay one pair: a mismatch leaves golem's containers missing from Dozzle and the hub logging `certificate required` or a TLS error for the agent. Recover both from golem-platform's vault, or from `agent-cert.pem` and `agent-key.pem` in Dozzle's data directory on the NAS, where `roles/dozzle` renders them at mode 0600. To mint a new pair for a brand-new platform or a rotation, run the pinned image's own generator, which writes the key to a 0600 file and prints only the certificate's expiry: `docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/out" <the dozzle image: line of services/dozzle/compose.yml> generate-certs --cert-out /out/dozzle_agent_cert.pem --key-out /out/dozzle_agent_key.pem`. `generate-secrets.yml` and the ephemeral lane vault use `openssl req -x509 -newkey ec` instead, which Dozzle accepts equally. Rotation means updating both vaults and converging both hosts; until both have run, the agent refuses the hub. The certificate is not itself secret, and it lives in the vault only because it has to be generated together with the key it belongs to.
- Immich: `vault_immich_admin_email`, `vault_immich_admin_password`, `vault_immich_db_name`, `vault_immich_db_username`, `vault_immich_db_password`. Recover the administrator identity from the current application and password manager. Recover the database name, user, and password together from the deployed Compose environment and database stack, checking them against the database that owns the existing data. The email must contain a nonempty local and domain part. Database identifiers must start with a letter or underscore and then contain only letters, digits, underscores, or hyphens.
- Jellyfin: `vault_jellyfin_admin_username`, `vault_jellyfin_admin_password`, `vault_jellyfin_opensubtitles_username`, `vault_jellyfin_opensubtitles_password`. The managed administrator username is exactly `Yonatan`; recover its matching password from the password manager. Recover the existing OpenSubtitles account credentials from the password manager or deployed Jellyfin plugin configuration. Preserve both credential pairs unchanged; the example and generated plaintext placeholders are not valid deployment values.
- Komga: `vault_komga_admin_email`, `vault_komga_admin_password`. Recover the deployed administrator identity from the current application and its matching password from the password manager. The email must contain a nonempty local and domain part.
- Arr services: `vault_arr_radarr_api_key`, `vault_arr_radarr_admin_username`, `vault_arr_radarr_admin_password`, `vault_arr_sonarr_api_key`, `vault_arr_sonarr_admin_username`, `vault_arr_sonarr_admin_password`, `vault_arr_prowlarr_api_key`, `vault_arr_prowlarr_admin_username`, `vault_arr_prowlarr_admin_password`, `vault_arr_bazarr_api_key`, `vault_arr_bazarr_admin_username`, `vault_arr_bazarr_admin_password`. Recover each deployed administrator identity, its matching password, and the service-owned API key from the password manager and deployed application configuration. Preserve each triple unchanged. API keys are distinct 32-character lowercase hexadecimal strings, and the four administrator passwords are distinct. The Radarr and Sonarr keys must also contain at least one `a`-`f` character: those two are POSTed to Bazarr's settings form, Bazarr casts every submitted value with `int()` unless the last dash-segment of its key is one of `config.py`'s `str_keys` -- `apikey` is not one -- and a key of only decimal digits then fails the schema's `is_type_of str`, so Bazarr answers 406 for as long as that key is deployed.
- Downloaders: `vault_downloaders_sabnzbd_api_key`, `vault_downloaders_sabnzbd_admin_username`, `vault_downloaders_sabnzbd_admin_password`. Recover the deployed SABnzbd administrator identity, its matching password, and the service-owned API key from the password manager and deployed application configuration. Preserve the triple unchanged. The API key is a 32-character lowercase hexadecimal string distinct from the four Arr API keys; the administrator password is distinct from the four Arr administrator passwords.
- Usenet provider: `vault_downloaders_sabnzbd_server_username`, `vault_downloaders_sabnzbd_server_password`. This is the account of a paid third-party Usenet subscription. It is never generated: recover it from the provider's own portal or the password manager, and preserve it unchanged. It is also the one entry here that may be absent: with no such subscription both are left empty and SABnzbd starts with no server, which `inventory/group_vars/all/main.yml` declares as the default. Both empty or both recovered — a half-recovered account is refused field by field, and a recovery that finds neither has nothing to do here. Nothing can read the password back out of the deployed service, because SABnzbd answers `get_config` with ten asterisks in its place, which is why this entry is the only record of it. The rest of the provider is not a credential and is not recovered from here: the host, port, connection count and TLS flag are operator policy in `media_usenet_provider` in `inventory/group_vars/all/main.yml`, in plain sight and in version control, with the rules SABnzbd's normalization imposes on them enforced by `filter_plugins/media_usenet_provider.py` and described in [media acquisition phase 1](media-acquisition-phase1.md). A recovery that restores this vault entry and finds an empty host has restored half a provider, and the downloaders role will say so. The platform declares this server and reverts a server edited in SABnzbd's web interface, so a change made there is lost at the next run, with one exception. A password changed in the web interface is invisible to the platform, because SABnzbd answers with asterisks in place of it and there is nothing to compare; it stands until this vault value changes. Rotate the provider password here, not there.
- Bindery: `vault_bindery_api_key`, `vault_bindery_admin_username`, `vault_bindery_admin_password`. Recover the deployed administrator identity and its matching password from the password manager, and the service-owned API key from the deployed application's authentication settings. Preserve the triple unchanged. The API key is a 32-character lowercase hexadecimal string; the administrator password must be at least eight characters, which the application itself enforces. The key seeds Bindery's own on first boot only, and it is what lets the platform claim the administrator account in the same convergence that starts the container: Bindery's first-run setup route answers anyone anonymously until a user exists and then refuses everyone permanently, so whoever reaches the port first owns the install. A key rotated inside the application cannot be pushed back, and the only recovery is to read it out as the vault-authored administrator.
- Kapowarr: `vault_kapowarr_admin_username`, `vault_kapowarr_admin_password`, `vault_kapowarr_comicvine_api_key`. Recover the deployed administrator identity and its matching password from the password manager; the application stores both halves hashed with a private per-install salt, so neither can be read back from it. Preserve the pair unchanged. This is Kapowarr's only access control: with the password empty the application hands its API key, and with it every route that renames or deletes comics, to anyone who can reach the port. The ComicVine key belongs to a third-party account at comicvine.gamespot.com and is recovered from that account or the password manager, never generated. The platform records it but does not push it, because Kapowarr validates the key against ComicVine before storing it; enter it once in the application and keep this entry as the authority.
- Trailarr: `vault_trailarr_api_key`, `vault_trailarr_admin_username`, `vault_trailarr_admin_password`, `vault_trailarr_admin_password_hash`. Recover the deployed administrator identity and its matching clear password from the password manager, and the hash from the deployed Compose environment or the application's own `/config/.env`; recover the API key from the same two places. Preserve the quadruple unchanged, and keep the password and the hash a matching pair. The hash is the value actually pushed: Trailarr compares `WEBUI_PASSWORD` with `bcrypt.checkpw` directly and nothing hashes it, so a clear password in that field does not fail loudly, it makes login permanently impossible. The clear password exists so an operator and the service contract can log in. The hash has the bcrypt shape described above; the API key is a 32-character lowercase hexadecimal string, and a key shorter than 32 characters is silently replaced by a random one. Left unmanaged, Trailarr accepts a published default administrator whose hash is a literal in its own source, and hands a full write session — download, delete, rename, and declare new connections — over the same Movies and Series trees Radarr and Sonarr own, to anyone who can reach the port. Rotating any of these in vault alone is not enough on a deployed Trailarr: the application's own `/config/.env` is sourced over the container environment at every start, so the platform reconciles that file and restarts the service, and a value changed there by hand is what the running process would otherwise keep.
- Seerr: `vault_seerr_api_key`. Recover the service-owned API key from the deployed application's `settings.json`, under `main.apiKey`, or from the password manager. Preserve it unchanged. It is a 32-character lowercase hexadecimal string, distinct from the four Arr API keys and from SABnzbd's, Bindery's and Trailarr's. Seerr has **no administrator password of its own** and needs none: its owner row is created with a Jellyfin user type and no local password at all, from the Jellyfin administrator identity recorded above, and the second household identity is the single managed Jellyfin user. Rotating the Jellyfin password rotates both Seerr identities; there is nothing else to recover here. This key is genuinely one-way — the application reads `API_KEY` on every start, takes it on a virgin configuration, and overwrites a stored value that has drifted — so a key rotated inside the web interface is replaced by this one at the next container start and never has to be read back. Losing it costs nothing but a rotation; what cannot be replaced is `db/db.sqlite3`, because the existence of user row 1 is the only thing that closes Seerr's anonymous takeover window.
- Pinchflat: `vault_pinchflat_admin_username`, `vault_pinchflat_admin_password`. Recover the deployed basic-authentication identity and its matching password from the password manager and the deployed Compose environment. Preserve the pair unchanged. This is Pinchflat's only access control: with either half empty the application serves its web interface, which queues and deletes YouTube library media, to anyone who can reach the port.
- Pushover: `vault_pushover_user_key`, `vault_pushover_alerts_token`, `vault_pushover_containers_token`, `vault_pushover_deployments_token`, `vault_pushover_media_token`, `vault_pushover_golem_token`. This is one account at a third party, pushover.net, holding five applications, and none of these values is generated here. The user key is the account's own and is shared by all five; each token belongs to exactly one application, and each application is a separate channel on the phone with its own sound, quiet-hours treatment and history. Alerts carries host and platform problems: the Dozzle alert relay reads it from its rendered environment and publishes Beszel's host alerts with it, arriving on its `/beszel` route, at priority 1 for a problem and -1 for its recovery. Beszel itself no longer holds it: its webhook carries the relay token instead, and `roles/beszel` only asks Pushover whether the token is still valid. The deployment poller and the weekly image prune send their failures there at priority 1 and the recoveries that close them at -1, through protected curl configs `roles/production_auto_deploy` and `roles/image_prune` render. SABnzbd's ClamAV post-processing gate is the third publisher and the one that sends from inside a container: `roles/downloaders` renders it into SABnzbd's environment, and `services/downloaders/clamav_gate.py` POSTs at priority 1 for each completed job it imported without a ClamAV verdict (#811). It has no recovery message, because an unscanned import is an event rather than a state that closes, and no ceiling, so a clamd that stays down sends one per job. Containers carries container lifecycle: `roles/dozzle` renders it into the alert relay's environment, and the per-service deployment reports in `roles/deployment_bundle` POST with it from the controller at priority -1, as the weekly image prune does its reclaim at priority -1, which expires after a week. Deployments carries one message per release at priority 0, and nothing else: the deployment poller sends it through its protected curl config once a release has deployed and verified. An operator's converge, which no poller follows, sends no Deployments message. Media carries request events and library imports: `roles/seerr` stores it in Seerr's own Pushover agent, and `roles/arr` in a Pushover connection in Radarr and in Sonarr that fires on each import and upgrade and on nothing else; each sends from inside its own container. Servarr returns that token masked, so a rotation is noticed by the `servarr_pushover` digest under `platform_runtime_dir` rather than by reading it back. Golem carries Beszel's alerts about the second host, golem, apart from the NAS's: the Dozzle alert relay reads it from its rendered environment and publishes on it every `/beszel` alert whose Beszel system is `golem`, at the Alerts application's priorities. Recover the user key from the account's dashboard, where it is displayed, and each token from its own application's page under that account; the password manager is the other place to look. A token that cannot be found can be regenerated from its application's page, which invalidates only that application's old token and every client configured with it. Preserve the values unchanged otherwise. All six are 30-character opaque strings, and the five tokens must all be distinct: a token pasted under a second key would deliver that publisher's messages through the wrong application with every check passing, because Pushover accepts the token either way. The credential contract checks only that each is present and is not its documented stand-in, because this repository cannot vouch for the format Pushover issues and a guessed shape rule would refuse a real value on every five-minute poller tick, with the fix locked inside the encrypted vault. The stand-ins in the example file and in the generated plaintext are refused for the reason the OpenSubtitles and ComicVine ones are: a publisher holding one sends messages Pushover rejects, and nothing on this platform observes the rejection. No single service owns these keys, which is why they are pinned in `GLOBAL_VAULT_KEYS` in `tests/policy_support.rb` rather than in a per-service expectations file, and why they live in `inventory/group_vars/all/vault_pushover.yml`. What losing each costs: the user key silences all five applications at once; the Alerts token silences Beszel's host threshold alerts and every poller and prune alert, which the poller reports on stderr naming the key rather than failing a deployment, and silences the ClamAV gate's unscanned-import notices, which is the one loss that also removes the only signal that downloads have stopped being scanned -- the gate imports the job either way and prints the failure into SABnzbd's script log, where nothing watches it; the Containers token silences every container alert and the prune's reclaim notice, and fails the converge at the first recreated service's report, once Pushover refuses it; the Deployments token silences the poller's release messages, which it reports on stderr naming the key rather than failing anything; the Media token silences request events and import notices, which Seerr, Radarr and Sonarr only log; a revoked or mistyped Golem token silences golem's host alerts, which the relay reports on stderr as Pushover's refusal and Beszel's credential check names; a Golem token missing from the relay's running environment, as between a release and the converge that re-renders it, silences nothing, because the relay then sends golem's alerts on the Alerts application with an amber Reason line and a stderr line saying so. Beszel's credential check, which the poller runs once per deployed revision, asks Pushover about every token against the user key and names the one it refuses. Regenerating the affected token from its application's page, re-authoring it in the Pushover vault file named above and converging is the whole recovery, since nothing here is read back from any consumer.
- Healthchecks: `vault_healthchecks_poller_ping_url`, `vault_healthchecks_verify_ping_url`. This is an account at a third party, healthchecks.io, and neither value is generated here. Each is the ping URL of one check under that account, shown on that check's own page: the first is the deployment poller's tick heartbeat, a check with a period of 5 minutes and a grace of 15; the second is the hourly verify verdict, a period of 1 hour and a grace of 2 hours 30 minutes -- two hours so that it alerts on two consecutive missed runs rather than on one, and thirty minutes of slack because a verify pings when it finishes rather than when cron starts it, so a grace of exactly two hours puts the deadline at the moment the recovering run is pinging (the [NAS guide](getting-started-nas.md) records the flap that came from). Recover them from the account or the password manager; a check whose URL cannot be recovered is replaced by creating a new one with the same period and grace and converging. The token in each path is that check's whole authentication, so anyone holding it can mark the check up or down, which is why the rendered poller configuration carrying both is secret-bearing. The credential contract checks only that each is an https URL and that the two differ -- the documented stand-ins are not URLs, so that rule is what refuses them: healthchecks.io also serves slug paths and custom ping domains, and a guessed host or path rule would refuse a real URL on every five-minute poller tick, with the fix locked inside the encrypted vault. They must differ because one URL in both places collapses the tick heartbeat into the verify verdict, and every tick would then vouch for a verify that had stopped running. The pair belongs to no service -- `roles/production_auto_deploy` renders both into `deployer.json` -- so it is pinned in `GLOBAL_VAULT_KEYS` in `tests/policy_support.rb`, beside the Pushover keys. Losing it costs only the external alerts: the poller reads a missing or unusable URL as no ping, never as a reason to stop deploying, and both checks then alert on that silence.
- Beszel: `vault_beszel_superuser_email`, `vault_beszel_superuser_password`, `vault_beszel_app_user_email`, `vault_beszel_app_user_password`, `vault_beszel_agent_key`, `vault_beszel_universal_token`, `vault_beszel_hub_private_key`. Recover both deployed hub identities from the current Beszel hub and their matching passwords from the password manager. Recover the universal token and public agent key from the deployed agent configuration, and recover the matching OpenSSH Ed25519 private key from the hub's protected key file. If the agent's public value is unavailable, derive its public half from the recovered private key as described above; if both sources exist, compare them. Never regenerate or replace the pair. Both emails need nonempty local and domain parts. The universal token must be a lowercase RFC 4122 UUID. The agent key contains exactly two whitespace-separated fields, the `ssh-ed25519` type and its base64 public key, with no comment.
- Paperless: `vault_paperless_admin_username`, `vault_paperless_admin_password`, `vault_paperless_admin_email`, `vault_paperless_db_name`, `vault_paperless_db_username`, `vault_paperless_db_password`, `vault_paperless_django_secret_key`, `vault_paperless_gmail_account`, `vault_paperless_gmail_app_password`. Recover the administrator identity from the current Paperless application and its password from the password manager. Recover the database name, user, and password together from the deployed Compose environment and database stack; recover the Django signing key from the deployed application/Compose environment. Recover the Gmail account from the current Paperless mail configuration, and recover the matching Gmail app password from the password manager or protected deployed mail configuration. The names of the two mail objects are not credentials and are not recovered from here: `paperless_mail_account_name` and `paperless_mail_rule_name` label the account and rule this platform creates rather than authorising access to either, so they are operator policy in `inventory/group_vars/all/main.yml`, in plain sight and in version control. A recovery that restores this entry and finds them absent has restored a vault that cannot deploy Paperless, and the role's argument validation will name the missing one. Use the Google account only to confirm the named account and existing app-password registration; do not create a replacement. Preserve these as one deployed identity set. The email fields need nonempty local and domain parts; database identifiers follow the Immich rules. The Gmail credential must be an app password for the named account, handled according to [Google's app-password guidance](https://support.google.com/accounts/answer/185833), not the normal account password.
- Nextcloud: `vault_nextcloud_admin_username`, `vault_nextcloud_admin_password`, `vault_nextcloud_db_name`, `vault_nextcloud_db_username`, `vault_nextcloud_db_password`, `vault_nextcloud_cache_password`. Recover the administrator identity from the deployed instance's user list and its matching password from the password manager; recover the database name, user and that user's password together from the deployed Compose environment, checking them against the cluster that owns the existing data. Recover the cache password from the same deployed environment. Preserve these as one deployed identity set. The database name and user follow the Immich identifier rules; the remaining four are opaque strings that must simply be present. **Unlike Seafile's, none of these is fixed permanently by the first converge, and that is a deliberate property of how the stack is built rather than a difference in the software.** Nextcloud's entrypoint consumes every install-time variable only while the volume holds no `version.php`, exactly as Seafile's does; what differs is that `roles/nextcloud` pushes the three database values on every read as `NC_db*` environment overrides, which Nextcloud consults before `config.php` and never writes back, and rebuilds the cache credential from the environment at every start. So rotating any of those four in the vault and converging is enough. The administrator password is the one with no environment path -- it is a row in `oc_users`, not a system setting -- so the role presents the vault value to `ocs/v2.php/cloud/user` and runs `occ user:resetpassword` only when the server answers 401. That is a repair rather than a push, and it means a rotated value takes effect on the next converge but drops every session and app token derived from the old one. **There is one setting here that genuinely cannot be repaired, and it is not a credential.** `NC_setup_create_db_user` must be false on the very first converge: without it Nextcloud's installer sees that the account it was given can create roles -- the Postgres image always grants `POSTGRES_USER` superuser -- discards it, and mints an `oc_admin` of its own with a generated password that is written into `config.php` and exists nowhere else. Recovering from that state means reading that password out of `config.php`, resetting the two system values with `occ config:system:set` and dropping the stray role by hand. `services/nextcloud/compose.yml` carries the full reasoning beside the variable. `config.php` is why Nextcloud's data root is on the runtime plaintext list in the security boundary: it holds the database password, the instance secret and the cache password in clear at mode 0640. Like every other published service here Nextcloud is plain HTTP -- nothing on this platform terminates TLS -- so the administrator password, every session cookie and the file content itself are readable to anything that can observe the traffic on the LAN; a client arriving over the mesh VPN is already encrypted by that transport. Treat a Nextcloud login made across a network you do not trust as a disclosed password.
- Karakeep: `vault_karakeep_admin_email`, `vault_karakeep_nextauth_secret`, `vault_karakeep_meili_master_key`, `vault_karakeep_admin_password`. Recover the administrator email from the password manager, or from the account list in the running instance's administrator settings, and preserve it exactly: it is the login identity the first converge registered, and no converge renames it, so a changed value fails the next converge the same way a rotated password does. It is never mailed, because no SMTP is configured, but it must still be an address Karakeep accepts, in lowercase: a dotted domain ending in letters (`admin@nas` is refused by Karakeep on every converge), no leading dot or doubled dot in the local part, and no surrounding whitespace. Lowercase because Karakeep stores the address exactly as given and signs in case-sensitively, so a value that differs from the registered account only in case would register a second account. The other three are generated by this platform as 64 lowercase hexadecimal characters (`openssl rand -hex 32`); none belongs to a third party. Recover the first two from the deployed Compose environment (`NEXTAUTH_SECRET`, `MEILI_MASTER_KEY`) and preserve them unchanged. Rotating the session secret signs every browser and extension out; rotating the Meilisearch master key is harmless to data, because the index is `recovery: cache` and Karakeep rebuilds it. Recover the administrator password from the password manager. **It is registered once, not pushed:** Karakeep makes its first registered account the administrator and has no environment seeding, so `roles/karakeep` registers that email with this password on the converge that first starts the stack, with signups opened only while the application is published on 127.0.0.1, and closes them again before the role yields. Nothing resets it afterwards. If it is rotated here, or changed in the interface, the next converge's sign-in probe answers 401, the role counts Karakeep's accounts read-only, finds the existing one, and refuses without ever opening signups; nothing is repaired or registered, so change it back in one place or the other. Karakeep is plain HTTP like every published service here except Vaultwarden, so this password and every session cookie are readable to anything observing LAN traffic.
- Vaultwarden: **no keys at all, and that is the design rather than an omission.** Every other entry above is a credential this platform authors and pushes outward. A password manager is the one service where that must not happen: master passwords are user-owned by construction, the server never learns them, and that zero-knowledge property is the entire reason to run it. So there is nothing here to recover, nothing to preserve unchanged, and `roles/vault_contract` must never grow a key for a master password. `tests/expected/vaultwarden.yml` therefore pins an empty key list — the only one on the platform that an implemented service is allowed — which `CREDENTIAL_FREE_SERVICES` in `tests/policy_support.rb` admits by name and in both directions — a service listed there that later *gains* a key fails as loudly as one that lost its last, so the exemption cannot quietly stop applying. See [The first value this platform deliberately does not own](#the-first-value-this-platform-deliberately-does-not-own) below.
- Managed application users: one list per service, seven in all, each documented below under the variable that holds it and authored in that service's own vault file. Validation requires all seven and refuses any other variable whose name begins with vault_managed_, so a list left behind in a retired single mapping or a misspelt name fails the contract instead of going unread. Identity comparisons trim surrounding whitespace and ignore case. Every list entry needs a non-empty preserved password, must be unique within its service, and must not duplicate that service's primary administrator. Beszel entries also differ from the primary Beszel application user.

### The first value this platform deliberately does not own

Everything above is written on the premise that a credential this platform
cannot state is a gap. Vaultwarden is where that premise stops holding, and it is
worth writing down rather than rediscovering.

**The split is clean.** Ansible owns the door: `SIGNUPS_ALLOWED`,
`INVITATIONS_ALLOWED`, `DOMAIN` and organization policy. Ansible must never own a
master password. There is no route by which one could be pushed and no route by
which one could be read back — the server holds a hash it cannot invert and vault
items encrypted under keys derived from a password it never saw. A vault key here
would not merely be unnecessary; it would mean the platform had broken the
property the service exists to provide.

**There is no `ADMIN_TOKEN` either**, which would otherwise be the one credential
a Vaultwarden deployment does hold. Setting it enables the `/admin` panel, and
anything saved there writes `config.json` into the data directory, which from
then on outranks every environment variable the role renders: the converge would
keep reporting success while the container ignored it. Omitting the token
disables the panel outright, and almost everything it does is something this
repository should own anyway.

`DISABLE_ADMIN_TOKEN` is the door beside it and the more dangerous one — measured
against the pinned image, `DISABLE_ADMIN_TOKEN=true` serves the entire admin
panel with **no authentication at all**, and it is what Vaultwarden's own warning
recommends when it finds an empty token. `roles/vaultwarden` therefore sweeps the
deployed Compose files for both keys and for a service-level `env_file:` that
could carry either, and separately asserts that `config.json` does not exist,
because "the panel is its only writer" is an upstream claim rather than something
this platform can observe. An empty `ADMIN_TOKEN` is refused along with them: on
the pinned release it happens to disable the panel exactly as omitting it does,
but that is a behaviour of the release rather than a property of the setting, and
it still logs a plaintext-token notice.

**What an operator does instead of provisioning, and why the door is open.**
Accounts are created by whoever reaches the registration page, and the person
registering chooses a master password this platform never sees. `SIGNUPS_ALLOWED`
is `true` and stays true: with no admin panel and no SMTP, a closed door leaves a
fresh database with **no route to a first account at all** — nobody to invite
from, and no way to deliver an invitation if there were. The control is not the
setting but the perimeter, and the perimeter is a Compose line rather than a
hope: `services/vaultwarden/compose.yml` publishes the container on
`127.0.0.1:8086` -- the only loopback publication on this platform besides
Beszel's socket proxy -- so nothing off the NAS reaches the listener and
Tailscale Serve is the only route to the registration page. It shipped as a
wildcard in the first cut of the flip, which made this sentence false: `docker
port` reported `0.0.0.0` and `[::]`, and an uninvited registration from a LAN
address succeeded. With the binding in place the registration page is reachable
only from a device already on the tailnet,
and the cost of that — anything joining the tailnet later can register here — is
recorded beside the switch in `inventory/group_vars/all/main.yml`. An account so
created reads nobody else's items; it is still a user on this server.
`INVITATIONS_ALLOWED` remains on for adding a member to an organization, and
with no SMTP that link is passed by hand. Nothing about that flow appears in this guide's
recovery procedures, because there is nothing to recover: a lost master password
is lost, and the household member re-enrols against a vault they can no longer
read. Record master passwords in the household password manager the way any other
personal credential is recorded — never here.

**What is irreplaceable is data, not a credential.** The store under
`{{ nas_docker_root }}/vaultwarden/data` is `recovery: critical`, and with backup
parked that means one copy exists by choice. `rsa_key.pem` beside it signs every
session and token the server issues, so it is the one file in that tree to treat
as secret-bearing in the ordinary sense; `CLAUDE.md`'s security boundary states
the rule, and [incident-history.md](incident-history.md#vaultwarden-socket-proxies-and-beszel_agent)
carries the full nuance, including why the encrypted blobs beside it are not.

`roles/pre_upgrade_backup`, as `roles/vaultwarden` includes it, adds a second copy of that tree
and **does not change the sentence above**. Before a pinned upgrade it stops the
container, copies `db.sqlite3`, the write-ahead log beside it and `rsa_key*` into
`pre-upgrade-backup/` under the same data root, and refuses the upgrade if the
store is not there to copy. That is a rollback path for the one failure #511
recorded — a version bump whose schema migration cannot be undone — and it is on
the same disk, in the same NAS, inside the directory it is a copy of. A drive
failure takes both. It also means `rsa_key.pem` now exists twice under that root,
so the copy is secret-bearing exactly as the original is.

### Managed application-user fields

These lists declare only identities the platform owns. They do not authorize
deleting users outside the lists, and they do not authorize replacing the
password of an existing identity. During migration, recover each existing
identity and matching password from its authoritative source. The examples are
synthetic schema illustrations, not deployable credentials.

The portable vault contract validates bcrypt shape only; it does not attempt a
portable cryptographic password/hash comparison on the Ansible controller. The
service-specific reconciliation authenticates the plaintext password and
compares the stored hash before mutation through the pinned application
interface. A newly created identity immediately authenticates with its vault
password before any later non-secret or privilege repair. A mismatch stops
reconciliation rather than rotating credentials.

#### audiobookshelf managed users

Authored as `vault_managed_audiobookshelf_users` in `inventory/group_vars/all/vault_audiobookshelf.yml`, beside that service's own credentials.
`username` is the login identity; `password` is its preserved clear credential;
`type` is `admin`, `user`, or `guest`; `is_active` must be `true` so every run
can prove the preserved password before reconciliation; and `permissions`
contains `flags`, `librariesAccessible`, and `itemTagsSelected`. `flags` is an
exact subset of the pinned boolean permission fields; the two lists map to the
top-level fields returned by Audiobookshelf 2.36.0. Undeclared expanded flags
remain unchanged. Managed identities cannot duplicate the root administrator.

#### beszel managed users

Authored as `vault_managed_beszel_users` in `inventory/group_vars/all/vault_beszel.yml`, beside that service's own credentials.
`email` is the normalized login identity; `password` is its preserved clear
credential; `role` is `user` or `admin`; and `verified` must be `true`.
Beszel password authentication requires verified users -- read against 0.18.7,
a dated record rather than a claim about the pin in
`services/beszel/compose.yml` -- so an existing unverified identity fails with
credential-migration guidance and is never auto-verified. A managed identity
cannot duplicate either the Beszel superuser or the existing primary application
user.

#### dozzle managed users

Authored as `vault_managed_dozzle_users` in `inventory/group_vars/all/vault_dozzle.yml`, beside that service's own credentials.
`username` is the login identity; `password` is its preserved clear credential;
`password_hash` is the matching 60-character bcrypt value; `email` is either
empty or a syntactically valid address; `name` is the displayed name; `filter`
is the native container filter string; and `roles` is one supported Dozzle role:
`none`, `user`, or `admin`. Never replace one half of the clear-password/hash
pair independently. Before reconciliation, the role opens the existing users
file once in nonblocking mode with no symlink following, validates that opened
descriptor as a regular file, and enforces a 1 MiB read limit. The subsequent
template update uses Ansible's atomic writer with unsafe writes disabled.

#### immich managed users

Authored as `vault_managed_immich_users` in `inventory/group_vars/all/vault_immich.yml`, beside that service's own credentials.
`email` is the normalized login identity; `password` is its preserved clear
credential; `name` is the displayed name; and `quota_size` is a positive integer
of bytes, or `null` for no limit at all. `null` is the only value that lifts the
limit: Immich skips the quota check entirely when it is null. `0` is the
opposite of unlimited -- it rejects every upload of a non-empty file with "Quota
has been exceeded!" -- so the schema refuses it outright rather than documenting
it as a trap, because its only symptom is uploads that silently stop arriving.
The argument spec types this field `raw` rather than `int`, since an argument
spec cannot express "integer or null" and `type: int` rejects an explicit null
before any task runs; the shape is enforced by the managed-user schema filter in
`filter_plugins/vault_managed_user_schema.py` instead.
Administrator status is not part of this allowlist contract.

#### jellyfin managed users

Authored as `vault_managed_jellyfin_users` in `inventory/group_vars/all/vault_jellyfin.yml`, beside that service's own credentials.
`username` is the login identity; `password` is its preserved clear credential;
and `policy` is an exact mapping of declared, supported boolean Jellyfin policy
fields. Reconciliation merges those fields into the complete policy returned by
Jellyfin so required provider IDs and every undeclared field remain unchanged.
Password, provider, credential, token, and server-maintained fields are not part
of the vault policy contract. `IsDisabled: true` is rejected because it would
prevent mandatory password proof on later runs; an already-disabled account
fails authentication with migration guidance and is never enabled before that
proof. Keep administrative access disabled unless a separately reviewed policy
explicitly requires it.

#### komga managed users

Authored as `vault_managed_komga_users` in `inventory/group_vars/all/vault_komga.yml`, beside that service's own credentials.
`email` is the normalized login identity; `password` is its preserved clear
credential; and `roles` is a non-empty unique list drawn from `ADMIN`,
`FILE_DOWNLOAD`, `PAGE_STREAMING`, `KOBO_SYNC`, and `KOREADER_SYNC`. The administrator
identity remains under the separate primary credential contract.

#### paperless_ngx managed users

Authored as `vault_managed_paperless_ngx_users` in `inventory/group_vars/all/vault_paperless_ngx.yml`, beside that service's own credentials.
`username` is the normalized login identity; `password` is its preserved clear
credential; `email` is the account address; `is_active`, `is_staff`, and
`is_superuser` are booleans; and `groups` is a unique list of exact Django group
names, which may be empty. `is_active` must be true because every managed user
must prove its preserved password before reconciliation; disabling a user would
make the next converge unable to perform that proof. The separately managed
Paperless administrator may not appear in this list.

These requirements describe relationships as well as syntax. Do not fabricate
values merely to satisfy the contract.

### Prepare protected external files

Keep the working vault and its password outside the checkout. These variable
names are used throughout this guide; `HOME` remains the user's real home and
is never reassigned.

```sh
export PLATFORM_VAULT_DIR="$HOME/.config/nas-platform"
export PLATFORM_VAULT_FILE="$PLATFORM_VAULT_DIR/vault.yml"
export PLATFORM_VAULT_PASSWORD_FILE="$PLATFORM_VAULT_DIR/vault-password"

prepare_recovery_vault_dir() {
  umask 077
  if [ -L "$PLATFORM_VAULT_DIR" ] || \
     { [ -e "$PLATFORM_VAULT_DIR" ] && [ ! -d "$PLATFORM_VAULT_DIR" ]; }; then
    printf 'STOP: protected directory is a symlink or non-directory: %s\n' \
      "$PLATFORM_VAULT_DIR" >&2
    return 1
  fi
  mkdir -p "$PLATFORM_VAULT_DIR" || return 1
  if [ -L "$PLATFORM_VAULT_DIR" ] || [ ! -d "$PLATFORM_VAULT_DIR" ]; then
    printf 'STOP: protected directory changed during preparation: %s\n' \
      "$PLATFORM_VAULT_DIR" >&2
    return 1
  fi
  chmod 700 "$PLATFORM_VAULT_DIR" || return 1
  platform_vault_dir_check=$(find "$PLATFORM_VAULT_DIR" -prune \
    -type d -perm 0700 -print 2>/dev/null)
  if [ -L "$PLATFORM_VAULT_DIR" ] || \
     [ "$platform_vault_dir_check" != "$PLATFORM_VAULT_DIR" ]; then
    printf 'STOP: protected directory is not a real mode-0700 directory\n' >&2
    unset platform_vault_dir_check
    return 1
  fi
  unset platform_vault_dir_check
  printf 'Protected mode-0700 directory confirmed\n'
}

if ! prepare_recovery_vault_dir; then
  printf 'STOP: protected directory preparation failed; do not continue\n' >&2
fi
unset -f prepare_recovery_vault_dir
```

Refuse to overwrite either artifact. This block reports every conflicting path
without terminating an interactive shell. If it prints `STOP`, inspect and back
up the existing files, then stop this procedure; do not run the creation blocks.

```sh
platform_vault_dir_check=$(find "$PLATFORM_VAULT_DIR" -prune \
  -type d -perm 0700 -print 2>/dev/null)
if [ -L "$PLATFORM_VAULT_DIR" ] || \
   [ "$platform_vault_dir_check" != "$PLATFORM_VAULT_DIR" ]; then
  printf 'STOP: protected directory is not a real mode-0700 directory\n' >&2
elif [ -e "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -e "$PLATFORM_VAULT_FILE" ] || \
   [ -L "$PLATFORM_VAULT_FILE" ]; then
  { [ ! -e "$PLATFORM_VAULT_PASSWORD_FILE" ] && \
    [ ! -L "$PLATFORM_VAULT_PASSWORD_FILE" ]; } || \
    printf 'Existing vault password file: %s\n' "$PLATFORM_VAULT_PASSWORD_FILE" >&2
  { [ ! -e "$PLATFORM_VAULT_FILE" ] && [ ! -L "$PLATFORM_VAULT_FILE" ]; } || \
    printf 'Existing external vault path: %s\n' "$PLATFORM_VAULT_FILE" >&2
  printf 'STOP: refusing to overwrite protected files\n' >&2
else
  printf 'Protected paths are available for new files\n'
fi
unset platform_vault_dir_check
```

Generate a strong, unique password in the password manager, then enter that
password as one line through an editor. Do not supply it on a command line. If
set, `EDITOR` must be a single executable name or path with no arguments; a
multiword value such as `code --wait` is not supported. Use an executable
wrapper when an editor needs arguments. The same rule applies when Ansible Vault
opens the vault editor.

```sh
platform_vault_dir_check=$(find "$PLATFORM_VAULT_DIR" -prune \
  -type d -perm 0700 -print 2>/dev/null)
if [ -L "$PLATFORM_VAULT_DIR" ] || \
   [ "$platform_vault_dir_check" != "$PLATFORM_VAULT_DIR" ]; then
  printf 'STOP: protected directory is not a real mode-0700 directory\n' >&2
elif [ -e "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -e "$PLATFORM_VAULT_FILE" ] || \
   [ -L "$PLATFORM_VAULT_FILE" ]; then
  printf 'STOP: protected path appeared; inspect it before continuing\n' >&2
else
  if [ -n "${EDITOR:-}" ]; then
    vault_editor=$EDITOR
  else
    vault_editor=vi
  fi
  if "$vault_editor" "$PLATFORM_VAULT_PASSWORD_FILE"; then
    chmod 600 "$PLATFORM_VAULT_PASSWORD_FILE"
    password_lines=$(awk 'END { print NR }' "$PLATFORM_VAULT_PASSWORD_FILE")
    if [ "$password_lines" -ne 1 ] || [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
       ! awk 'NR == 1 && length($0) > 0 { valid=1 } END { exit !valid }' \
         "$PLATFORM_VAULT_PASSWORD_FILE"; then
      printf 'STOP: password must be one non-empty line; inspect the protected file\n' >&2
    else
      printf 'Vault password file is ready\n'
    fi
    unset password_lines
  else
    printf 'STOP: editor failed; password file is not ready\n' >&2
  fi
  unset vault_editor
fi
unset platform_vault_dir_check
```

Confirm the password file now exists and the vault still does not. Then create
the external vault directly in encrypted form; the mutation is inside the safe
branch and cannot run when either precondition fails:

```sh
platform_vault_dir_check=$(find "$PLATFORM_VAULT_DIR" -prune \
  -type d -perm 0700 -print 2>/dev/null)
if [ -L "$PLATFORM_VAULT_DIR" ] || \
   [ "$platform_vault_dir_check" != "$PLATFORM_VAULT_DIR" ]; then
  printf 'STOP: protected directory is not a real mode-0700 directory\n' >&2
elif [ ! -f "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ]; then
  printf 'STOP: vault password must be a nonempty regular, non-symlink file\n' >&2
elif [ "$(awk 'END { print NR }' "$PLATFORM_VAULT_PASSWORD_FILE")" -ne 1 ] || \
     ! awk 'NR == 1 && length($0) > 0 { valid=1 } END { exit !valid }' \
       "$PLATFORM_VAULT_PASSWORD_FILE"; then
  printf 'STOP: vault password must be exactly one non-empty line\n' >&2
elif [ -e "$PLATFORM_VAULT_FILE" ] || [ -L "$PLATFORM_VAULT_FILE" ]; then
  printf 'STOP: external vault path already exists: %s\n' "$PLATFORM_VAULT_FILE" >&2
else
  if ansible-vault create \
       --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
       "$PLATFORM_VAULT_FILE"; then
    chmod 600 "$PLATFORM_VAULT_FILE"
  else
    printf 'STOP: encrypted vault creation failed\n' >&2
  fi
fi
unset platform_vault_dir_check
```

Both protected files must remain mode 0600.

In the editor, reproduce the schema and enter only recovered deployed values.
Single-quote YAML scalars by default; represent an apostrophe inside a
single-quoted scalar by doubling it. A bcrypt hash's `$` characters are literal
data and must not be shell-expanded or changed. Enter the OpenSSH private key as
a YAML `|` block and indent every key line beneath it by two spaces.

Remove every sanitized placeholder family before saving: `example-*` values,
addresses under the reserved invalid domain, `replace-with-*` prompts,
repeated-zero hashes, tokens and UUIDs, abbreviated SSH public keys, and dummy
PEM bodies. None is deployed credential material.

## Validate without disclosure

Check only metadata and the encryption header. `ls` is portable across macOS
and GNU/Linux; both files must display as `-rw-------` and the directory as
`drwx------`.

```sh
ls -ld "$PLATFORM_VAULT_DIR"
ls -l "$PLATFORM_VAULT_PASSWORD_FILE" "$PLATFORM_VAULT_FILE"
IFS= read -r vault_header < "$PLATFORM_VAULT_FILE"
case "$vault_header" in
  '$ANSIBLE_VAULT;'*) printf 'Encrypted vault header confirmed\n' ;;
  *) printf 'STOP: vault is not encrypted: %s\n' "$PLATFORM_VAULT_FILE" >&2 ;;
esac
unset vault_header
```

If the header check prints `STOP`, do not continue. Otherwise run the redacted
contract validation from the repository root:

```sh
ansible-playbook validate-vault.yml \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
  -e @"$PLATFORM_VAULT_FILE" \
  -e "platform_vault_file=$PLATFORM_VAULT_FILE"
```

This proves required fields and shapes without printing values. It cannot prove
that an email is the intended fresh identity or recovered deployed identity,
that a password matches its application, that a hash matches its password, or
that a keypair and integration work. Privately review fresh values against the
intended platform identities and integrations; for recovery, review values
against the authoritative deployed sources:

```sh
if [ ! -f "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ -L "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ ! -s "$PLATFORM_VAULT_PASSWORD_FILE" ] || \
   [ ! -f "$PLATFORM_VAULT_FILE" ] || \
   [ -L "$PLATFORM_VAULT_FILE" ]; then
  printf 'STOP: protected vault inputs are unavailable or unsafe\n' >&2
elif ! IFS= read -r platform_vault_header < "$PLATFORM_VAULT_FILE"; then
  printf 'STOP: cannot read external vault header\n' >&2
else
  case "$platform_vault_header" in
    '$ANSIBLE_VAULT;'*)
      ansible-vault edit \
        --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
        "$PLATFORM_VAULT_FILE"
      ;;
    *) printf 'STOP: vault is not confirmed encrypted; editor did not open\n' >&2 ;;
  esac
  unset platform_vault_header
fi
```

## Record and back up the encrypted vault

A SHA-256 of ciphertext is safe to record as the identity of the encrypted
artifact; it is not a checksum of plaintext values. Use the command for the
operator workstation:

macOS:

```sh
shasum -a 256 "$PLATFORM_VAULT_FILE"
```

GNU/Linux:

```sh
sha256sum "$PLATFORM_VAULT_FILE"
```

Back up the encrypted artifact and the vault password separately, with access
controls appropriate to each. The password belongs in the password manager;
loss of every password copy makes the ciphertext unrecoverable. An encrypted
vault is not a backup of application databases or state.

Deployment renders plaintext into protected runtime locations. Treat every one
of them, and all backups that reach them, as secret-bearing even though the
repository vault remains encrypted:

- Service environment files beneath the configured platform runtime directory,
  `services/*/.env`, each mode 0600.
- Dozzle's whole data directory and Beszel's hub private key, in their own
  protected data directories. Dozzle's directory is secret-bearing past the
  protected users file it holds: the platform POSTs a notification dispatcher
  into `/api/notifications/dispatchers`, and Dozzle keeps that dispatcher —
  its `Authorization: Bearer` header included — in the `/data` volume, the
  only writable persistent path the read-only container has, and returns the
  header in cleartext over the same API. What that header carries is the alert
  relay's own shared secret, so a copy of Dozzle's data directory is a copy of
  that secret and the whole directory stays classified here; the relay holds
  the same value in its container environment, alongside the Pushover
  Containers token it needs to deliver. Since #172 the two are different
  credentials: what Dozzle stores and serves back authorizes nothing but a POST
  to the relay, and the delivery credential is not reachable from anything
  Dozzle persists.
- Configuration this platform seeds once and then leaves to the application,
  under the Docker root and mode 0600: SABnzbd's `sabnzbd/config/sabnzbd.ini`
  carries the administrator username, the administrator password, the API key
  and, in its `[servers]` section, the Usenet provider's username and password.
  SABnzbd writes that password back out decoded, so it is cleartext in the file
  whatever characters it contains, verified against the pinned 5.1.2 image. The
  same file's `logs/sabnzbd.log` carries it too whenever SABnzbd's log level is
  set to Debug, because its request log prints every API parameter; treat a
  debug-level log directory as secret-bearing and do not attach one to an issue; `radarr/config/config.xml`, `sonarr/config/config.xml` and
  `prowlarr/config/config.xml` carry their API keys; Bazarr's
  `bazarr/config/config/config.yaml` carries its API key and administrator
  identity.
- Bindery's configuration root, which belongs in this class rather than merely
  in the `critical` recovery class it already carries: it stores every
  credential it holds — its own API key, the Prowlarr and indexer keys,
  download-client passwords, the session signing secret and the Audiobookshelf
  API key the platform mints for its post-import library scan — in plaintext
  inside its SQLite database, and its pre-upgrade backup is a whole-database
  copy written beside it under `backups/` at mode 0600. That Audiobookshelf key
  never expires and cannot be read back from either side, so a leaked copy of
  this directory is revoked in Audiobookshelf's own API-key list rather than
  rotated: delete the key named `bindery` there and the next converge mints and
  pushes a replacement.
- Kapowarr's configuration root, for the same reason as Bindery's: its SQLite
  database stores the ComicVine API key in clear, beside the administrator
  identity hashed with a per-install salt and the application's own API key.
  Before each pinned upgrade `roles/pre_upgrade_backup`, as Kapowarr includes it, stops
  the container and copies that database into `pre-upgrade-backup/` under the
  same root at mode 0600 inside a 0700 directory (#671). That copy carries the
  same credentials and is secret-bearing wherever it is copied to next; it is a
  rollback path for a one-way migration on the same disk, not a backup.
- Trailarr's `/config/.env`, which belongs in this class rather than merely in
  the `critical` recovery class its configuration root already carries: the
  application writes its own API key into that file on every boot, in clear, and
  a login changed in the web interface adds the administrator name and bcrypt
  hash beside it. The platform owns the file and keeps it at mode 0600.
- Seerr's `settings.json` and the `settings.old.json` it keeps beside it, both
  written mode 0644 in its configuration root. They hold the Seerr API key, the
  Jellyfin token Seerr minted for itself at bootstrap, the session secret, the
  VAPID private key, and once reconciled the Radarr and Sonarr keys and the
  Pushover user key and Media application token. The user key is not Seerr's
  own: it is the one every Pushover application on this platform delivers to,
  so a read of either file pairs it with a token that sends to the household's
  devices (see the Pushover entry above). The Jellyfin token is the one worth naming: Seerr's access to
  Jellyfin survives independently of the Jellyfin administrator password and is
  not revoked by rotating it.
- Karakeep's `db.db` in its data root, which belongs in this class rather than
  merely in the `critical` recovery class that root already carries: it holds
  every account's bcrypt password hash (`$2a$`), which is what an offline guess
  is made against. It does not hold usable API keys: a key has the form
  `ak2_<keyId>_<secret>`, and the `apiKey` table keeps only the key ID and a
  base64 SHA-256 hash of the 128-bit secret. A raw byte search of `db.db` and its
  `-wal` for a live key's secret found nothing, measured against 0.33.2. It does
  hold sessions: since 0.34 (better-auth) every sign-in writes a `session` row
  with its token in clear, valid for 30 days. The cookie carries that token signed
  with the `NEXTAUTH_SECRET` in the service's `.env`, so a copy of the database
  alone mints no login, but a copy of both does; that is read from the source,
  not measured. The role signs its own sessions out after each probe. The archived
  pages, assets and screenshots beside it, and the Meilisearch index in its own
  root, are user data rather than credentials; a page archived from behind a
  login can still show whatever that page showed. Before each pinned upgrade
  `roles/pre_upgrade_backup`, as Karakeep includes it, stops the application
  container and copies `db.db`, any journal beside it and `queue.db` into
  `pre-upgrade-backup/` under the same data root at mode 0600 inside a 0700
  directory (#826). That copy carries the same hashes and is secret-bearing
  wherever it is copied to next; it is a rollback path for a one-way migration
  on the same disk, not a backup.
- Jellyfin's `data/jellyfin.db` in its configuration root, which belongs in
  this class rather than merely in the `critical` recovery class that root
  already carries: it holds every account's password hash, and the API keys and
  device session tokens -- the platform's own, Seerr's and every client's --
  stored in clear, so a copy authenticates as those sessions without a guess.
  That is read from Jellyfin's schema, not measured against the pinned image.
  Before each pinned upgrade `roles/pre_upgrade_backup`, as Jellyfin includes
  it, stops the container and copies `jellyfin.db` and any journal beside it
  into `data/pre-upgrade-backup/` at mode 0600 inside a 0700 directory, because
  Jellyfin deletes its own pre-migration copy once a migration succeeds. That
  copy is exactly as secret-bearing wherever it is copied to next; it is a
  rollback path for a one-way migration on the same disk, not a backup, and it
  does not carry the XML configuration under `config/`.
- The PostgreSQL dumps Nextcloud and Paperless-ngx take before each pinned
  upgrade (#826). `roles/pre_upgrade_backup`'s pg_dump entry stops the
  application, and the database container, still running, writes
  `pre-upgrade-backup/database.sql.gz` beside its cluster -- under
  `nextcloud/postgres` and `paperless-ngx/postgres` on the host -- root-owned at
  mode 0600 inside a 0700 directory, replacing the previous one only once the
  new dump has completed. Each is the whole database: every account's password
  hash, Nextcloud's app passwords and share tokens, Paperless's mail account
  passwords and the OCR text of every document. Treat a dump as secret-bearing
  wherever it is copied to next. The dump connects with the `POSTGRES_*` values
  the database container already holds, so it adds no vault key. Like the copies
  above it is a rollback path on the same disk, not a backup.
- Nextcloud's `pre-upgrade-backup/code.tar.gz` beside that dump (#884):
  everything in its data root except `data/`, taken in the same stopped window
  so the older image can start again. That includes `config.php`, and
  with it the database password, the instance `secret`, `passwordsalt` and the
  cache password in clear. The archive is root-owned 0600 in the same 0700
  directory, one generation, and is exactly as secret-bearing as `config.php`
  wherever it is copied to next.
- Whatever the applications and their databases then retain in their own
  data and configuration.
- On a NAS running the unattended poller, the deploy account's home. See
  [Production auto-deployment inputs](#production-auto-deployment-inputs).

## Preparation and validation handoff

The external vault is ready for the disposable proof only after its permissions
and header pass, the redacted contract validation succeeds, the private review
confirms the intended fresh values or recovered deployed values as applicable,
and both protected inputs are backed up as described above. Operators following
the Mac walkthrough should now return to [step 3, Run the complete fresh
proof](getting-started-mac.md#3-run-the-complete-fresh-proof).

## Run the complete Mac proof

Before production use, complete the disposable Mac proof and its manual review,
starting at
[step 3 of the Mac walkthrough](getting-started-mac.md#3-run-the-complete-fresh-proof).
The complete fresh-proof command is:

```sh
tests/mac/run.sh \
  --lane fresh \
  --vault-file "$PLATFORM_VAULT_FILE" \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE"
```

Do not continue to NAS installation until the complete proof and its review
pass.

## Install reviewed vault for NAS

Only after validation, private review, and the complete proof pass, author the
reviewed credentials into the repository. The deployment vault lives there and
is committed: the NAS poller converges a released revision from a checkout, so a
credential that is not in the checkout is not deployed.

**The destination is not one file.** The repository carries one encrypted file
per service under `inventory/group_vars/all/`, plus one for each third-party
account, and which key belongs in which file is the rule
[Add a new secret](#add-a-new-secret) already states: a key listed under
vault_keys in `tests/expected/<service>.yml` belongs in that service's
`inventory/group_vars/all/vault_<role>.yml` together with its managed-user list,
the Pushover user key and its five application tokens in
`inventory/group_vars/all/vault_pushover.yml`, and the healthchecks.io pair in
`inventory/group_vars/all/vault_healthchecks.yml`.

**Nothing is installed at `inventory/group_vars/all/vault.yml`.** That
single-file path is retired, and `tests/policy_vault_test.rb` fails on a
committed one: every key already has a per-service home, so a tracked copy there
could only duplicate those keys, and Ansible reports no such duplicate — the
file loaded later wins, silently. An untracked copy at that path is no better
for the same reason, because the per-service files are in the checkout either
way. Confirm the path is clear before authoring anything, and move rather than
merge if it is not:

```sh
if [ -e inventory/group_vars/all/vault.yml ] || \
   [ -L inventory/group_vars/all/vault.yml ]; then
  printf 'STOP: retired single-file vault competes with the per-service files: %s\n' \
    inventory/group_vars/all/vault.yml >&2
fi
```

The reviewed external vault is not installed either. It stays at
`$PLATFORM_VAULT_FILE`, backed up as recorded above, and remains the authoring
and proof artifact: the Mac lane's `--vault-file` and the redacted validation's
`-e @"$PLATFORM_VAULT_FILE"` read it directly, which is why a single external
file remains valid while a second copy inside `group_vars` is not. The
repository copy is authored from it one service at a time, through the encrypted
editor:

```sh
ansible-vault edit \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
  inventory/group_vars/all/vault_<role>.yml
```

A brand-new platform has a brand-new vault password, which is not the password
the committed files were encrypted under, so that editor cannot open them.
Replace each file instead: remove the one the checkout carries and create it
again under the new password, the same `ansible-vault create` that
[Add a new secret](#add-a-new-secret) gives a service with no vault file yet.
Nothing is lost that the reviewed vault does not already hold.

```sh
rm inventory/group_vars/all/vault_<role>.yml
ansible-vault create \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
  inventory/group_vars/all/vault_<role>.yml
```

Move each value from the reviewed vault's own editor into the service file's.
Do not decrypt either vault onto disk, into a terminal, or through a shell
command to do it. Authoring the files one at a time is what the split costs
today: the starter generator still writes a single plaintext file, so the
distribution is the operator's to make.

When every file has been authored, confirm each is encrypted and that the
working tree holds only those files. The loop prints one line per file and
nothing on stderr when they all pass, and `git status` is where an untracked
single-file vault would appear:

```sh
for platform_vault_path in inventory/group_vars/all/vault_*.yml; do
  IFS= read -r platform_vault_header < "$platform_vault_path"
  case "$platform_vault_header" in
    '$ANSIBLE_VAULT;'*) printf 'encrypted: %s\n' "$platform_vault_path" ;;
    *) printf 'STOP: not encrypted: %s\n' "$platform_vault_path" >&2 ;;
  esac
done
unset platform_vault_header
unset platform_vault_path
git status --short inventory/group_vars/all/
```

Then validate the whole credential set through an inventory, which is what binds
group_vars to the play, and run the vault check the policy gate runs:

```sh
ansible-playbook -i inventory/local.yml validate-vault.yml \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE"
ruby tests/policy_vault_test.rb
```

Commit the per-service encrypted files. They are the one vault artifact that
belongs in the repository, and committing them is what keeps automatic
deployment and configured acquisition from being mutually exclusive; their
ciphertext discloses nothing, for the reason this guide opens with. Git
materializes them at the mode it preserves, which is correct for ciphertext,
while owner-only mode 0600 stays the rule for the external vault and the
password file that are never committed. Never commit the vault password, a
plaintext or decrypted vault, rendered environment files, plaintext credentials,
application or database configuration containing secrets, or secret-bearing
logs. For an existing-deployment recovery, `generate-secrets.yml` remains
forbidden.

## Add a new secret

Adding ciphertext to the vault is not enough. A new secret is a coordinated
schema, consumer, generation, test, and documentation change. Update the full
contract before editing the encrypted value:

- Add the field and safe placeholder to
  `inventory/group_vars/all/vault.yml.example`.
- Declare it in `roles/vault_contract/meta/argument_specs.yml`, add it to the
  mapping `roles/vault_contract/tasks/main.yml` hands the shape filter, and give
  it a rule in `filter_plugins/vault_credential_schema.py`. The role and the rule
  table must agree: a credential in one but not the other is reported as a schema
  violation rather than validated.
- Wire it through the consuming role's `meta/argument_specs.yml`, templates,
  and tasks. Update the service contract and policy tests that prove the value
  reaches its intended protected destination without disclosure.
- When fresh-platform generation supports the value, update
  `generate-secrets.yml`, `templates/vault-plain.yml.j2`, and
  `tests/generate-ephemeral-vault.sh`. Keep those generator, template, and
  ephemeral-vault changes together so a newly generated platform satisfies the
  same contract.
- Update `docs/secrets.md` with the value's source, format, relationships,
  recovery rule, and any applicable generation recipe.

After the schema and consumer changes are complete, edit the owning service's
encrypted vault in place. A key listed under vault_keys in
`tests/expected/<service>.yml` lives in
`inventory/group_vars/all/vault_<role>.yml`, and so does that service's
managed-user list. A key that belongs to a third-party account rather than to a
service lives in a file of its own named for that account: the Pushover user key
and application tokens in `inventory/group_vars/all/vault_pushover.yml`, the
healthchecks.io pair in `inventory/group_vars/all/vault_healthchecks.yml`. A new
such name is added beside theirs to the exceptions `tests/policy_vault_test.rb`
admits, because every other file there must name a service role. A service or
account with no vault file yet gets one
with `ansible-vault create` under the same password:

```sh
ansible-vault edit \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
  inventory/group_vars/all/vault_<role>.yml
```

Add the value as safely quoted YAML: single-quote text scalars by default,
double any apostrophe inside a single-quoted scalar, preserve literal `$`
characters, and use an indented `|` block for multiline private keys. An
existing integration must recover its deployed value from the authoritative
source. A genuinely new integration may use the applicable recipe in
[Individual secret recipes](#individual-secret-recipes); do not regenerate an
existing credential merely because the schema is new.

Run the redacted contract validation and policy suite after the edit:

```sh
ansible-playbook -i inventory/local.yml validate-vault.yml \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE"
tests/validate-policy.sh
```

Privately verify that the consumer works with the intended integration. Commit
only the encrypted vault file you edited, along with its schema,
consumer, test, and documentation changes. Never commit a plaintext vault,
password file, generated secret, rendered secret-bearing file, or secret log.

## Use the vault

Keep the controller vault password outside the repository, whether the
controller is a workstation or the NAS itself.

Never decrypt a vault onto disk.

The repository vault is several files under one password in
`inventory/group_vars/all/`: one file per service holds that service's own
keys and its managed-user list, and the Pushover user key and the five
application tokens that Beszel, Dozzle, the deployment reports, the poller, the image prune and Seerr read
have a file of their own, as does the healthchecks.io pair the deployment
poller reports to.
`group_vars` loads and decrypts all of them, and roles read credentials by
variable name, so which file a key sits in changes nothing a play sees. A key
defined in two files is not an error Ansible reports: the file loaded later
wins, so keep each key in exactly one. An external single-file vault, as the
Mac proof and a fresh generator run use, remains valid.

### Workstation controller

The workstation is the Ansible controller: it opens and decrypts the vault
locally, then sends only the required rendered configuration over the managed
connection. The NAS does not need the vault password file.

Use the encrypted editor for safe changes:

```sh
ansible-vault edit \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE" \
  inventory/group_vars/all/vault_<role>.yml
```

Export the target address and SSH user, then run a remote check. Review the
diff carefully before applying it. `nasadmin` matches the installation-guide
example; replace it with the operator's actual NAS SSH account when different:

```sh
export PLATFORM_NAS_ADDRESS='nas.example.internal'
export PLATFORM_NAS_USER='nasadmin'
export PLATFORM_PUBLIC_HOST='nas.example.ts.net'
ansible-playbook -i inventory/remote.yml site.yml \
  --check --diff \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE"
```

After the check and diff are approved, apply the same playbook without
`--check` or `--diff`:

```sh
ansible-playbook -i inventory/remote.yml site.yml \
  --vault-password-file "$PLATFORM_VAULT_PASSWORD_FILE"
```

As an interactive alternative, omit the password-file option and let Ansible
prompt for the vault password. Do not combine the two password methods:

```sh
ansible-playbook -i inventory/remote.yml site.yml \
  --check --diff --ask-vault-pass
```

### NAS-local controller

For local execution, the NAS is the Ansible controller. The recommended
one-off workflow is interactive: the NAS receives the vault password at the
prompt and does not need to store it. Set the platform address used by the
roles, then check and review the local run:

```sh
export PLATFORM_NAS_ADDRESS='nas.example.internal'
export PLATFORM_PUBLIC_HOST='nas.example.ts.net'
ansible-playbook -i inventory/local.yml site.yml \
  --check --diff --ask-vault-pass
```

After review, apply without the check and diff flags:

```sh
ansible-playbook -i inventory/local.yml site.yml --ask-vault-pass
```

For unattended runs, use either a mode-0600 regular, non-symlink password file
or an executable password-manager provider, always outside the repository.
Keep its containing directory mode 0700. If a password is stored on the NAS,
both the NAS account that owns it and root can decrypt the vault; restrict and
audit those accounts accordingly. Use the provider with
`--vault-password-file` only after that storage and access decision has been
reviewed. Do not transfer a password through a shell command or write it with
`echo`.

### Production auto-deployment inputs

The NAS poller requires the vault password provider at
`$HOME/.config/nas-platform/vault-password`. It lives outside the controller
checkout because it is never committed, and the poller rewrites that checkout on
every deployment. It is never logged. The containing
`$HOME/.config/nas-platform` directory must be mode `0700`.

The encrypted vault needs no copy there. It is committed, so `git checkout` of
the candidate revision puts that revision's own vault in the checkout and
`group_vars` loads it. A second copy passed from outside as extra vars would
outrank `group_vars`, so a stale one would silently shadow the revision being
deployed while every play still reported success.

The password input must be a mode-0600 regular, non-symlink file owned by the
dedicated deployment account. It may be the protected one-line password file
used during bootstrap. Do not pass it through argv, an environment variable,
cron source, or notification. The installer validates the path before
activation, and the poller reads it only for the local
Ansible runs described in the
[physical NAS walkthrough](getting-started-nas.md#automatic-deployment-from-the-nas).

Installing the poller therefore moves the root of trust onto the NAS. Until
then, a NAS-local run can take the password at the prompt and store nothing; a
workstation run keeps the password on the workstation. Afterwards the password
is a file on the NAS, and the vault it opens is committed and travels with the
checkout the poller maintains, so the deploy account and root can read every
credential the platform has. Nothing else has to be compromised first.

More files in the same directory are secret-bearing. The installer renders one
protected curl config per Pushover application for the poller,
`$HOME/.config/nas-platform/pushover-alerts.curl` and `pushover-deployments.curl`,
and another pair for the weekly image prune, `pushover-prune-alerts.curl` and
`pushover-prune-containers.curl`. Each is mode 0600, is rendered under `no_log`,
and carries the Pushover user key and exactly one application's token, so the
scripts' command lines hold only the message. The prune's are separate paths on
purpose: one path written by two roles would have each role claim the other's
change on every converge. Nothing renders `ntfy.curl` or `ntfy-prune.curl`
any more; copies an earlier release left in that directory are the operator's
to delete. Alongside the Pushover configs,
`image-prune.json` is non-secret configuration and `deployer.json` no longer
is: since #606 it carries the two healthchecks.io ping URLs, whose path tokens
are those checks' whole authentication. It is mode 0600 like the curl configs,
and the task that renders it sets `no_log`.

The sibling `$HOME/.local/share/nas-platform` tree is mode 0700 and holds the
controller checkout, the deployment state, and the mode-0600 attempt and prune
logs. Those logs are written without credentials, because the tasks that handle
a credential set `no_log` and the vault password reaches Ansible as a path
rather than a value.

**Exclude this account's home from ordinary backups.** A routine backup of the
deploy account captures `vault-password`, and the ciphertext it opens is already
in every clone of the repository. If the home must be backed up, protect that
backup exactly as the password-manager entry is protected, and treat its
retention and access list as part of the vault password's own.

### Continuous integration vault secret

CI holds a copy of the vault password. It is the `ANSIBLE_VAULT_PASSWORD`
repository secret, and the `vault` job in `.github/workflows/ci.yml` is its only
reader: the job writes it to a file under `$RUNNER_TEMP` under `umask 077`, then
runs the poller's own command against the committed encrypted vault.

```sh
gh secret set ANSIBLE_VAULT_PASSWORD < "$PLATFORM_VAULT_PASSWORD_FILE"
```

`gh secret set` sends the file's bytes unchanged, and `ansible-vault` strips
surrounding whitespace from a password file, so the one-line file created above
transfers as-is and a trailing blank line changes nothing. Nothing in this guide
requires that shape: the checks around `PLATFORM_VAULT_PASSWORD_FILE` test only
that it exists, is a regular file and is non-empty, and
["Use the vault"](#use-the-vault) shows how to pass it rather than checking it.
What a *second* line of content would do is change the password — the whole
stripped file is the secret, not its first line — which is measured: the same
vault that opens under `secretpw\n` and `secretpw\n\n` is refused under
`secretpw\nsecond\n`.

What the job buys is that the artifact is *parsed* before a deployment meets it.
Nothing else in this repository opens the vault: `tests/policy_vault_test.rb`
asserts only that the file still carries a `$ANSIBLE_VAULT;` header, which needs
no password. That left two ways to merge a vault the NAS cannot use — an
unparseable file and a missing required key — and both shipped, the first as a
single unterminated `'` that failed the poller's very first play on every
five-minute tick until a human read the log.

The tradeoff is that the password now exists in a place neither the operator nor
the NAS controls end to end. Three properties bound it, and each is asserted by
`tests/ci/workflow_test.rb` rather than merely intended:

- The workflow triggers on `pull_request`, never `pull_request_target`. The
  latter runs with the base repository's secrets against a head the pull request
  author supplies, which would hand this secret to anyone able to open one.
- The secret reaches the job as step-level `env` and the password file is
  written under `$RUNNER_TEMP`, never into the checkout, so it cannot be
  committed by a later step or uploaded as an artifact.
- An absent or empty secret **fails** the job by name. It does not skip: a
  skipped job is a green run that decrypted nothing, which is the state this job
  exists to end.

A pull request from a fork carries no secret and therefore reds this job, and
that cost is wider than "a fork pull request that edits the vault". Routing
selects `vault` for the committed vault file *and* for every path no lane
claims, because an unmapped path falls open to every job. Measured with
`ruby tests/ci/classify_changes.rb --files <path>`: `site.yml`, `ansible.cfg`,
`inventory/group_vars/all/main.yml`, `tests/integration.sh`, `validate-vault.yml`,
`roles/vault_contract/`, `roles/host_prep/` and any unmapped file under
`.github/` all set `vault=true`. So a fork pull request that edits `site.yml`
reds `vault` and, because `validate` needs it, reds the run. A path a lane does
claim leaves the job off — `roles/jellyfin/`, `services/*/compose.yml`,
`tests/policy_test.rb`, `docs/secrets.md`, `README.md`. Accepted deliberately:
the alternative is the skip this rule exists to refuse.

Anyone who can dispatch a workflow in this repository can reach what the secret
decrypts, so treat a suspected disclosure exactly as a lost password: re-key.
The boundary below applies unchanged, and the CI secret is one of the copies a
rotation has to cover.

## Vault password rotation boundary

Do not rekey one vault artifact ad hoc. Password rotation requires a separately
reviewed procedure that covers every operational encrypted-vault copy, the
password-provider cutover, validation, backup, and rollback. Retain the old
password until every copy and provider has completed that procedure
successfully. A partial rotation can leave operators or automation unable to
open the vault, so this guide intentionally provides no command recipe.
