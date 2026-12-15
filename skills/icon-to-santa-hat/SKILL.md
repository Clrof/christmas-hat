---
name: icon-to-santa-hat
description: Transform an app icon or logo into a custom Santa hat worn by a character in another image, shaping the hat's silhouette directly from the icon's internal graphic motifs (such as curved stripes or arcs) and replacing the pom-pom with the icon's focal symbol. Use when the user provides an app icon/logo and a character/avatar image and asks to turn the icon into a Santa or Christmas hat, or wants to recreate the custom icon-shaped Santa hat effect.
---

# Icon to Santa Hat

Turn an app icon or logo into a stylized Santa hat on a character's head by extracting the icon's internal graphic elements to form the hat's physical shape and tip ornament, while preserving the character and background.

## When to Use

- The user provides an app icon (or logo) and a character/avatar image, and asks to turn the icon into a Santa hat on the character.
- The user wants a stylized Christmas hat that uses an icon's internal stripes, curves, or symbols as the hat's structure rather than pasting a square icon box onto the head.
- The user also requests minor cleanups on the character (such as removing or covering a small distracting detail) alongside adding the hat.

## Steps

1. **Extract the icon's core motifs**: Inspect the icon image and separate its internal visual elements (for example, curved stripes, sweeping arcs, geometric contours, and brand colors) plus any focal symbol (such as a star or emblem) from the outer rounded-square app frame and text label. Drop the outer icon border and app name text unless the user explicitly asks to keep them.

2. **Map motifs to Santa hat anatomy**: Design the hat so the icon's geometry defines the hat itself rather than acting as a flat sticker:
   - **Hat body**: Follow the sweeping curve or contour of the icon's internal pattern (such as curved stripes or arcs) to form the drooping silhouette of the Santa hat. If the icon is a solid geometric shape or lettermark without stripes, use its primary brand color and characteristic contour for the hat body.
   - **Brim**: Add a classic white fluffy trim along the bottom edge where the hat rests on the character's head.
   - **Tip ornament**: Replace the standard round white pom-pom at the hat's tip with the icon's focal symbol (such as a white five-pointed star or small emblem) so it connects naturally to the curved body. If the icon has no distinct secondary symbol, use a classic white pom-pom or a miniature accent matching the icon's style.

3. **Preserve the character and apply cleanups**: Keep the character's pose, expression, proportions, lighting, and background identical to the source image. If the user asked to remove or cover a specific detail on the character, blend that area seamlessly with the surrounding color and texture.

4. **Generate the edited image**: Use your native image generation/editing capability (or the active image-generation tool) with both images as references. Clearly specify which image supplies the character/background and which image supplies the icon motifs, and describe the exact structural mapping (hat body shape, fluffy brim, tip ornament, and any character cleanup).

## Gotchas

- **Avoid keeping the square icon outline**: Pasting a rounded-square app icon directly onto the head looks rigid. Always reshape the hat silhouette to follow the icon's internal curves.
- **Avoid flat decal placement**: Printing the whole icon onto a generic red hat misses the custom-shaped effect. Let the stripes, curves, or motifs form the actual contours of the hat.
- **Keep image roles unambiguous**: Explicitly distinguish the character/avatar reference from the icon/logo reference in your generation prompt so the two are never swapped or merged awkwardly.
