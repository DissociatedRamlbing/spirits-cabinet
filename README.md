# Spirits cabinet

Photo-based tracker for a spirits collection: inventory, purchases, prices and 1-5 star ratings, grouped by type.

A single-page web app (`index.html`) served by GitHub Pages. Data lives in the Plate Tally Supabase project: table `sc_bottles`, storage bucket `spirits-photos`. Access is public for now (no sign-in).

Bar pic: a photo of a bar or menu is read by the `bar-pic` edge function in the same Supabase project (Claude vision, shared `ANTHROPIC_API_KEY` secret, 40 readings a day counted in `sc_usage`). Identified bottles can be added as owned or to the want list (`sc_bottles.wanted`).

Web lookup: the `bottle-info` edge function (Claude with web search, 150 lookups a day) finds the NOM for a tequila and a product picture for a want-list bottle that has no photo. The picture is shown from its source address (`sc_bottles.photo_url`), not copied.
