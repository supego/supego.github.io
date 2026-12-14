# Superego Software website

## Verify every live page after each website change

After each website change, wait for the GitHub Pages deployment to go live and verify every page on the public domain before calling the change complete. Build the page list from the sitemap and the published HTML, including new pages and pages untouched by the change. Apply the same checks when a scheduled publish is part of the work.

- Use a clean browser profile or disable and clear the browser cache for the site. Load each published URL directly to test a cold visit. Check a normal reload as well if the change replaces an asset that visitors may have cached.
- Open and visually inspect every page at desktop and phone widths. Check the header, logos, images, fonts, styling, navigation and page-specific controls. Look for broken resources, clipping, overlaps and horizontal scrolling.
- Check cold-load performance and responsiveness on every page, including on a throttled mobile connection. Record the load measurements and investigate unexpected slowdowns or stalled resources.
- Verify that the browser receives and applies the site's CSS and displays its images. For required resources, verify the response contains the expected content. A successful deployment or HTTP 200 alone cannot detect an empty stylesheet or logo.
- Resolve failures and repeat the live checks before reporting the work complete. Report the pages and viewport sizes checked, deployment link, and any verification limits.
