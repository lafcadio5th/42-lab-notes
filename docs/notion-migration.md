# Notion → AFFiNE Migration

For 1:1 meeting notes (mostly text, occasional screenshots).

## Export from Notion

1. Notion → **Settings** → **Export all workspace content**
2. Format: **HTML** (not Markdown)
3. Enable **Include subpages**
4. Download the `.zip` file

> HTML export preserves page hierarchy and attachments better than Markdown for this use case.

## Import into AFFiNE

1. Open https://notes.the-42-lab.com
2. Create a workspace (e.g. `老闆 1:1 筆記`)
3. Sidebar → **Import**
4. Choose **Notion** import
5. Upload the exported `.zip`
6. Review imported pages; fix formatting if needed

## Suggested organization

```
📁 老闆 1:1 筆記
├── 📁 2024
├── 📁 2025
├── 📁 2026
└── 📊 會議索引 (optional database view)
```

## Timeline

| When | Action |
|------|--------|
| Now | Test import with one month of notes |
| Aug–Sep 2026 | Full export + import test |
| Oct–Nov 2026 | Switch daily use to AFFiNE |
| Dec 2026 | Cancel Notion Plus |

## References

- [AFFiNE Notion import guide](https://affine.pro/blog/import-your-data-from-notion-into-affine)
