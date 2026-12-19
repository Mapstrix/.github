# Contributing

Thank you for helping to improve Mapstrix.

## Report a bug or suggest a feature

Open an issue in the repository for the SDK you use. For bugs, a small piece of code or a route (start, end and any points between)
that shows the problem helps most. Remove your access token first.

Is a road, address or place wrong on the map? The data comes from OpenStreetMap, where
[anyone can fix it](https://www.openstreetmap.org/fixthemap).

## Send a pull request

1. For anything bigger than a small fix, open an issue first so we can agree on the approach.
2. Keep the change to one subject, and add or update tests.
3. Run the tests. The commands are at the end of each README.

The SDKs are developed together in one internal repository and copied here. We apply an accepted pull request there, so it appears
here in a later sync commit and the pull request itself is closed, not merged. We credit you in the commit.

## Code rules

- Public APIs follow the shape of Mapbox's public APIs, so that apps can move easily.
- **Never copy code from the Mapbox SDKs.** Their licence doesn't allow it. Work from public documentation only.

Contributions are licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0), like the rest of the project.
