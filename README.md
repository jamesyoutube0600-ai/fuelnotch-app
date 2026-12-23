# Fuelnotch install page

The install page and Android app file for people testing Fuelnotch. The app's code is not here.

- Page: https://jamesyoutube0600-ai.github.io/fuelnotch-app/
- Contact: fuelnotch@gmail.com

To publish a new version, add a release holding the app file from Expo and check that it downloads. Then, in one commit:

1. In `index.html`, change the Install button's address and number.
2. In `version.json`, change the number. The app tells people about the new version once this changes.

The page doesn't read `version.json`. Browsers can keep an old copy of it, which once broke the Install button.
