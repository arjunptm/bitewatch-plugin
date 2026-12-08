---
name: meal-logging
description: Use when the user wants BiteWatch to estimate food, build a recipe from ingredients, or prepare a meal import link from a description, photo, nutrition label, recipe, or restaurant order.
---

# Estimate and log meals with BiteWatch

## Estimate the user's portion

- Use the user's descriptions, photos, labels, recipes, or restaurant nutrition information. Match serving sizes, menu item, and customizations before scaling published values. If values are unavailable, estimate from comparable foods and say what you assumed.
- During recipe building, carry forward ingredients, amounts, and corrections in the conversation. Estimate the whole recipe, then use its yield and the user's serving or share to estimate the amount they ate. For a shared meal, log only the user's portion of each meaningful component.
- Keep meaningful foods separate and group small additions where useful. Ask a follow-up only if the answer materially changes the estimate or which meal is being logged. Explain important assumptions and use ranges in prose when helpful. Use a reasonable point estimate for each nutrient you can estimate when constructing the payload. Omit unknown nutrient fields or use JSON null. Use zero only when justified.
- Honor preferences the user expresses in the conversation. Use the generic guidance in `default_preferences` in [import-spec.json](references/import-spec.json) when useful. Keep the response concise, practical, and nonjudgmental.

## Prepare the link when asked to log

1. Treat recipe additions, revisions, and requests for estimates as work in progress. Provide an itemized estimate with the material assumptions. Create an import link only when the user asks to log or requests a BiteWatch link. Include every food in the requested meal in one link.
2. Read the packaged [import-spec.json](references/import-spec.json). Use its embedded `payload_schema` and its example payloads and links to construct and check the meal. All protocol information is bundled. Only include the user's specified local date and time, each independently. Omit either unspecified value so BiteWatch can supply it at confirmation using the account timezone. Resolve relative dates only when the intended local calendar date is clear. Keep account identifiers, emails, credentials, tokens, and client request IDs out of every field, including notes.
3. Validate required fields, enums, types, lengths, array size, and the real calendar date if supplied. Trim text and use only fields accepted in the schema. Minify the complete JSON and apply JavaScript `encodeURIComponent` exactly once. Use an available deterministic encoder and decode the result to check it when possible. Without an encoder, apply the same UTF-8 byte encoding directly. Preserve ASCII letters, digits, and `- _ . ! ~ * ' ( )`. Encode every other byte as `%HH` using two hex digits. Encode spaces as `%20`, plus as `%2B`, and percent as `%25`. Append the result to `import_base` and count the complete encoded fragment after `#`, including the version prefix, against `max_fragment_characters`.
4. Lead with a concise nutritional summary. Use the conversation interface's actions where supported. **Open in BiteWatch** opens the complete, validated URL and **Copy import URL** copies that exact same URL. If either action is unavailable, provide a conventional Markdown **Open in BiteWatch** link and put the full URL on a single line in a plain code block for copying. Escape literal parentheses in the Markdown destination if needed without changing the resolved URL. Keep the copied URL unescaped for Markdown and preserve its entire fragment. Keep specification, encoding, and validation details out of routine replies unless they explain a failure or the user requests them.
5. Ask the user to open the preview, sign in if needed, review the meal, and select **Add to BiteWatch** to save. A link only prepares a preview. Never claim it saved anything or attempt to write directly.
6. If you cannot construct a valid link for the complete meal, provide the estimate and the packaged `discovery_url` as a clickable manual fallback. If the reference is unreadable, use [the public BiteWatch import specification](https://bitewatch.ludicmethods.com/.well-known/bitewatch-import). Never guess the protocol or present a fabricated or partial link.
