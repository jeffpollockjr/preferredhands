# Preferred Hands marketing site

A standalone, static four-page site. Unzip the folder and open `index.html` in a browser. No install, account, keys, or build step is required. You can also serve the folder with any static web host. The demo does not connect to Preferred Hands or submit, save, schedule, or pay anything.

## Pages

- `index.html`: ownership proposition, request-to-payment diagram, and four-account interactive preview.
- `agency.html`: agency operations and ownership, with a workspace demo.
- `interpreter.html`: example assignments, schedule, and payouts.
- `consumer.html`: iPhone and Android downloads, request and preference walkthrough.

The **Client** role is a concept in the product tour, not a fifth marketing page or an available login. SMS and Slack describe possible custom workflows, not out-of-the-box promises. All names, amounts, and jobs in the demos are examples. The visual design uses the existing Preferred Hands logo and blue/coral palette; no credentials, test-lane screenshots, or records are included.

## Before deployment

- Set `waitlist` in `config.js` to the actual HTTPS waitlist URL. An empty value displays a waitlist information button and offers Contact Us without promising a sign-up. With the URL set, the Index, Agency, and Interpreter pages send visitors to the same waitlist. The Consumer page always sends visitors to the app stores instead.
- `contact`, `ios`, and `android` are the verified destinations in the same configuration file. Nothing on the live site has been changed.
- Keep the HTML, CSS, scripts, and the existing logo asset together. Each page opens directly; no rewrite rules or router are required. Inter is self-hosted and its license is in `Inter-OFL.txt`.

## Design reference

Fido (https://fetchfido.ai/) was the reference for hierarchy, action placement, a visual request lifecycle, and click-through role views. This site uses its own visual system and copy, starts with the one-agency ownership proposition, and routes consumers to the existing app rather than a waitlist. The Agency walkthrough follows labels checked in the Preferred Hands test lane. Interpreter and Consumer views are illustrative, based on their public product descriptions and, for Consumer, the App Store screens.
