# Dev Toolkit

A small collection of shell utilities and setup notes for Linux developers.

## Contents

| Path | Purpose |
|---|---|
| `scripts/ip-info.sh` | Prints the public IP address using curl |
| `scripts/port-scan.sh` | Runs an Nmap scan against localhost |
| `guides/setup.md` | Initial developer-tool setup notes |

## Requirements

- Bash
- `curl` for the IP information script
- `nmap` for the localhost port-scan script
- Linux or a compatible shell environment

## Usage

Run scripts from the repository root:

```bash
bash scripts/ip-info.sh
bash scripts/port-scan.sh
```

The IP information script contacts the external service at `ifconfig.me`; your public IP address is therefore disclosed to that service.

The port-scan script targets `localhost`. Only scan systems and networks you own or have explicit permission to assess. Do not modify the target to scan third-party systems without authorization.

## Limitations

This repository is a small utility collection, not a maintained security suite. Review scripts before running them, verify external services independently, and do not run commands with elevated privileges unless you understand why they are required.

## Contributing

Keep scripts short, explain dependencies, quote shell variables, check command failures, and document network requests and data exposure. Test changes on a disposable environment.

## License

No license file is currently documented in this repository. Until a license is added by the copyright holder, do not assume the contents are licensed for reuse or redistribution.
