# Dev Toolkit

A small collection of developer utilities, scripts, and setup notes.

> **Project status:** Early-stage collection. Review each script before running it; the repository is not a packaged or production-ready toolkit.

## Current contents

### Public IP lookup

The current README documents a simple public-IP lookup using the `curl` command-line client:

```sh
curl https://ifconfig.me
```

This sends a request to an external service. Do not use it when your network policy prohibits external IP lookup services.

## Roadmap

- Add a clear directory structure and document each script's purpose.
- Add prerequisites and supported operating systems for every utility.
- Add safe input validation and error handling.
- Add tests for scripts that perform parsing or system operations.
- Document external services and the data each script sends.

## Safe use

- Read scripts before executing them.
- Do not run scripts with elevated privileges unless the code and need have been reviewed.
- Do not use network utilities against systems or networks without authorization.
- Keep credentials and personal data out of commits and issue reports.

## Contributing

Small documentation fixes and focused, tested utility improvements are welcome. Include reproduction steps and expected behavior in bug reports.

## License

See the repository's LICENSE, if present.
