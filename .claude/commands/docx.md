---
name: docx
description: "Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx files). Triggers: any mention of 'Word doc', '.docx', requests for professional documents with formatting, extracting content from Word files, tracked changes, or converting content into a polished Word document."
source: https://github.com/anthropics/skills/tree/main/skills/docx
author: Anthropic (official)
vetted: true
verdict: INSTALL - Official Anthropic skill, no API keys, uses docx-js and pandoc locally
---

# DOCX Skill

## Quick Reference

| Task | Approach |
|------|----------|
| Read/analyze content | `pandoc` or unpack XML |
| Create new document | Use `docx-js` (JavaScript) |
| Edit existing document | Unpack → edit XML → repack |
| Convert .doc to .docx | LibreOffice conversion script |

## Reading Content

```bash
# Text extraction with tracked changes
pandoc --track-changes=all document.docx -o output.md

# Raw XML access
python scripts/office/unpack.py document.docx unpacked/

# Convert to images for visual review
python scripts/office/soffice.py --headless --convert-to pdf document.docx
pdftoppm -jpeg -r 150 document.pdf page
```

## Creating New Documents (docx-js)

Install: `npm install -g docx`

```javascript
const { Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
        Header, Footer, AlignmentType, HeadingLevel, BorderStyle, 
        WidthType, ShadingType, PageNumber, PageBreak } = require('docx');
const fs = require('fs');

const doc = new Document({
  sections: [{
    properties: {
      page: {
        size: {
          width: 12240,   // 8.5 inches (US Letter)
          height: 15840   // 11 inches
        },
        margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 }
      }
    },
    children: [/* content */]
  }]
});

Packer.toBuffer(doc).then(buffer => fs.writeFileSync("document.docx", buffer));
```

**CRITICAL**: docx-js defaults to A4 — always set page size explicitly.

## Styles and Typography

```javascript
const doc = new Document({
  styles: {
    default: { document: { run: { font: "Arial", size: 24 } } }, // 12pt default
    paragraphStyles: [
      { id: "Heading1", name: "Heading 1", basedOn: "Normal",
        run: { size: 32, bold: true, font: "Arial" },
        paragraph: { spacing: { before: 240, after: 240 }, outlineLevel: 0 } },
      { id: "Heading2", name: "Heading 2", basedOn: "Normal",
        run: { size: 28, bold: true, font: "Arial" },
        paragraph: { spacing: { before: 180, after: 180 }, outlineLevel: 1 } },
    ]
  },
  sections: [{ children: [] }]
});
```

## Lists (NEVER use unicode bullets)

```javascript
// ❌ WRONG
new Paragraph({ children: [new TextRun("• Item")] })

// ✅ CORRECT
const doc = new Document({
  numbering: {
    config: [
      { reference: "bullets",
        levels: [{ level: 0, format: LevelFormat.BULLET, text: "•",
          style: { paragraph: { indent: { left: 720, hanging: 360 } } } }] },
    ]
  },
  sections: [{
    children: [
      new Paragraph({ numbering: { reference: "bullets", level: 0 },
        children: [new TextRun("Bullet item")] }),
    ]
  }]
});
```

## Tables

```javascript
// CRITICAL: Always set both table width AND cell width
const border = { style: BorderStyle.SINGLE, size: 1, color: "CCCCCC" };
const borders = { top: border, bottom: border, left: border, right: border };

new Table({
  width: { size: 9360, type: WidthType.DXA }, // Full content width
  columnWidths: [4680, 4680], // Must sum to table width
  rows: [
    new TableRow({
      children: [
        new TableCell({
          borders,
          width: { size: 4680, type: WidthType.DXA }, // Also set on each cell
          shading: { fill: "D5E8F0", type: ShadingType.CLEAR }, // CLEAR not SOLID
          margins: { top: 80, bottom: 80, left: 120, right: 120 },
          children: [new Paragraph({ children: [new TextRun("Cell content")] })]
        })
      ]
    })
  ]
})
```

## Validation

Always validate after creating:
```bash
python scripts/office/validate.py document.docx
```

If validation fails: unpack, fix the XML, repack.

## Common Use Cases for DRVN

```
Create a professional supplier agreement template as a .docx file.
Include: parties, product specs, pricing terms, payment schedule, 
exclusivity clause, and signature blocks.
```

```
Create a brand style guide document (.docx) for DRVN.
Include: brand colors (hex codes), typography rules, logo usage, 
tone of voice, and do/don't examples. Make it look polished.
```

```
Read this product spec sheet (supplier.docx) and extract all 
product dimensions, materials, and MOQ information into a table.
```
