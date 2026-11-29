# Shortlist for Mac and Windows

Shortlist is a local workspace for finding jobs that fit a résumé, tailoring the application with evidence from your work, and tracking what happens after you apply. This repository hosts the public download page and release assets.

[Mac download](https://github.com/Sourcekek/shortlist/releases/latest/download/Shortlist.dmg) · [Windows x64 download](https://github.com/Sourcekek/shortlist/releases/latest/download/Shortlist-Windows-x64.zip) · [Release notes](https://github.com/Sourcekek/shortlist/releases)

## Install

- **Mac.** On Apple Silicon with macOS 13 or later, open the disk image and drag Shortlist into Applications.
- **Windows.** Extract the entire ZIP to a permanent folder. Open `Shortlist.exe` and keep the extracted files together. Use 64-bit Windows with .NET Framework 4.8 or later and Microsoft Edge WebView2 Runtime. Microsoft offers the [Evergreen runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). The Windows launcher is unsigned. Windows or a managed device may show an unknown-publisher notice or restrict launch.

## First run

1. On the Opportunity desk, open Forma Studio and choose **Application packet**. Preview the reviewed fictional example or export a copy.
2. Switch to **Private workspace** for your own search. Open **Résumés** and upload one or more text-based PDF, DOCX or TXT files, or paste your experience. In **Discover jobs**, select the résumé to search with.
3. Set the slider from **Close to my résumé** to **Branch out**, add roles or skills you want to explore and choose your filters. Read the match reasons and save a job. In **Application packet**, choose résumé evidence, confirm the passages, then draft, review and approve the exact documents for export. Submit the files through the employer’s channel, then record the outcome and next action.

## Features in this release

| Area | What you can do |
| --- | --- |
| Résumés | Upload several files (up to 5 MB each) or paste text. Inspect and edit the extracted text, rename or remove an entry, and choose a résumé for each search. Scanned images need pasted text. |
| Discover jobs | Search current public listings from Jobicy, Remote OK, Himalayas and NYC Jobs. Set search breadth and written guidance, posting age, minimum relevance, location, remote/hybrid/on-site preference and annual pay. A disclosed range qualifies when it reaches your floor in the chosen currency. You can include unknown pay. Read match reasons and source status, open the original listing or save it to the desk. |
| Opportunities | Paste a posting or import an individual public Greenhouse job URL. Save employer, requisition, source, location, work mode and salary range. Matching requisitions or recognized source URLs resolve to the saved role. |
| Search and triage | Search your saved opportunities. Filter by stage or priority and sort by last update, company or next due date. Set fresh and expanded posting windows (24 and 48 hours by default), compare disclosed pay to your floor and target, and flag work-mode differences and excluded sources. An unknown publication date stays unverified. |
| Evidence and drafting | Store confirmed accomplishments with source notes. Scope an entry to one role or reuse it, revise it or retire it. The draft suggests up to five eligible entries using words in the title and posting. Choose or tailor them, edit a headline and summary, and add a cover note or screening answers. |
| Review and export | Preview the PDF, record critique, revise and approve a specific version. Export the approved PDF, plain-text résumé, optional supporting materials and a file-hash manifest. Earlier packet versions remain available. |
| Agent handoff | Export a JSON brief for a single role. Import a returned draft or critique from your chosen agent. The app validates the role, version context and evidence references. |
| Follow-up | Set priorities, holds, next actions and due dates. Track application reports, sent emails, receipts, interviews, offer decisions, start dates and closure in a role’s activity history. |
| Interview preparation | Open a saved opportunity and confirm the résumé you submitted. Add the interview details and generate a desk card, technical guide, timed practice, coach key and locally narrated audio with a transcript. Construction cost implementation roles include an editable client lab and three listening programs. Add a previously reviewed manual, templates or audiobook to a new edition. Preview and play in the app or download a versioned offline ZIP with the source records. The quick study sheet and intensive preparation slots are also available. |
| Workspaces | Try the fictional demo or switch to an empty private workspace. Set profile and contact preferences, create separate workspace folders, and back up or restore a private workspace. |

Discovery runs when you search and covers a limited set of recent listings from each available source. Jobicy, Remote OK and Himalayas specialize in remote roles. On-site and hybrid coverage comes from New York City agencies. The app shows the top 60 qualifying matches. The Windows PDF renderer uses the bundled fonts. Some scripts, including Chinese and Arabic, require the Mac renderer. You submit the approved application through the employer’s own channel.

## Data and sharing

Shortlist keeps its demo and private workspace in separate local databases. The defaults are `~/Library/Application Support/Shortlist` on Mac and `%LOCALAPPDATA%\Shortlist` on Windows. Use Preferences to export a workspace backup. Backups, role briefs and exported packets can contain information you entered.

Search requests public listings and ranks them on your device. Boards receive ordinary network requests. Résumé text, guidance and filter values stay local. An optional Greenhouse import fetches a public job posting. Update checks request the release manifest from GitHub. You decide when to share a role brief with an agent or your application files with an employer.

## Updates

Use **Check for Updates** in the app or visit the [latest release](https://github.com/Sourcekek/shortlist/releases/latest). On Mac, automatic checks are optional. On Windows, use the Help menu. Quit Shortlist before replacing the Mac application or extracting the updated Windows app into a fresh folder. Your data stays in the workspace directory.

[Mac update feed](https://github.com/Sourcekek/shortlist/releases/latest/download/update.json) · [Windows update feed](https://github.com/Sourcekek/shortlist/releases/latest/download/update-windows.json)
