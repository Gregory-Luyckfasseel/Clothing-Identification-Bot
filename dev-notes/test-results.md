# Vagabond Bot — Test Results

Run date: 2026-04-30
Model: Gemini 2.5 Pro
Trigger: Telegram (dev)

## Results

|#|Photo|Expected brand|Brand identified|Item identified|Confidence|Pass/Fail|Notes|
|-|-|-|-|-|-|-|-|
|1|White textured kids shirt with embroidery|River Island|River Island|Boys White Textured Shirt Set|90%|✅ Pass|Correct brand, correct garment type|
|2|Cream 'PARIS 96' kids cropped sweat|River Island|River Island|Cream Long Sleeve Paris Bow Sweatshirt|95%|✅ Pass|Correct brand and item|
|3|Sage green ribbed polo|River Island |River Island|Revere collar textured shirt in khaki|90%|✅ Pass|Correct brand, correct garment|
|4|Black paisley print shirt|River Island|River Island|Black Regular Fit Paisley Print Revere Shirt|95%|✅ Pass|Correct brand, described|
|5|Sage cargo shorts|River Island|River Island|Boys Grey Zip Cargo Shorts|95%|✅ Pass|Correct brand and item|
|6|Red oversized tee with Chinese characters|Next|Next|Relaxed Fit Japanese Surf Graphic Print T-Shirt|90%|✅ Pass|Correct brand, correct item|
|7|Green Wu-Tang 36 jersey, £16 tag|Primark|Primark|Mens Green Wu-Tang Clan Mesh T-Shirt|100%|✅ Pass|Perfect identification, price correct at £16|
|8|Navy half-zip 'Court Classics' sweat|TBD|Primark|Court Classics Half-Zip Sweatshirt|70%|⚠️ Low confidence|Primark plausible, no specs returned, google link does not return correct item|
|9|UNLTD kids football jersey|TBD|Next|Ecru/Black Football T-Shirt|95%|✅ Pass|UNLTD is a Next owned brand, google search does not return correct item|

## Summary

**8/9 photos passed. 0 fabricated specs. Passes the 7/9 threshold.**

Photo 8 (Navy half-zip 'Court Classics' sweat) returned low\_confidence at 70% with no specs. Primark is a reasonable identification given the style but could not be confirmed with spec data. 2/9 photos could not have a valid google search identified(lack of branding

