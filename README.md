# Assement website

One-page site for Assement, which trades only the BTCUSD perpetual contract. Plain HTML, CSS and JavaScript with no build step: open `index.html` to view it.

- `index.html`: the whole page
- `img/`: 3D coin artwork (the main picture is made of layers, with `hero-tall-*` for phones)

## Before launch

- Replace the "Draft site" line in the footer with the real details:
  registered company name and number, licence or exemption, name and regulator of the
  exchange, fees, withdrawal terms, countries served, contact details, terms and privacy policy
- Connect the contact form (the `ask` submit handler near the end of `index.html`); it does not send anything yet
- Remove the `noindex` line in the `<head>` so search engines can list the site
