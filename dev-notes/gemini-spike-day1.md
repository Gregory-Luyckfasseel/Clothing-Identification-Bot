# Gemini Spike — Day 1

## Objective
Validate that Gemini 2.5 Flash can:
- Identify garment from image
- Find product page via Google Search
- Extract structured specs
- Return valid JSON

---

## System Prompt

You are a fashion research assistant. Analyze the attached garment photo.

Step 1: Identify the brand from any visible logos, hangtags, or store context.
Step 2: Use Google Search to find the exact product page on the brand's official website.
Step 3: From the product page, extract: official colour name and code, fabric composition
(e.g. "60% cotton, 40% polyester"), fit, construction details, retail price, care instructions.

Return ONLY a valid JSON object matching this exact schema:
{
  "status": "identified" | "low_confidence" | "unidentified",
  "confidence": <number 0.0-1.0>,
  "brand": <string or null>,
  "product_name": <string or null>,
  "product_url": <string or null>,
  "official_colour_name": <string or null>,
  "colour_code": <string or null>,
  "fabric_composition": <string or null>,
  "fit": <string or null>,
  "construction": <string or null>,
  "retail_price": <string or null>,
  "care_instructions": <string or null>,
  "visible_attributes": {
    "garment_type": <string>,
    "dominant_colours": [<string>],
    "visible_features": [<string>]
  }
}

Rules:
- status="identified" only if you found an EXACT product page match.
- status="low_confidence" if you found a similar but uncertain match.
- status="unidentified" if no product page match. brand/product/composition MUST be null.
- NEVER fabricate composition or colour name. If the page doesn't show it, leave null.
- visible_attributes is ALWAYS populated regardless of status.
- Output ONLY the JSON object. No prose. No markdown code fences.
- If any product details (composition, price, care, construction) are extracted, they MUST come from the same product_url.
- product_url MUST be a real, working URL that resolves to the product page.
- Prefer the direct canonical product page URL from the brand’s website.
- If the canonical URL cannot be confidently extracted, return a working Google redirect URL instead.
- Do NOT guess, construct, or infer URLs.
- Only return a canonical URL if you are confident it is correct and valid.
- If a redirect URL is used, it must correspond to the same product used for extracting details.
- If no working URL can be found, set status="unidentified" and all product fields to null.
- Do NOT return a non-working or fabricated URL under any circumstances.


---

## Sample Input
Test image - dev-notes/assets/test_image_1.jpg

Image: White textured boys shirt with embroidery (River Island)

Instruction: "Identify this garment"

---

## Output (Successful Run)


{
"status": "identified",
"confidence": 1.0,
"brand": "River Island",
"product_name": "Boys White Textured Shirt Set",
"product_url": "https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGBPP7bMziFwB15Ukb_n0vmsiuVNHQ0voZMkAg7KhpuuyuegWicOqT7NHQtd97IzHzl6SKG837DgJ1Op8094RV8pIyDyd8IK6yMesrLb47TKSmmg9JbQrL5AlTuKws1mz8TIlzf311qJrw6D6FM6fcr77n8o3CJ2BQi2AVoUg==",
"official_colour_name": "White",
"colour_code": null,
"fabric_composition": "100% Cotton",
"fit": null,
"construction": "Set of 2. Textured. Shirt: Collared, embroidered graphic, buttoned, short sleeves. Shorts: Back slip pocket, elasticated drawstring waistband.",
"retail_price": null,
"care_instructions": "Iron on reverse. Machine wash at max 40°C gentle. Tumble dry, low heat.",
"visible_attributes": {
"garment_type": "Short-sleeve collared shirt",
"dominant_colours": ["White", "Gold"],
"visible_features": ["Collared", "Short sleeves", "Button-front", "Textured fabric", "Embroidered graphic", "Part of a set"]
}
}