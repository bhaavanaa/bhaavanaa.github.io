# data/ — images and files for the site

Drop these files here and the page will pick them up (after you change the
`src` in `index.html` where noted):

| File | Used for | Notes |
|---|---|---|
| `profile.jpg` | Photo at the top right | Square crop, about 600×600 px, under 300 KB. Then change `src="data/profile.svg"` to `src="data/profile.jpg"` in `index.html` and delete the red note under it. |
| `Bhaavanaa_Thumu_CV.pdf` | The "CV" link in the header | Any PDF; keep the filename or update the link. |
| `logo_<org>.png` | Small logos in Work Experience and Education | About 200×200 px, PNG or JPEG, transparent background looks best. Replace each `src="data/logo_placeholder.svg"` with the matching logo. |
| `favicon.svg` | Browser-tab icon | Already provided (blue "B"). Replace with `favicon.ico`/`favicon.png` if you prefer, and update the `<link rel="icon">` tag. |

The three `.svg` files already here (`profile.svg`, `logo_placeholder.svg`,
`favicon.svg`) are placeholders drawn in red so missing images are obvious.
Delete `profile.svg` and `logo_placeholder.svg` once every image is replaced.
