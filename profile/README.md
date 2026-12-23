<p align="center"><a href="https://mapstrix.com"><img src="https://raw.githubusercontent.com/Mapstrix/.github/main/profile/banner.png" alt="Mapstrix: maps and navigation for the UK" width="100%"></a></p>

Mapstrix is a maps, directions, geocoding and turn-by-turn navigation platform for the United Kingdom, with Mapbox-compatible APIs
and SDKs for iOS, Android and React Native.

**[Website](https://mapstrix.com)** · **[Documentation](https://mapstrix.com/docs)** · **[Get a free token](https://mapstrix.com/portal/login)** · **[Pricing](https://mapstrix.com/pricing)** · **[Status](https://status.mapstrix.com)**

## SDKs

| SDK | For | Start here |
|---|---|---|
| [mapstrix-react-native](https://github.com/Mapstrix/mapstrix-react-native) | Expo and React Native | [Guide](https://mapstrix.com/docs/react-native) |
| [mapstrix-ios](https://github.com/Mapstrix/mapstrix-ios) | Swift, iOS 15 and later | [Guide](https://mapstrix.com/docs/ios) |
| [mapstrix-android](https://github.com/Mapstrix/mapstrix-android) | Kotlin, Android 7.0 and later | [Guide](https://mapstrix.com/docs/android) |

For AI assistants and the terminal there is the [CLI](https://github.com/Mapstrix/mapstrix-cli), [skills and a plugin](https://github.com/Mapstrix/mapstrix-agent-skills)
and an [MCP server](https://mapstrix.com/docs/ai/mcp).

On the web, follow the [web maps guide](https://mapstrix.com/docs/web).

## Try the API

```bash
curl "https://api.mapstrix.com/directions/v5/mapbox/driving/-0.1276,51.5072;-0.0877,51.5079?access_token=pk.YOUR_TOKEN"
```

The paths and JSON match Mapbox Directions v5, so most clients switch by changing the base URL and token. See the
[migration guide](https://mapstrix.com/docs/migration) and the [comparison with Mapbox](https://mapstrix.com/compare/mapbox).

<sub>Map data © OpenStreetMap contributors. Mapbox is a trademark of Mapbox, Inc. Mapstrix is not affiliated with Mapbox.</sub>
