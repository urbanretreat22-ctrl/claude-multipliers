# Worked example: build a site on WordPress, sight unseen

You have never touched WordPress. Run the sequence from SKILL.md. Below is what each step looks like in practice, plus the commands that let you build without clicking.

## 1. Frame (brainstorming)
Do not open wp-admin yet. Settle: brochure or ecommerce, page count, who edits it after, what content exists. Write the scope down.

## 2. Learn live (context7 + firecrawl)
Pull current docs, do not guess:
- WordPress REST API handbook, the Block Editor (Gutenberg) handbook, `theme.json` / block-theme docs.
- Docs for whatever theme or page builder is in play (Elementor, Bricks, classic).

## 3. Recon this install (deepbuild / recon-floor)
Smoke-test before building:
```bash
curl -s https://SITE/wp-json | jq '.name, .description'        # REST alive? site identity
curl -s https://SITE/wp-json/wp/v2/types | jq 'keys'           # post types available
wp --info                                                      # is WP-CLI available on the host?
wp core version ; wp theme list ; wp plugin list               # version, theme, plugins (if CLI)
```
Note: block theme vs classic, WooCommerce present, page builder present, auth method.

## 4. Find the machine interface (the control ladder)
WordPress gives you two. Prefer them over wp-admin clicks.

**REST API** at `/wp-json/wp/v2/`. Auth with an Application Password (WP 5.6+): in wp-admin go to Users -> Profile -> Application Passwords, generate one, use it as HTTP Basic auth over HTTPS.
```bash
# Discover the surface
curl https://SITE/wp-json/wp/v2/types

# Create a published page
curl -u "editor:xxxx xxxx xxxx xxxx" -X POST \
  https://SITE/wp-json/wp/v2/pages \
  -H "content-type: application/json" \
  -d '{"title":"About","content":"<p>Hello</p>","status":"publish"}'

# Upload media
curl -u "editor:xxxx xxxx xxxx xxxx" -X POST \
  https://SITE/wp-json/wp/v2/media \
  -H "content-disposition: attachment; filename=hero.jpg" \
  -H "content-type: image/jpeg" \
  --data-binary @hero.jpg
```

**WP-CLI** (needs shell access to the host) is the fastest path for bulk work:
```bash
wp post create --post_type=page --post_title="About" --post_status=publish
wp plugin install woocommerce --activate
wp theme activate twentytwentyfive
wp option update blogname "My Site"
wp menu create "Primary" ; wp menu item add-post primary 12
wp media import ./hero.jpg --featured_image --post_id=12
```

## 5. Build well (frontend-design + domain + assets)
- Block theme + `theme.json` for real design control (colors, type, spacing tokens).
- Pull reference content/structure with firecrawl; generate or edit hero imagery with the design tools.
- Create pages, menus, and media through the REST API / CLI above, not by hand.

## 6. Drive the UI for the rest (chrome-devtools / playwright)
No-API surfaces: the theme Customizer, some plugin settings, a page-builder canvas. Attach to the warm, logged-in wp-admin browser session and drive those. See the driving-unknown-uis skill for the ladder and traps (iframes, overlays, file dialogs).

## 7. Verify and harden (verify / run / security-review)
```bash
# Confirm pages exist and are published
curl -s "https://SITE/wp-json/wp/v2/pages?per_page=100" | jq '.[].slug'
```
- Load the real site in a fresh context, mobile emulated. Click every nav item, submit the form.
- Run a11y and page-speed checks on the rendered result.
- Security surface: scope the Application Password to least privilege and revoke when done; disable XML-RPC if unused; prune stale admin users; keep core/plugins updated. Plugins are the biggest risk.

## 8. Compound (deeplearn)
Record what was specific to THIS install: a plugin with no API (and the workaround), a theme quirk, the auth wrinkle. Next WordPress job starts ahead.

## Plugin namespaces
Activated plugins add their own REST routes. WooCommerce exposes `/wp-json/wc/v3/` (products, orders; needs a consumer key/secret). Always re-check `/wp-json` after activating a plugin to see the new surface.
