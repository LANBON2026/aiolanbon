# aiolanbon

Async Python client for **LOIP 1.0.0**. It connects to a LANBON gateway over local HTTP and optional WebSocket. It does not depend on Home Assistant and discovers controls from the gateway capabilities rather than L8/L9/L10 series names.

## Install

Use Python 3.11 or later:

```sh
python -m pip install aiolanbon==0.2.2
```

Version 0.2.2 corrects package documentation only. It also corrects the module version attribute to 0.2.2. Runtime behavior is unchanged from 0.2.1, which added IPv6-safe HTTP and WebSocket URLs. LOIP API compatibility is unchanged. Version 0.1.0 used the legacy Mesh API; it is not the client for this LOIP guide.

The package currently retains the **Beta** development-status classifier. This describes the Python library's maturity; it is not a release-candidate suffix or a claim that every panel model has been physically verified. The protocol version and advertised gateway capabilities determine API compatibility. Do not infer support for a product from a generic protocol component type alone.

The LANBON Home Assistant integration installs its own pinned dependency. Do not replace that dependency manually: integration 0.4.0 uses aiolanbon 0.2.1. Developers using this library independently may install 0.2.2.

## Read gateway information and devices

Enable Open Integration on the panel. Use the reachable root/gateway address and its token for Mesh installations. Set `LOIP_HOST` and `LOIP_TOKEN` in your local environment; `LOIP_PORT` defaults to 8765 and `LOIP_SCHEME` defaults to http. Use the actual advertised scheme and port. Never share or log the token.

Save and run this complete Python example:

```python
import asyncio
import os

import aiohttp
from aiolanbon import LanbonClient


async def main():
    async with aiohttp.ClientSession() as session:
        client = LanbonClient(
            os.environ["LOIP_HOST"],
            int(os.environ.get("LOIP_PORT", "8765")),
            os.environ["LOIP_TOKEN"],
            session,
            scheme=os.environ.get("LOIP_SCHEME", "http"),
        )
        info = await client.get_info()
        snapshot = await client.get_devices()
        print("Gateway:", info.gateway_id)
        print("Devices:", len(snapshot.devices) if snapshot else 0)


if __name__ == "__main__":
    asyncio.run(main())
```

- Authentication: `Authorization: Bearer <token>` only.
- Events: `ws://host:port/api/v1/events`, or wss for HTTPS; no token in the URL.
- mDNS: `_lanbon._tcp`. The token is not read from TXT records.
- Read `/devices` for actual device/component IDs, commands, constraints and state. A successful command must be followed by state verification.

[Official product compatibility and customer setup guides](https://www.lanbon.com/en/developers/open-integration) 路 [Published LOIP/MQTT protocol documents](https://github.com/LANBON2026/loip-protocol/releases/tag/v1.0.1)
