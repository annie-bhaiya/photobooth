# Photobooth requirements

Photography portfolio with a contact sheet. The header links to this portfolio's own index. Keep navigation independent of the parent Work page.

The three numbered frames in `src/pages/index.astro` are placeholders. Replace them with approved photographs, preserve the original framing and sequence, and use Astro Image with responsive sizes and meaningful alt text. Keep full-resolution originals and private location metadata out of the published site. A series belongs at `src/pages/<series>.astro`.

Use the main site's paper texture, Anton headlines, italic Instrument Serif, Archivo body, mono labels and lime accent. Retain the sun and moon control, light default, keyboard operation and saved `theme-preference`.

## Acceptance checks

Check the contact sheet at phone and desktop widths. Verify the frame order when stacked, image proportions and the absence of horizontal scrolling. Remove the first-roll notice once photographs are published.

Test at 360px and 1440px in both themes. Reload after toggling and check the accessible label describes the next action.
