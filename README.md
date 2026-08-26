A single-file, self-contained job search tool powered by Claude AI. Download it, open it in your browser, enter your own Claude API key — and it searches for jobs, ranks them against your profile, and helps you tailor your resume on the spot.

No server. No signup. No data leaves your machine except calls to Anthropic's API using your own key.

What It Does
Searches for jobs across your target companies using Claude's web search
Ranks each role by fit percentage against your profile and resume
Suggests resume changes specific to each job — rephrase, reorder, add keywords
You approve, edit, or skip each change inline
Saves the tailored resume to your Desktop or Downloads folder
Quick Start
1. Get a Claude API Key
Go to console.anthropic.com
Sign in or create a free account
Go to API Keys → Create Key
Copy the key (starts with sk-ant-...)

Your API key is stored only in your browser's local storage. It is never sent anywhere except Anthropic's servers when you run a search.

2. Download the Tool
Download JobAgent.html from this repo
Open it in any modern browser (Chrome, Edge, Firefox, Safari)
3. Set Up Your Profile (one time only)

On first launch you will be asked for:

Claude API Key — your sk-ant-... key from step 1
Your Name — used for saved resume filenames
Your Role — e.g. Senior Software Engineer or Product Manager
Preferred Location — pick from the dropdown or type a custom city/region
Target Companies — comma separated, e.g. Google, Apple, Stripe, Databricks
Target Role Keywords — e.g. Senior Engineer, Staff Engineer, Backend
Your Master Resume — upload a .txt file or paste your resume text

Your profile is saved locally in your browser. You will not need to enter it again.

Daily Use
Open JobAgent.html in your browser
Click "Find Today's Jobs" — Claude searches across all your target companies
Jobs are ranked by fit score — highest match at the top
Click "Build Resume" on any job — Claude analyzes the JD against your resume
Review suggested changes on the right panel:
✓ Approve — include this change in the saved file
✏️ Edit — modify the suggestion before approving
✕ Skip — exclude this change
Click "Save Resume" — saves a .txt file with your base resume + all approved changes
File Save Behaviour
Browser Support	What Happens
Chrome / Edge (modern)	Opens a native file picker — choose Desktop, Downloads, or any folder
Firefox / Safari	Downloads directly to your Downloads folder
Settings

Click the ⚙ Settings icon in the top bar to update:

API key
Name, role, location
Target companies and keywords
Master resume content

Click ⚠ Reset to clear everything and start fresh.

Privacy
Your API key, profile, and resume are stored in your browser's local storage only
Nothing is stored on any server
The only external calls made are to Anthropic's API (api.anthropic.com) using your own key
Claude uses its web search capability to find job postings — no job board account needed
Requirements
A modern browser (Chrome 89+, Edge 89+, Firefox 90+, Safari 15+)
An Anthropic API key (get one free)
Internet connection (for Claude API calls and job search)
Cost

Each job search run uses approximately $0.05–$0.15 of Claude API credits depending on how many companies you search. Resume analysis per job costs approximately $0.02–$0.05.

Anthropic offers free credits to new accounts. Check anthropic.com/pricing for current rates.

Limitations
Job results depend on Claude's web search — very recent postings (last few hours) may not appear
Resume save is a .txt file with structured change notes — you apply the changes to your actual resume document
Works best with a detailed master resume (more content = better tailored suggestions)
Contributing

Pull requests welcome. Keep it single-file — the entire tool should remain one .html file with no external dependencies.

License

MIT — free to use, modify, and share.
