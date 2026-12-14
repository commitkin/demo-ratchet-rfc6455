# Ratchet RFC6455 server handshake compatibility trial

[Commitkin](https://www.commitkin.com) runs this focused downstream test for maintainers comparing the [Guzzle PSR-7 change](https://github.com/commitkin/demo-guzzle-psr7) from [guzzle/psr7#672](https://github.com/guzzle/psr7/pull/672). This is an independent historical replay.

The [Ratchet 0.4.1 source](https://github.com/ratchetphp/RFC6455/tree/9b05f371219cbaf9748b505f139617dd0715592b), PHPUnit configuration, bootstrap and entire ServerNegotiatorTest file are unchanged. One test parses a plain in-memory request without an Upgrade header. It expects a 426 response advertising WebSocket version 13. No socket or application server is involved.

```
vendor/bin/phpunit --filter testNoUpgradeRequested tests/unit/Handshake/ServerNegotiatorTest.php
```

[Laravel Reverb #410](https://github.com/laravel/reverb/pull/410) reported the integer header during an opt-in upgrade to guzzlehttp/psr7 3.1. Reverb originally required ^2.6. This trial isolates the Ratchet server path without running Reverb or its suite. Ratchet required a PSR HTTP factory implementation at runtime and used guzzlehttp/psr7 ^2.7 in development. [Ratchet #79](https://github.com/ratchetphp/RFC6455/pull/79) casts the version to a string. [Ratchet #84](https://github.com/ratchetphp/RFC6455/pull/84) later added 3.x to the test matrix.

The focused root manifest retains runtime requirements and PHPUnit, selects ^3.0 for this experiment and omits React Socket, unrelated tests, scripts and project metadata. The reconstructed lock fixes psr/http-message 2.0 and psr/http-factory 1.1.0. Explicit development requirements keep the Symfony PHP 8.2 polyfill, deprecation contracts and ralouphie/getallheaders installed across the different producer manifests. Only the producer varies. The runner substitutes offline source ZIPs for the locked distribution, using 3.6.1 as their Composer label because the manifests have no version. Neither snapshot is that release.
