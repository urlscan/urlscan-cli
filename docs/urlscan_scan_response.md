## urlscan scan response

Get a response by SHA256 file hash

```
urlscan scan response <file-hash> [flags]
```

### Examples

```
  urlscan scan response <file-hash>
  echo "<file-hash>" | urlscan scan response -
```

### Options

```
  -P, --directory-prefix string   Set directory prefix where file will be saved (default ".")
  -f, --force[=true|false]        Force overwrite an existing file
  -h, --help[=true|false]         help for response
  -o, --output string             Output file name (default <file-hash>)
```

### SEE ALSO

* [urlscan scan](urlscan_scan.md)	 - Scan sub-commands

