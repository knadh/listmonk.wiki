# Configuration
Run `./listmonk --new-config` to generate a new sample configuration file, `config.toml`.

## Environment variables
Config keys in config.toml can also be provided to listmonk as environment variables prefixed by `LISTMONK_` and periods are replaced by `__` (double underscore). Example:
```
LISTMONK_db__host = "localhost"
LISTMONK_db__password = "xxxx"