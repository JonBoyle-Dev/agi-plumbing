# AGI Plumbing website

The website for AGI Plumbing, built by digitalizeMe. It's a draft until Andrew has confirmed his details.

It's one page of plain HTML, CSS and JavaScript, with nothing to install. Open `index.html` in a browser to view it.

## Still to confirm

Search `index.html` for `class="tc"` to find each yellow label:

- Services offered, and the examples for corporate, commercial and residential customers
- Andrew's story
- Registration number, photos of jobs and customer reviews
- That 073 707 8958 is on WhatsApp. The number is set in the `wa.me` links and in `WA` in the script
- Working hours, emergency call-outs and areas covered

Andrew should also check the "what to do first" steps, under `FIX` in the script.

## Before it goes live

1. Replace or remove every yellow label.
2. Remove the draft bar (`class="draft"`).
3. Remove the `robots` line near the top, so Google can list the site.

## Put it live on cPanel hosting

`.cpanel.yml` copies `index.html` into `public_html/agiplumbing`. Change that path to match the folder cPanel creates for the domain, then use **Git Version Control > Manage > Pull or Deploy > Deploy HEAD Commit**.
