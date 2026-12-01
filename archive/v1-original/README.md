# Original landing page (v1)

The meetmeinthemiddle.app landing page before the December 2026 redesign:
green buttons, emoji icons, translucent cards on the map texture, and App Store /
Google Play badges.

- `index.html` and `css/styles.css` here are the original files, copied as they
  were. They point at `images/`, which is shared with the current page.
- The branch `v1-original-design` points at the exact commit that was live
  (`de36ed3`). Leave that branch as it is; it's the bookmark. Vercel also keeps a
  preview of it you can open from the project's Deployments page.
- `vercel.json` in the repo root redirects `/archive/...` to the home page, so
  this folder is never served to visitors.

To bring the old page back, copy these two files over `index.html` and
`css/styles.css` in the repo root, or redeploy the `v1-original-design` branch.
