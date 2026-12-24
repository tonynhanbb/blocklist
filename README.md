# blocklist

Custom DNS blocklist compiled with `@adguard/hostlist-compiler` for AdGuard Home.

## AdGuard Home URL

```text
https://raw.githubusercontent.com/tonynhanbb/blocklist/main/filter.txt
```

## Structure

- `configuration.json`: Compiler config (metadata, filter sources, transformations).
- `sources/custom-block.txt`: Custom blocked domains (`||example.com^`).
- `sources/custom-allow.txt`: Custom whitelisted domains (`@@||example.com^`).
- `.github/workflows/build.yml`: Automatically compiles `filter.txt` on push and every 6 hours.
- `filter.txt`: Compiled AdGuard DNS filter output.

## Adding External Lists

Add more entries to `sources` in `configuration.json`, for example:

```json
{
  "name": "AdGuard DNS filter",
  "source": "https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt",
  "type": "adblock"
}
```
