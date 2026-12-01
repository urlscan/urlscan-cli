## urlscan pro livescan dom

Get DOM of a live scan

```
urlscan pro livescan dom [flags]
```

### Examples

```
  urlscan pro livescan dom <scan-id> -s <scanner-id>
  echo <scan-id> | urlscan pro livescan dom - -s <scanner-id>
```

### Options

```
  -f, --force[=true|false]   Force overwrite an existing file
  -h, --help[=true|false]    help for dom
  -o, --output string        Output file name (default <uuid>)
  -s, --scanner-id string    ID of the scanner (required)
```

### SEE ALSO

* [urlscan pro livescan](urlscan_pro_livescan.md)	 - Livescan sub-commands

