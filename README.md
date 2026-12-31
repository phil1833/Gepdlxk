# Gepdlxk

Course data downloaded by the Golf Sim app. It contains no game code.
The files are in [Releases](../../releases/latest).

| Course | File |
|---|---|
| Claremont Golf Club (Oregon) | `osm-relation-11271172.golfcourse` |
| Heron Lakes Golf Club (Oregon) | `osm-relation-21058474.golfcourse` |
| McKay Creek Golf Course (Oregon) | `osm-way-153436531.golfcourse` |
| Pumpkin Ridge Golf Club (Oregon) | `osm-way-901988733.golfcourse` |
| RedTail Golf Course (Oregon) | `osm-way-156976873.golfcourse` |
| The Reserve Vineyards and Golf Club (Oregon) | `osm-way-136348508.golfcourse` |
| Wildwood Golf Course (Oregon) | `osm-way-428675780.golfcourse` |

- `catalog.json`: the list of courses, with each file's size and SHA-256
- `catalog.sig`: the list's Ed25519 signature (base64)

Signing public key: `kr9riuJfYpqakwpDLESoW3DF+itJJUEY/kaAKRoFxt4=`

## File format

A `.golfcourse` file is, in order:

1. `GOLFCRS1` (8 bytes)
2. index length, unsigned 32-bit big-endian
3. index, UTF-8 JSON
4. data: terrain, surfaces, trees, buildings, photos

The index's `parts` gives each part's position, length, source and license.

Terrain and distances are approximate and not for surveying or safety use. This repository is not affiliated with the
courses above.

[Licenses](LICENSE.md) · [Credits](ATTRIBUTION.md)
