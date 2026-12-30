# tap-constrafor

`tap-constrafor` is a Singer tap for the [Constrafor](https://www.constrafor.com/) API.

## Installation

```bash
pipx install tap-constrafor
```

## Configuration

```bash
tap-constrafor --about
```

### Config options

| Setting | Required | Description |
|---------|----------|-------------|
| `api_key` | Yes | Constrafor API key (sent as `Authorization: Api-Key …`) |
| `is_sandbox` | No | Use Constrafor sandbox API |
| `start_date` | No | Earliest record date for incremental sync |

## Usage

```bash
tap-constrafor --version
tap-constrafor --help
tap-constrafor --config CONFIG --discover > ./catalog.json
```

Both `insurance_policy` and `insurance_policy_detail` expose the policy-level
`effective_date` as a nullable date (`YYYY-MM-DD`). It is read-only in Constrafor
and is separate from the insurance request's `start_date` and the policy's
`created_at` timestamp. Refresh discovery and select the field for existing
integrations to include it in sync output.

## Development

```bash
pipx install poetry
poetry install
hotglue-smoke-test run
```
