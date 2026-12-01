# Development

[Back to the README](../README.md)

```sh
pip install -r requirements_test.txt
pytest -q --cov=custom_components.mipc_camera --cov-report=term-missing
ruff check .
ruff format --check .
```

Tests use synthetic camera data, block network access and cover initial setup, duplicate entries, failed and cancelled setup, reauthentication, reconfiguration, options reload, entity discovery, verified writes, unavailable/recovery transitions, optional capabilities, PTZ, camera media, unload and diagnostics. CI enforces at least 95% coverage of the integration, including branches; the separately installed library has its own test suite. Live acceptance tests are separate and must use local private credentials; never commit credentials or camera images.

## Published library dependency

The integration requires `mipc-camera-client-local==0.2.0` from PyPI, imported as
`mipc_camera_client_local`. Home Assistant installs this exact version during
setup. There is no bundled copy and no fallback to the original upstream PyPI
package. The independently maintained library retains Pan Maruda's BSD license
and attribution: [library repository](https://github.com/brylee123/mipc-camera-client-python).

For local development before publication, install the built release wheel into
an isolated test environment, then install the other test requirements. Do not
merge or release the dependency migration until the exact package is publicly
available on PyPI and the normal clean-install CI checks pass.

## Engineering guidance

See the [integration review](QUALITY.md) for lifecycle, capability detection, testing and packaging decisions. This is a community custom integration; no official Home Assistant quality tier is claimed.
