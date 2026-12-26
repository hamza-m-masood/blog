# AGENTS.md

## Images

Always optimize images for page load speed. Do this by default — never wait to
be asked.

- **Format:** convert raster images (screenshots, PNG/JPEG) to WebP.
- **Compress:** use `cwebp` (available at `/opt/homebrew/bin/cwebp`) at a
  quality that keeps text legible. Start around `-q 80` for text-heavy
  screenshots and lower as far as legibility allows.
- **Verify:** read the resulting `.webp` back to confirm text is still crisp.
- **Location:** post images live in `src/content/images/` and are referenced
  from posts in `src/content/posts/` with relative paths
  (`../images/<name>.webp`).
- **Cleanup:** delete the original unoptimized file after conversion, and give
  the optimized file a descriptive name that matches its content.
- **Aim:** keep images in line with the existing set (roughly tens of KB, not
  hundreds).

Example:

```sh
cd src/content/images
cwebp -q 80 input.png -o descriptive-name.webp
```
