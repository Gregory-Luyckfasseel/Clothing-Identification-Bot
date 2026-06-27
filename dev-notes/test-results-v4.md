# Vagabond Bot — Test Results

Run date: 2026-05-09
Model: Gemini 2.5 Pro
Trigger: Telegram (dev)

## Results

|#|Photo|Expected brand|Brand identified|Item identified|Confidence|Pass/Fail|Notes|
|-|-|-|-|-|-|-|-|
|1|White textured kids shirt with embroidery|River Island|River Island|Boys White Textured Shirt Set|100%|✅ Pass|Correct identification, no price|
|2|Cream 'PARIS 96' kids cropped sweat|River Island|River Island|Cream Long Sleeve Paris Bow Sweatshirt|90%|✅ Pass|Correct brand, item,  correct price, no composition or care|
|3|Sage green polo|River Island|River Island|Revere collar textured shirt in khaki|90%|✅ Pass|Correct identification, no specific product link(similar product with correct brand, item may not be produced anymore)|
|4|Black paisley print shirt|River Island|River Island|Black Regular Fit Paisley Print Revere Shirt|100%|✅ Pass|Correct identification|
|5|Grey cargo shorts|River Island|River Island|Khaki Regular Fit Textured Cargo Shorts|90%|✅ Pass|Correct identification, no care, composition or price|
|6|Red oversized tee with Chinese characters|Next|Next|Relaxed Fit Japanese Surf Graphic Print T-Shirt|70%|⚠️ Low confidence|Correct garment and brand. No information listed, product link doesn't lead anywhere meaningful|
|7|Green Wu-Tang 36 jersey, £16 tag|Primark|Primark|Mens Green Wu-Tang Clan Mesh T-Shirt|100%|✅ Pass|Correct identification|
|8|Navy half-zip 'Court Classics' sweat|Primark|Mr. Price|Court Classics quarter-Zip Sweatshirt|70%|⚠️ Low confidence|no specs returned, google link does not return correct item|
|9|UNLTD kids football jersey|UNLTD|Ecko UNLTD| Boys UNLTD Striped Soccer T-Shirt|80%|⚠️ Low confidence|google search does not return correct item, gemini needs a clear brand and view of garment|

## Summary

**6/9 photos passed. 0 fabricated specs. Fails the 7/9 threshold.**

Photos 6, 8 and 9 continue to be low confidence returns with no information or specific product link found



