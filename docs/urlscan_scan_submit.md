## urlscan scan submit

Submit a URL to scan

```
urlscan scan submit <url> [flags]
```

### Examples

```
  urlscan scan submit <url>...
  echo "<url>" | urlscan scan submit -
```

### Options

```
  -c, --country string            Specify which country the scan should be performed from (2-Letter ISO-3166-1 alpha-2 country
  -a, --customagent string        Override User-Agent for this scan
      --dom[=true|false]          Download only the DOM contents (overrides wait)
      --download[=true|false]     Download screenshot and DOM contents (overrides wait/dom/screenshot)
  -f, --force[=true|false]        Force overwrite an existing file
  -h, --help[=true|false]         help for submit
  -m, --max-wait int              Maximum wait time per scan in seconds (default 60)
  -o, --overrideSafety string     If set to any value, this will disable reclassification of URLs with potential PII in them
      --refang[=true|false]       Refang an input (convert '[.]' back to '.' and so on)
  -r, --referer string            Override HTTP referer for this scan
      --screenshot[=true|false]   Download only the screenshot (overrides wait)
  -t, --tags stringArray          User-defined tags to annotate this scan
  -v, --visibility string         One of public, unlisted, private
  -w, --wait[=true|false]         Wait for the scan(s) to finish
```

### SEE ALSO

* [urlscan scan](urlscan_scan.md)	 - Scan sub-commands

