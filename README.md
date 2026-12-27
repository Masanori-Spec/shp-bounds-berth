# ShpBoundsBerth

[配布ZIPをダウンロード](./ShpBoundsBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Exact offline repair of 2-D Shapefile XY envelopes, without rewriting coordinates or DBF attributes.**

An individual SHP record can contain valid coordinates but an incorrect stored bounding box. Native GDAL may omit the feature from a spatial query. A header-only extent recomputation does not necessarily fix the individual record. ShpBoundsBerth verifies the complete local SHP/SHX/DBF bundle, computes exact numeric extrema of the actual binary64 XY values, and writes a separate bundle changing only incorrect XY envelope components.

日本語（配布ZIP内: README.ja.md） · Design and primary sources（配布ZIP内: docs/design.md） · Actual GDAL native evidence（配布ZIP内: examples/native/native-report.html） · JSON results（配布ZIP内: examples/native/native-results.json）

## Quick start

Python 3.10+; standard library only. No network, account, paid API, GDAL dependency or external executable for the CLI.

```sh
python3 shp_bounds_berth.py inspect examples/native/polygon_record/original/shapes.shp
```

Copy the printed source_manifest_sha256 into the repair command. Choose an unused output directory with an existing parent, preferably a sibling folder unrelated to the original basename.

```sh
python3 shp_bounds_berth.py repair examples/native/polygon_record/original/shapes.shp repaired_shapes --expect-manifest-sha256 HASH_FROM_INSPECT
python3 shp_bounds_berth.py inspect repaired_shapes/shapes.shp
```

READY: the admitted bundle has incorrect numeric bounds. UNCHANGED: all admitted bounds already equal the extrema. HOLD (exit 2): no repair output. The manifest covers every admitted companion filename and byte sequence, including optional PRJ/CPG. Source files are not intentionally edited; an existing output directory or changed manifest is refused. Inspect reports old/new bounds, which can be sensitive in real datasets; keep the report appropriately private.

## Exact scope

- Plain local 2-D Point, PolyLine, Polygon and MultiPoint Shapefiles; active records, common non-null shape type, optional Null Shape records. At least one geometry with coordinates. File length/version, sequential record numbers and SHX offset/length entries must agree exactly. Finite XY values. Multipart starts and minimum part lengths, and polygon ring closure, are checked.
- Required same-basename SHP/SHX/DBF, simple dBASE III active-record layout (count, field widths, descriptors, deletion markers and optional EOF). Preserve every DBF byte and every SHX index-entry byte. Optional same-basename PRJ/CPG copied byte-exact, without interpretation. Unknown same-basename companion, including spatial/attribute index and XML metadata, duplicate/ambiguous case or symlink, HOLD. No coordinate reprojection or encoding conversion.
- Recompute individual PolyLine/Polygon/MultiPoint XY bounds and both file-header XY bounds from true coordinate extrema. Point contributes to header bounds only; null records contribute no coordinates. Every numerically incorrect component is corrected, including valid-but-wide envelopes (canonical exact extent). Existing numerically equal components retain their original bytes, including the sign of zero. No tolerance or rounding.
- All non-bounds bytes unchanged: geometry type, feature order, points/parts/ring winding, records, offsets/lengths, unused Z/M words, attributes and allowed companions. No geometry repair, simplification, topology, spatial-index generation, feature deletion/repacking or CRS inference.
- Z/M/MultiPatch/unknown shape type, nonzero Z/M header range, missing/incorrect SHX, deleted DBF rows, memo/enhanced DBF/unsupported field layout, nonfinite bounds or coordinates, empty/all-null data, malformed/trailing data, unknown indexes/companions and oversized bundles are held. This is not a general shapefile repair program, security scanner or geometry validity checker.

## Evidence

Independent constructive binary oracle: 1,238 synthetic bundles (384 exhaustive, 850 randomized, 4 special), 1,216 repairs / 22 no-ops; 4,990 records, 33,724 XY points, 5,419 parts, 1,024 null records. 4,010 boxes / 11,091 numeric components corrected (3,341 under-containing boxes); 11,898 independent envelope queries; 1,460,218 bytes outside changed components, 434,306 DBF bytes, 39,920 SHX index bytes and 91,756 PRJ/CPG bytes preserved exactly. 39 structural holds. Exact expected complete bytes constructed separately, not inferred from production offsets. Idempotence verified.

Actual GDAL 3.10.3: 10 cases × original/candidate/independent reference, including 5 actual GDAL-written sets. 10 PASS (9 changes / 1 unchanged), 99 independent exact-rational geometry rectangle queries for the synthetic shapes, all actual candidate/reference FID iterations match truth. 23 missing original ID occurrences across the test queries → 0 after repair; five stored extents corrected. 25 actual unfiltered feature WKB/attribute records match across each source/candidate/reference. Selected raster: original 0 ink pixels, candidate 2,400 and 8,000 pixels exact against independent reference. Native `RECOMPUTE EXTENT` on the stale-record case still returned zero matching features; full native re-export recovered the feature but changed DBF and omitted CPG for that sample. This is a targeted alternative, not a claim that native rewrite never preserves bytes.

**Native count caveat:** actual GDAL feature iteration is the correctness gate. `GetFeatureCount` disagreed with its own iterated FIDs for 38/99 original, 45/99 candidate and 45/99 normal reference queries. All 99 candidate/reference native counts agree with each other, but are not necessarily actual matching feature counts, including NULL-bearing layers. Example: count 2 with only FID 0 iterated. We do not count that approximation as exact. See native-results for every query. No universal claim about arbitrary shapes, other GIS readers or count APIs.

```sh
python3 -B tests/oracle.py
python3 -B tests/cli.py /tmp/shp-cli-proof
python3 -B tests/native.py /tmp/shp-native-proof
sh tests/verify_release.sh /tmp/shp-full-proof
```

Native tests additionally use GDAL command-line utilities and an existing Python environment with osgeo (set GDAL_PYTHON if not /usr/bin/python3). All shapes/attributes are synthetic abstract data, not actual locations or people; malformed bundles are inert .bin files, not native inputs. Replays compare regenerated artifacts to this release in the same native environment, not guarantee every version/OS. MIT license.
