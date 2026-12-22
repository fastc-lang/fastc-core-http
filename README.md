# fastc-core-http has moved

**This package now lives in [fastc-lang/fastc-core](https://github.com/fastc-lang/fastc-core/tree/main/packages/http), in the directory `packages/http`**, with its full git history. Its code, issues, pull requests, CI and releases are there.

Add it from there:

```bash
fastc add https://github.com/fastc-lang/fastc-core --path packages/http --name fastc_core_http
```

`--path` needs fastC main (unreleased, milestone 2.0). With fastC 1.5 or earlier, clone fastc-core and use a path dependency: `fastc_core_http = { path = "../fastc-core/packages/http" }`.

This repository is no longer maintained and will be removed. A `fastc.toml` or `fastc.lock` entry that points at it stops working then: add the package again from fastc-core.

## License

MIT, see [LICENSE](LICENSE).
