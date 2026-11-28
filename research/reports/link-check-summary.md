# Link check summary (re-run 2026-11-28, after the final review)

`research/tools/check_links.py` over all node files: **1,914 links (1,297 unique): 1,752 ok, 153 blocked, 8 error, 1 broken.**

- **blocked (153):** sites that refuse automated clients (401/403/429: github.com, O'Reilly, Springer, Wiley, publishers,
  YouTube rate limits, Cloudflare). Not evidence of dead links; see `link-check.tsv`.
- **error (8):** this environment's network, not dead links. `incompleteideas.net` (Sutton and Barto, 6 uses),
  `beginners.re` and `www.redbook.io` do not answer through the proxy here; Redbook answers over plain HTTP.
- **broken (1):** `waveland.com` (Shen and Lipasti publisher) returns 406/409 to scripted clients; marked
  `verified: false` in its node.

The final review also checked every URL mentioned anywhere in the node text (2,084 unique, including links inside
`use` and `notes`). Dead links found there were all in `considered` lists and were replaced with current pages
(No Starch, Cambridge Core, Hao Su's course, The Log / I Heart Logs, the Hitchhiker's Guide to Logical Verification).

Earlier runs: 2026-11-18 found one genuinely broken URL (MIT 6.1200J problem sets), fixed; 2026-11-19 found none.
