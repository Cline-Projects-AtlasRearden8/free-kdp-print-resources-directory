# Free Cover Tools for KDP

This directory lists truly free cover design tools that are compatible with Amazon KDP (Kindle Direct Publishing) for paperback and ebook cover creation. All tools listed here are either completely free (no purchase required), browser-based, released under open licenses, or explicitly granted KDP commercial use permission. No tool on this list requires a paid purchase or signups to download.

## KDP Cover Technical Requirements (Quick Reference)

Before using any cover tool, understand these non-negotiable KDP requirements:

- **Cover file format**: PDF (preferred) or JPG/PNG (accepted but less ideal)
- **Color interior covers**: 300 DPI, sRGB color profile, with 0.125" bleed on all sides
- **Black & white interior covers**: 300 DPI, grayscale or sRGB, no bleed required (but recommended)
- **Page size**: Back cover width = trim width + spine width; spine width = (page count × paper thickness) — KDP provides a spine width calculator
- **File size limit**: 256 MB for PDF covers; individual image files must be ≤ 100 MB
- **Safe zone**: Keep all critical text (title, author name, volume number) at least 0.25" inside the trim edge on all sides
- **Spine width calculation**: Use KDP's official spine width calculator at https://kdp.amazon.com/tech/cover — do not estimate spine width from other POD services

## Recommended Free Cover Tools

### 4. Kraken (Free Online Cover Generator)

- **License**: Open source (MIT License); free for commercial use, no attribution required
- **Type**: Browser-based cover generator (downloadable executable also available)
- **Page sizes**: Supports all KDP trim sizes; automatically calculates spine width based on page count and paper type selected
- **KDP compatibility**: Tested and confirmed working; outputs PDF with correct KDP-compliant dimensions, 300 DPI, sRGB color profile, and proper bleed. The generated PDF is ready for direct KDP upload.
- **Access**: https://kraken.io/cover (web-based) or downloadable executable from the GitHub repository
- **Setup**: 
  1. Select your trim size (6"x9", 5"x8", etc.)
  2. Enter your page count
  3. Select paper type (white, cream, newsprint) — this affects spine width calculation
  4. Add title, author name, and any optional subtitle
  5. Choose a background color or upload your own background image (must be 300 DPI or larger)
  6. Click "Generate" — the tool outputs a single PDF file covering front, spine, and back
  7. Download the PDF and verify in Adobe Acrobat (quick check: 300 DPI, sRGB, bleed present)
  8. Upload to KDP Preview
- **Templates**: 20+ pre-designed themes (fiction, nonfiction, children's, photography, etc.) that you can customize with your own text and colors
- **Customization**: Change title font, author font, accent color, background color/image (your own). The spine width is auto-calculated; you can manually override if you have a non-standard page count or paper type.
- **Export**: Single PDF file download, KDP-ready
## Cover Tool Comparison Table

| Tool | License | Type | KDP Tested | Price | Best For |
|---|---|---|---|---|---|
| KDP Cover Creator | Amazon license | Browser-based | Yes (official) | Free with KDP account | Guaranteed compatibility, limited templates |
| Canva Free | Canva license | Browser-based | Partial (with setup) | Free (limited) | Visual design freedom, modern templates |
| GIMP | GPLv3 | Desktop app | Tested (with setup) | Free | Photoshop-level control, full customization |
| Kraken | MIT License | Browser-based | Yes | Free | Automated spine width, quick generation |

## Cover Design Checklist

Before uploading any cover to KDP, verify every item on this checklist. Go through it methodically for each new cover you create:

### File Preparation

- [ ] **Trim size selected**: Match the trim size exactly to one of KDP's supported sizes (4.25"x7", 5"x8", 5.25"x8", 6"x9", 7.44"x9.69", 8.5"x11", 8.5"x14").
- [ ] **Spine width calculated**: Use KDP's official spine width calculator (https://kdp.amazon.com/tech/cover). Do not use estimates from other POD services.
- [ ] **Bleed included**: For color covers, add 0.125" bleed on all sides. For B&W covers, bleed is optional but recommended.
- [ ] **Safe zone observed**: All critical text (title, author name, barcode) is at least 0.25" inside the trim edge on all sides. No text sits in the "gutter" area where the spine bends.
- [ ] **Resolution is 300 DPI**: All raster images and the final PDF should be 300 DPI at 100% size. Vector elements (text, shapes) can be at any resolution but should appear crisp at the final size.
- [ ] **Color profile is sRGB**: KDP's printing system expects sRGB. If your cover uses Adobe RGB or CMYK, convert to sRGB before uploading.
- [ ] **File format is PDF (preferred) or JPG/PNG**: PDF is KDP's preferred format for color covers. JPG/PNG are accepted but may compress differently; test both if one fails.
- [ ] **File size under limits**: PDF under 256 MB; individual image files under 100 MB.

### Design Content

- [ ] **Title is readable at thumbnail size**: The cover should be legible when viewed at 1-inch width (this is how readers see covers in KDP's store and search results).
- [ ] **No copyrighted imagery used unless you own it**: Avoid using movie stills, celebrity photos, or copyrighted artwork. Use only your own photographs, licensed stock images, or elements from the free resources listed below.
- [ ] **Font licensing is cleared**: If you use custom fonts (not system fonts), ensure they're licensed for commercial cover use. OFL-licensed fonts from the free-fonts.md list are safe to use.
- [ ] **Barcode (ISBN) placement**: If you have an ISBN, place the ISBN barcode in the lower back cover area, at least 0.25" inside the trim edge and at least 0.125" away from the spine edge. KDP can generate a barcode for you if you don't have one.

### KDP Preview Testing

- [ ] **Upload to KDP Preview**: Drag your cover PDF into KDP's Preview tool.
- [ ] **No "Cover image is too small" warning**: Indicates resolution is too low or dimensions are incorrect.
- [ ] **No "Bleed is missing" warning**: Indicates you didn't include 0.125" bleed for color covers.
- [ ] **No "Color profile mismatch" warning**: Indicates your cover uses a color profile other than sRGB.
- [ ] **Spine text is legible and fully visible**: In Preview, verify that the spine text is not cut off and is fully within the spine area.
- [ ] **Back cover text is readable**: Title, author name, and any other back-cover text should be at least 0.25" inside the trim edge.
- [ ] **Front cover title is legible at thumbnail**: Zoom out in Preview to see how the cover looks at a small size.

### Post-Verification

- [ ] **Download the PDF from KDP Preview**: After upload, download the PDF that KDP generated from your interior + cover. Review it as a finished book.
- [ ] **Page count matches**: Verify that the total page count (including front matter) matches what you specified in KDP.
## Free Resources for Cover Art Elements

Creating a professional cover often requires stock imagery, icons, and other graphic elements. Here are free resources that are cleared for commercial use (including KDP):

### Free Stock Photos (commercial use, no attribution required)

- **Unsplash**: https://unsplash.com (over 3 million high-resolution photos; license allows commercial use without attribution, though attribution is appreciated)
- **Pexels**: https://pexels.com (similar to Unsplash; photos are free for commercial use)
- **Pixabay**: https://pixabay.com (photos and vectors; free for commercial use, no attribution required)

### Free Fonts for Cover Titles (from the free-fonts.md list)

- **Montserrat**, **Libre Baskerville**, **Source Serif 4**, **Alegreya**, **Crimson Text** — all OFL-licensed and safe for commercial use on covers.
- **Pairing suggestion**: Montserrat for the title (bold, impactful at large sizes) + Libre Baskerville for the author name (readable, classic serif).

### Free Icons and Graphics

- **Font Awesome**: https://fontawesome.com (free tier includes 1,600+ icons; some require attribution in the free tier, check the license)
- **The Noun Project**: https://thenounproject.com (free with attribution; paid tier removes attribution requirement)
- **Google Material Icons**: https://material.io/icons (free for personal and commercial use)

### Free Background Textures and Patterns

- **Subtle Patterns**: http://subtlepatterns.com (free patterns for background use)
## Workflow: Creating a 6"x9" Paperback Cover with Kraken

Here's a complete end-to-end workflow for creating a KDP-compliant cover using Kraken:

1. **Gather your data**: 
   - Trim size: 6"x9"
   - Page count: (your manuscript's total page count, including front matter)
   - Paper type: White (most common for fiction) or Cream (for literary fiction/memoirs)

2. **Calculate spine width** (Kraken does this automatically, but note it for reference):
   - KDP spine width formula: page count × paper thickness. For 6"x9" on 60# white paper, approximate spine width = page count × 0.0025". So a 200-page book would have a spine ≈ 0.5" wide.

3. **Go to Kraken's cover generator**: https://kraken.io/cover

4. **Select trim size**: Choose "6 x 9" from the dropdown.

5. **Enter page count**: Type your book's total page count (e.g., 200).

6. **Select paper type**: Choose "White" (or "Cream" if applicable).

7. **Add your title**: Type your book's title. Use a font that's legible at large sizes.

8. **Add your author name**: Type your name. You can choose a different font/color for the author name vs. the title.

9. **Optional: Upload a background image** (recommended: 1200×1600px or larger at 300 DPI). If you don't have one, Kraken will generate a solid color cover.

10. **Click "Generate"**: The tool outputs a single PDF file covering the front cover (right panel), spine (center panel), and back cover (left panel), with all KDP technical requirements built in.

11. **Download the PDF**: Save the generated PDF to your computer.

12. **Verify the PDF** (quick check):
    - Open in Adobe Acrobat Reader.
    - Go to `File → Properties → Description` — confirm the title and author match what you entered.
    - Go to `File → Properties → Fonts` — every font should show "Embedded" or "Embedded Subset."
    - Visually check: the front cover should be on the right, the spine in the middle, the back cover on the left. The bleed (red/white area beyond the trim edge) should be present on all sides.

13. **Upload to KDP Preview**: Drag the PDF into KDP's Preview tool.

14. **Confirm no warnings**: If KDP Preview shows no warnings, the cover is ready. If warnings appear, review the specific warning and adjust either in Kraken or using a PDF editor.

## Monthly Cover Update Protocol

KDP occasionally updates its cover technical requirements (bleed specifications, color profile requirements, DPI minimums). Once per month, run through this quick check on any cover you've recently uploaded:

1. Review the latest KDP cover guidelines at https://kdp.amazon.com/cover/guidelines.
2. Re-export or re-generate your cover using the latest specifications.
3. Upload to KDP Preview and confirm no new warnings appear.
4. If new warnings appear, check if they're related to DPI, color profile, bleed, or spine width — adjust the cover settings as needed.
## Attribution

While most tools on this list are MIT/CC0/licensed and do not require attribution in the final cover or book, it is good practice to attribution free stock photo sources and free font authors. Example:

```
"Title font: Montserrat — Licensed under the SIL Open Font License."
"Author font: Libre Baskerville — Licensed under the SIL Open Font License."
"Background photo: Unsplash (https://unsplash.com/photos/XYZ) — Licensed unsplash license."
"Icon set: Font Awesome — https://fontawesome.com/license (free tier with attribution)."
```

## Known Cover Tool Issues and Workarounds

| Issue | Tool(s) Affected | Workaround |
|---|---|---|
| exported PDF too low DPI | Canva, Kraken (sometimes) | Always export at 300 DPI from the start. In Canva: `File → Download → PDF Print`. In Kraken: the tool always generates 300 DPI, but if you upload a low-DPI background image, the output will be low-DPI too — use images that are at least 1800×2700px for 6"x9" at 300 DPI. |
| spine width incorrect | KDP Cover Creator (rare), manual calculation tools | Always use KDP's official spine width calculator (https://kdp.amazon.com/tech/cover). Do not estimate from other POD services (CreateSpace, IngramSpark) as they use different formulas. |
| color profile mismatch (Adobe RGB vs sRGB) | All tools | Convert the final PDF/cover image to sRGB before uploading. In Photoshop: `Edit → Convert to Profile → sRGB IEC61966-2.1`. In GIMP: `Image → Configure Color Profile → sRGB`. In Canva: the default is sRGB, but if you import Adobe RGB images, convert them before placing. |
| bleed not included in export | Canva (free tier), some manual setups | For color covers, always add 0.125" bleed on all sides. In Canva: set custom dimensions to trim size + 0.25" total (0.125" each side). In Kraken: bleed is automatically included. In GIMP: set document width/height to trim size + 0.25" total, and export with 300 DPI. |
| title not legible at thumbnail size | All tools | Test your cover at thumbnail size by zooming out in KDP Preview or by creating a small JPEG (160×240px) and checking readability. If the title is lost, increase font weight or size, or simplify the title text. |
| font not embedded in PDF | GIMP, some manual PDF exports | Use OFL-licensed fonts from the free-fonts.md list. In GIMP, text is rasterized when exporting to PDF, so font embedding is not an issue (the text becomes part of the image). If using vector text in other tools, ensure "Embed all fonts" is checked in PDF export settings. |## Resources for Further Customization
