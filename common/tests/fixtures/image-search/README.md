# Image search baseline · 2026-12-18

Chrome 159.0.8154.108 and WebKit 27.2 returned identical ID sets for all 33 images. All eight tests in `image-search.test.js` passed separately.

| Confirmed screenshots | Images | Expected IDs found | Extra IDs | Exact matches |
|---|---:|---:|---:|---:|
| Box, helpers, crew, character pages and crops | 21 | 145/145 | 0 | 21/21 |
| Edit Crew | 3 | 21/21 | 0 | 3/3 |
| Kizuna | 4 | 35/39 | 0 | 1/4 |
| **Total** | **28** | **201/205 (98.05%)** | **0** | **25/28** |

[Kizuna 1](images/kizuna1.png) missed 4686. [Kizuna 2](images/kizuna2.png) missed 4686 and 4483.
[Kizuna 4](images/kizuna4.png) missed Imu (4571). The empty support slot to Imu's right should stay unmarked. Both browsers incorrectly drew a red frame there.
Median search time across the 28 screenshots was 2.56 s in Chrome and 2.87 s in WebKit. Both browsers ran concurrently on the worktree and live versions, once per image.

## Diagnostic images

The video references are provisional. [PC](images/pc-video.png) missed 4691, [phone](images/phone-video.png) missed 4631, and [Discord](images/discord-video.png) missed 4631, 4691, 2942 and 3790. Together they yielded 27/33 IDs with no extras.
The marked previews have no reference IDs. `first.png` returned 3253 and `boost.png` returned 3253 and 4631.

## Comparing a future run

Verify each SHA-256 in [baseline.json](baseline.json) and compare `ImageSearch.find(file).ids` as a set per image. Keep the full `expected` sets. Flag any new missing or extra ID against `missed` and `extra`, even when another image improves. Count repeat appearances across different images separately.

Git blob IDs for this run were `c3e2119469cc` for `characters/js/image-search.js`, `45eb6ffe9122` for `common/data/portraits.bin` and `4adb2b0f9f1b` for the manifest.
