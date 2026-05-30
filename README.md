# ShellScripting

A small collection containing `aws-resources-list.sh` — a Bash script to list common AWS resources for quick inspection or inventory.

## Overview

The script queries AWS (via the AWS CLI) for common resources and prints the results to stdout. It's intended as a lightweight utility for developers and operators.

## Prerequisites

- Bash (or a POSIX-compatible shell)
- AWS CLI v2 configured with valid credentials and a default region
- `jq` (optional) for prettier JSON output and filtering

Configure credentials with:

```bash
aws configure
```

## Usage

Run the script from the repository root:

```bash
bash aws-resources-list.sh
```

Save output to a file:

```bash
bash aws-resources-list.sh > aws-resources.json
```

If the script accepts a region argument, you can pass it as the first parameter (e.g., `us-east-1`). Check the script header or help output for supported flags.

## Example

Pretty-print JSON output with `jq`:

```bash
bash aws-resources-list.sh | jq '.'
```

## Output

The script outputs JSON or plain text depending on how it was implemented. Use `jq` to parse and extract fields if JSON is returned.

## Contributing

- Open issues for bugs or feature requests.
- Submit pull requests with clear descriptions and tests where applicable.



