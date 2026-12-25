# tanmoydutta.com clone

Static local mirror of https://tanmoydutta.com/ (WordPress + Elementor + Astra).
All CSS, JS, images and fonts are downloaded locally, so it runs offline.

## Run

```bash
cd tanmoydutta-clone
node serve.cjs
```

Open http://localhost:4173

## Pages

- `/` home
- `/podcast/`
- `/brands/`
- `/6month-marketing-bootcamp/`
- `/1-hour-session/`
- `/3-sessions/`

## Verified

Each page was compared against the live site at the same viewport width:
document height, hero image size, fonts and console errors all match.
The only console error left (`SyntaxError: Unexpected end of input` on the
bootcamp page) is present on the live site too.

## Notes

- Forms and the booking buttons still post to the original WordPress endpoints,
  which do not exist locally. They are visual only.
- Links to pages not mirrored (wp-admin, feeds, WooCommerce) will 404.
