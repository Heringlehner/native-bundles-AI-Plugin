---
name: onboarding
description: Start the Native Bundles onboarding, step by step from connecting the store to a finished bundle element in a copy of the theme. Use when the merchant wants to get started.
---

# Native Bundles onboarding

Start the guided Native Bundles onboarding now. Follow this plugin's `bundle-builder` skill from Step 1,
one step per message, in the merchant's language.

1. Give the short note from Step 1.
2. **Check the connections yourself before anything else**: call `get_overview`, then make one read-only
   call with the Shopify connector. If a tool is missing or a call fails, follow "Step 1: Connect" in
   `bundle-builder`: tell the merchant exactly where to click, wait until they are done, and check again
   in a new chat if needed. Do not retry again and again, and do not guess at causes.
3. Only when both connections work and reach the same store, go on with Step 2. Do not assume any offer
   yet: the merchant describes their idea in Step 3.
