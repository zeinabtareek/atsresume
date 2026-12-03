# ATS Resume Builder

**Edit a résumé, see the layout update as you type, and save a clean A4 PDF.**

[Open the live builder ↗](https://atsresume.vercel.app/) · [View the source](./src)

| ✍️ Draft | 👀 Preview | 📄 Export |
| --- | --- | --- |
| Add experience, education, projects, skills, and certifications. | See edits in the résumé preview without leaving the form. | Save your work as JSON, or use the browser’s print dialog to save an A4 PDF. |

## Try it in three steps

1. **Replace the sample content** with your own summary, skills, and experience.
2. **Check the live preview.** Save a JSON copy if you want to resume editing later; import that file to restore your work.
3. **Print → Save as PDF.** Check the page breaks and confirm you can select the text in your exported PDF before you submit it.

This is an **ATS-friendly layout**, not an ATS scoring engine. A clean structure helps with readability, but no layout guarantees a score or how a given employer’s screening system will parse the file.

## Under the hood

The form and preview share résumé state through React Context. JSON import/export is handled in the browser, and PDF output uses the browser print flow. Built with **Next.js 15, React 18, and Tailwind CSS 3**.

## Run locally

```bash
git clone https://github.com/zeinabtareek/atsresume.git
cd atsresume
yarn install --frozen-lockfile
yarn dev
```

Open [localhost:3000](http://localhost:3000).

Built by [Zeinab Tarek](https://github.com/zeinabtareek).
