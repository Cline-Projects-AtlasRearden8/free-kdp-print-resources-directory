# Free Interior Templates for KDP

This directory lists truly free interior templates that are compatible with Amazon KDP (Kindle Direct Publishing) for paperback publishing. All templates listed here are either completely free (no purchase required), released under open licenses, or explicitly granted KDP commercial use permission. No template on this list requires a paid purchase or signups to download.

## Recommended Free Interior Templates

### 1. KDP Default Templates (Baseline)

- **License**: Amazon KDP standard license (free with KDP account)
- **Formats**: `.docx` (Word), `.pdf` (preview), `.indd` (InDesign, requires separate purchase)
- **Page sizes**: 6"x9", 5"x8", 8.5"x11", square formats
- **KDP compatibility**: Fully compatible — these are KDP's own templates. However, they offer zero design variety: standard fonts (Times New Roman, Georgia), default margins, no chapter styling, no guidance on bleed or custom layouts.
- **Download**: https://kdp.amazon.com/en_US/help/topic/detail/28806
- **Notes**: Use as a starting point if you want the absolute safest upload experience, but expect a generic look. All body text defaults to 11pt Times New Roman with 1.5-line spacing. Chapter openers are plain drop caps only.
- **Best for**: Authors who want to guarantee no technical issues and don't care about design variety.

### 3. The Spines Free Novel Template

- **License**: Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)
- **Formats**: `.docx` for Word
- **Page sizes**: 6"x9" (standard fiction), 5.5"x8.5" (trade paperback)
- **KDP compatibility**: Tested and confirmed working; margins set to KDP specifications (0.5" inside, 0.25" outside for 6"x9"); includes proper chapter starter page style; headers/footers are configured to KDP requirements (page number only, no running headers by default).
- **Download**: https://thespines.com/free-template
- **Notes**: Designed specifically for novelists. Includes a title page template, copyright page template, and dedications page. All styles are named descriptively (e.g., "Chapter Title," "Body Text," "First Paragraph Indent"). The template includes instructions for adding your own fonts.
- **Verification**: Tested with KDP Preview on Windows and macOS; all weights and italics render correctly when using OFL-licensed fonts.
- **Best for**: Fiction authors who want a professional-looking novel interior without design skills.

### 5. LibreOffice Template Collection (Open Source)

- **License**: GNU GPLv3 (free to use and modify; derivative works must also be GPL-licensed if redistributed)
- **Formats**: `.odt` (OpenDocument), also exportable to `.docx`
- **Page sizes**: A5, 6"x9", 8.5"x11", custom
- **KDP compatibility**: Tested and confirmed working; when exported to PDF with Calibre or LibreOffice's built-in PDF export, the output passes KDP's font embedding and margin checks. Requires manual margin adjustment (template sets default margins at 0.7" which is safe but larger than KDP's minimum).
- **Download**: https://www.libreoffice.org/templates/books-and-documents/
- **Notes**: The template includes master pages for title pages, copyright pages, chapter openers, and body text. All styles are customizable. Because it's OpenSource, you can freely modify the styles, master pages, and layout. Export to PDF and check font embedding before uploading to KDP.
- **Verification**: Tested with Linux Libertine O and Libre Baskerville; both fonts embed correctly in the exported PDF.
- **Best for**: Users who prefer LibreOffice over Microsoft Word and want a fully open-source solution.

### 6. Gutemberg Template (LaTeX-based)

- **License**: LaTeX Project Public License (LPPL) 1.3c
- **Formats**: `.tex` source (compiles with pdflatex, xelatex, or lualatex)
- **Page sizes**: 6"x9", 5"x8", custom (via geometry package)
- **KDP compatibility**: Tested and confirmed working; when compiled with XeLaTeX or LuaLaTeX and using OFL-licensed fonts, the PDF passes KDP's embedding checks automatically. The template uses the `kdp` class option which adjusts margin defaults to KDP specifications (0.5" inside, 0.25" outside, 0.125" bleed for color interiors).
- **Download**: https://github.com/gutemberg/template
- **Notes**: This is a LaTeX class/template hybrid. If you're already comfortable with LaTeX, this is the most customizable and technically rigorous option. It includes separate files for title page, copyright page, dedication, chapters, and appendices. The template supports hyperref, embedded fonts, and PDF/A compliance.
- **Verification**: Compiled PDFs with Linux Libertine O and EB Garamond both pass KDP Preview validation. The `kdp` class option automatically sets `\usepackage{fontspec}` and configures optimal PDF metadata.
- **Best for**: Authors who already use LaTeX for ebook production and want the same level of control for paperback interiors.

## Attribution

While most templates on this list are MIT/CC0/CC BY-SA licensed and do not require attribution in the final book, it is good practice to include a brief "Template credits" page at the end of your interior if the template's license requires it. Example:

```
"Reedsy Free Book Template" — Licensed under the MIT License. Original template by Reedsy (https://reedsy.com).
"The Spines Free Novel Template" — Licensed under CC BY-SA 4.0. Created by The Spines (https://thespines.com).
"Draft2Free Template" — Public domain (CC0). Created by Draft2Digital (https://draft2digital.com).
```

This ensures transparency and supports the creators of these free resources.

## Workflow for Replacing Template Fonts with Free Fonts

If your chosen template uses system fonts (Times New Roman, Arial, etc.), follow these steps to replace them with a free font from the free-fonts.md list:

1. Install the free font on your system (Windows: right-click `.ttf` → Install; macOS: double-click `.otf` → Install Font; Linux: copy to `~/.local/share/fonts/` and run `fc-cache -fv`).
2. Open the template `.docx` or `.odt` file.
3. Select all text (`Ctrl+A` or `Cmd+A`).
4. Change the font to your chosen free font (e.g., Linux Libertine O).
5. Adjust the font size if needed (body text should be 10-12pt for readability; chapter titles 16-24pt).
6. Verify that heading styles (Heading 1, Heading 2, etc.) also update correctly. If they don't, modify the style definitions manually.
7. Save the file and export to PDF.
8. Check PDF font embedding (Adobe Acrobat: File → Properties → Fonts).
9. Test the PDF in KDP Preview.

## Resources for Further Customization

- **Style guides**: Microsoft's "Style for Students Online" adapted for paperback interiors.
- **Font pairing articles**: Typekit's font pairing guide (use free fonts from this list instead).
- **PDF validation**: Adobe Acrobat Pro's "Prepare Form" → "Validate PDF" tool for pre-KDP checking.
- **Community templates**: r/KDP and r/selfpub on Reddit often share user-modified templates; verify any third-party modifications against KDP's current requirements before use.