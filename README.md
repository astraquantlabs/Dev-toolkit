# Dev Toolkit

A small collection of shell utilities and setup notes for everyday developer workflows.

## Repository contents

| Path | Purpose |
|---|---|
| [scripts/ip-info.sh](scripts/ip-info.sh) | Displays the public IP address returned by the configured IP-information service |
| [scripts/port-scan.sh](scripts/port-scan.sh) | Runs an Nmap scan against localhost only |
| [guides/setup.md](guides/setup.md) | Basic developer environment setup notes |

## Requirements

- Bash
- `curl` for the IP information script
- Nmap for the localhost port-scan script
- A Linux-like shell environment

Install dependencies using your operating system's trusted package manager. Review each script before running it.

## Usage

Run a script from the repository root:

```bash
bash scripts/ip-info.sh
bash scripts/port-scan.sh
```

The port-scan script is intentionally scoped to localhost. Do not modify it to scan networks or systems unless you own them or have explicit authorization to assess them.

## Safety and privacy

- The IP-information script sends a request to an external service; review that service's privacy policy if this matters to your use case.
- Network diagnostic output can reveal details about your device or services. Do not publish it without reviewing it.
- Scripts are provided as learning examples. Inspect commands and dependencies before execution.

## Contributing

Keep scripts narrowly scoped, quote shell variables, handle command failures, and document external network requests. Include a safe test or reproducible verification command for behavior changes.

## License

See the repository's license file.
