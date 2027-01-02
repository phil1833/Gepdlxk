# Gepdlxk

Course data downloaded by the Weekend Golfer app. It contains no game code.
The files are in [Releases](../../releases), one release for each state.

| Course | File |
|---|---|
| Claremont Golf Club (Oregon) | `osm-relation-11271172.golfcourse` |
| Heron Lakes Golf Club (Oregon) | `osm-relation-21058474.golfcourse` |
| McKay Creek Golf Course (Oregon) | `osm-way-153436531.golfcourse` |
| Pumpkin Ridge Golf Club (Oregon) | `osm-way-901988733.golfcourse` |
| RedTail Golf Course (Oregon) | `osm-way-156976873.golfcourse` |
| The Reserve Vineyards and Golf Club (Oregon) | `osm-way-136348508.golfcourse` |
| Wildwood Golf Course (Oregon) | `osm-way-428675780.golfcourse` |
| Arroyo Trabuco Golf Club (California) | `osm-relation-10973645.golfcourse` |
| Aviara Golf Club (California) | `osm-relation-19922772.golfcourse` |
| Balboa Park Golf Course (California) | `osm-way-25841862.golfcourse` |
| Coronado Golf Course (California) | `osm-way-935513443.golfcourse` |
| Crystal Springs Golf Course (California) | `osm-way-24267244.golfcourse` |
| Harding Golf Course (California) | `osm-way-1186313004.golfcourse` |
| Los Verdes Golf Course (California) | `osm-way-256916759.golfcourse` |
| Monarch Beach Golf Links (California) | `osm-relation-3568811.golfcourse` |
| Pebble Beach Golf Course (California) | `osm-relation-3741806.golfcourse` |
| Rancho Irvine Golf Course (California) | `osm-way-171532123.golfcourse` |
| Rancho Park Golf Course (California) | `osm-relation-16064599.golfcourse` |
| Tijeras Creek Golf Club (California) | `osm-relation-6648669.golfcourse` |
| Torrey Pines North Course (California) | `osm-way-35679009.golfcourse` |
| Torrey Pines South Course (California) | `osm-relation-21909524.golfcourse` |
| Tustin Ranch Golf Club (California) | `osm-way-107144106.golfcourse` |
| Wilson Golf Course (California) | `osm-relation-16036393.golfcourse` |

- `catalog.json`, in the [latest release](../../releases/latest): the list of all courses, with each file's size and SHA-256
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
