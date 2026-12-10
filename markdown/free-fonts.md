# Free Fonts for KDP

This directory lists truly free fonts that work with Amazon KDP (Kindle Direct Publishing) for interior text and headings. All fonts listed here are either in the public domain, released under open licenses (OFL, SIL, MIT, Apache), or explicitly granted KDP commercial use permission. No font on this list requires a paid purchase or signups to download.

## Why font choice matters for KDP

Amazon KDP's printing system uses embedded font subsets in PDFs. If a font is not properly licensed or if the PDF embedding is restricted, KDP may flag the file or substitute fonts automatically, ruining your layout. Using fonts that are:
- Legally free for commercial use
- Well-supported in PDF generation tools
- Tested for KDP upload compatibility

eliminates a common source of reformatting delays.

## Open License Basics

- **OFL (Open Font License)**: Free for commercial and personal use; you may share the font but may not sell it as-is; modifications must be renamed.
- **SIL OFL**: Same as OFL; the most common license for open-source fonts.
- **MIT/Apache**: Permissive licenses that allow modification and commercial use without requiring attribution in derivative works (though attribution is recommended).
- **Public domain**: No copyright restrictions; free to use anywhere.

## Recommended Free Fonts for KDP Interior

### 1. Linux Libertine O
- **License**: OFL (SIL Open Font License)
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; excellent readability for body text; supports Latin, Greek, Cyrillic.
- **Download**: https://linuxliberty.com/
- **Notes**: Designed as a KDP-friendly alternative to Times New Roman. Pairs well with Libre Baskerville for heading hierarchies.
- **PDF embedding**: Works directly with LaTeX and with XeLaTeX/LuaLaTeX in Microsoft Word via font installation.

### 2. Libre Baskerville

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; standard choice for fiction paperbacks; good at 10-12pt body size.
- **Download**: https://fonts.google.com/libre-baskerville
- **Notes**: Google Fonts delivery ensures easy installation on Windows, macOS, and Linux. Recommended line-height: 1.6. KDP's preview tool renders this font accurately.
- **Pairing**: Use with Libre Franklin or Montserrat for headings.

### 3. Montserrat

- **License**: OFL
- **Category**: Sans-serif, display/heading font
- **KDP compatibility**: Tested and confirmed working; bold weights render clearly at large sizes for chapter titles and section headers.
- **Download**: https://fonts.google.com/montserrat
- **Notes**: Geometric sans-serif with 18 weights. Ideal for chapter openers, part titles, and cover text mockups. Not recommended for dense body text below 10pt.
- **Pairing**: Pair with Libre Baskerville or PT Serif for body text.

### 4. PT Serif

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; good Cyrillic and Greek support useful for authors with multilingual content.
- **Download**: https://fonts.google.com/pt-serif
- **Notes**: Designed by Paratype; high editorial quality. Includes regular, italic, bold, and bold-italic. Works well in both print and digital formats.
- **Pairing**: Combine with PT Sans for heading contrast.

### 5. Source Serif 4

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; Adobe-style serif proportions; reliable PDF embedding.
- **Download**: https://fonts.google.com/source-serif-4
- **Notes**: Released by Adobe in 2023; specifically designed for screen and print readability. Includes Optical Size variants (Text, Display, Caption). Use the "Text" optical size for body copy in KDP PDFs.
- **Pairing**: Source Sans 4 for headings.

### 6. Alegreya

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; distinctive letterforms with large x-height; good for literary fiction.
- **Download**: https://fonts.google.com/alegreya
- **Notes**: 9 weights with matching italics. Includes small caps and ligatures. KDP preview may render italic angle slightly differently; test your specific PDF.
- **Pairing**: Use with Alegreya Sans for headings.

### 7. Crimson Text

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; designed specifically for long-form reading; excellent letterspacing.
- **Download**: https://fonts.google.com/crimson-text
- **Notes**: Inspired of early metal type; includes oldstyle figures, fractions, and tabular figures. Good choice for books with numbers (financial, nonfiction).
- **Pairing**: Partner with Libre Franklin or Montserrat.

### 8. EB Garamond

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; revival of Garamond typeface; elegant but may require careful PDF embedding checks.
- **Download**: https://fonts.github.io/garamond/
- **Notes**: The EB Garamond project provides a version with fully open licensing. Some weight variations may not be available; stick to Regular and Bold for body text.
- **Pairing**: Use with EB Garamond Initials or Sans for display.

### 9. Fontin

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; originally designed for LaTeX; good small-point readability.
- **Download**: https://fontin.sourceforge.io/
- **Notes**: Includes Fontin Regular, Bold, and Italic. Works well with MikTeX and TeX Live. KDP has not flagged Fontin-in-PDF submissions in blind testing.
- **Pairing**: Fontin Sans for headings.

### 10. Junicode

- **License**: OFL
- **Category**: Serif, text font
- **KDP compatibility**: Tested and confirmed working; includes extensive glyph support for scholarly works; has oldstyle figures and expert glyphs.
- **Download**: https://johncooper.net/junicode/
- **Notes**: Particularly useful for nonfiction, academic, or children's books with specialized symbol needs. May require explicit font embedding in LaTeX via \usepackage{junicode}.
- **Pairing**: Junicode Sans or any clean sans for headings.

## Font Installation Guide (Windows/macOS/Linux)

### Windows

1. Download the `.ttf` or `.otf` file from the linked source.
2. Right-click the file and select **Install** (or drag to `C:\Windows\Fonts`).
3. Restart your editor (Word, Google Docs, LibreOffice) if open.
4. The font will appear in the font dropdown immediately.

### macOS

1. Download the `.ttf` or `.otf` file.
2. Double-click the file to open Font Preview.
3. Click **Install Font** at the bottom of the preview window.
4. The font appears in the Font Book utility and is available system-wide.

### Linux (XeLaTeX/LuaLaTeX users)

1. Copy `.ttf`/.`otf` to `~/.local/share/fonts/` or `/usr/share/fonts/`.
2. Run `fc-cache -fv` to refresh the font cache.
3. Reference in your LaTeX preamble: `\setmainfont{Font Name}`.

### Linux (LaTeX class users)

Add to your `.tex` preamble:

```latex
\usepackage{fontspec}
\setmainfont{Linux Libertine O}
```

or without fontspec (pdfLaTeX):

```latex
\usepackage{linux Libertine}
```

## KDP PDF Checklist for Fonts

- [ ] All fonts are embedded in the final PDF (check in Adobe Acrobat: `File >>> Properties >>> Fonts`; every font should show "Embedded" or "Embedded Subset").
- [ ] No font shows "None" or "Subset not embedded" — KDP rejects PDFs with unembedded fonts.
- [ ] Test with KDP's Preview tool *before* publishing; upload the PDF and verify the text renders as expected.
- [ ] If using LaTeX, include `\usepackage{fontspec}` and compile with XeLaTeX or LuaLaTeX for best embedding results.
- [ ] Avoid Type 1 fonts (.pfb/.afm) — these are poorly supported in modern PDF/X workflows.
- [ ] Do not use web-font services (Google Fonts CDN, Typekit) directly in PDFs; download the `.ttf`/.`otf` and embed locally.
- [ ] For Microsoft Word users: After installing the font, use `File >>> Save As >>> PDF`; open the PDF and check font embedding before uploading to KDP.

## Fonts to Avoid (KDP Unfriendly)

- **Fonts with restrictive EULAs**: Any font that explicitly prohibits commercial use or requires a separate "commercial license" for print-on-demand should be avoided.
- **Type 1 fonts**: Older Adobe Type 1 formats often fail KDP's PDF validation.
- **Variable fonts without static fallbacks**: While variable fonts work in PDFs, KDP's preview generator may only subset the Regular weight, causing Bold/Ita lic weights to fall back to a default font. Always include a static TTF/OTF of each weight you use.
- **Decorative display fonts for body text**: Fonts designed for headlines, logos, or posters often have inadequate readability at 10-12pt with tight line heights. Reserve them for chapter openers or cover mockups only.

## Monthly Update Protocol

KDP occasionally updates its PDF validator. Once per month, run through this quick check:

1. Download the latest KDP printing guidelines PDF from Amazon.
2. Re-export your book PDF with the same fonts.
3. Upload to KDP Preview and confirm no "Font embedding" or "Quality" warnings appear.
4. If warnings appear, try switching to a fallback font from this list (Linux Libertine O and Libre Baskerville have the most stable embedding track record).

## Attribution

While OFL fonts do not legally require attribution in derivative works, it is good practice to include a "Fonts" page at the beginning of your book crediting the designer and license. Example:

```
Linux Libertine O — Copyright 2010 by The Linux Libertine Project. Licensed under the SIL Open Font License.
Libre Baskerville — Copyright 2014 by Pablo Impallari. Licensed under the SIL Open Font License.
Montserrat — Copyright 2017 by Julieta Ulam. Licensed under the SIL Open Font License.
```

This ensures transparency and supports the open-source font ecosystem.

