### Fixes

- `polaris catalogs create` no longer requires `--catalog-uri` for `hadoop` connections, matching
  the server, which ignores `uri` for `HADOOP` connections. This also lets `polaris setup apply`
  recreate an exported `HADOOP` catalog that has no `uri`. Servers older than 1.10.0 still require
  `uri` for `HADOOP` connections, so pass `--catalog-uri` when targeting them. For `iceberg-rest`
  connections, the CLI now requires `--catalog-uri` up front instead of sending a request that the
  server rejects.
