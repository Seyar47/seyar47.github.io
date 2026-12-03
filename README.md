# Ahmad Mahmodi's portfolio

A static GitHub Pages site. Everything the page needs is in `index.html`. There are no dependencies or build commands.

## Publish to seyar47.github.io

1. [Create a GitHub repository](https://github.com/new) called `seyar47.github.io`. Choose Public for a standard free GitHub Pages site.
2. Upload **index.html** to the repository root. If you downloaded a ZIP, extract it first; don't upload the ZIP as the website.
3. Go to **Settings → Pages**. Set **Source** to **Deploy from a branch**, select **main** and **/(root)**, and save.
4. GitHub will show the address under **Settings → Pages** once the deployment completes: <https://seyar47.github.io/>.

[Official GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)

## Post your résumé

1. Save a public copy of the PDF as `resume.pdf`. Remove anything you do not want public, such as your street address or personal phone number.
2. In your GitHub repo, choose **Add file → Upload files**, upload it beside `index.html`, and commit.
3. Edit `index.html`. Find `id="resume-pdf"` and remove `hidden` from the link. Remove the paragraph with `id="resume-placeholder"`. Commit the edit. To update the PDF later, just replace `resume.pdf`.

## Add a project or coursework

- **Project:** Edit `index.html` and copy one `<article>` in the Selected Projects section. Update the title, technologies, description, link address, and link label.
- **Coursework:** To share a report you have permission to post, upload the PDF at the repository root (e.g. `architecture-report.pdf`) and add a link inside the coursework list, for example: `<a href="./architecture-report.pdf">Architecture report (PDF)</a>`. Don't publish restricted class materials, assignment solutions, transcripts, or private information.
- **Preview:** Open `index.html` in a browser. The layout and navigation work offline. The GitHub links need internet.
