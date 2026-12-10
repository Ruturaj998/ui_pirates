# Submission guide
**Deadline: minute 45.** Reserve the last few minutes before the deadline for submission. Use your GitHub username as your unique folder identifier. Do not publish registration numbers or private contact details.

## Option A — GitHub browser (no terminal)
1. Sign in to GitHub and open the official repository shared by the organizer.
2. Click Fork, then Create fork. Open your fork, not the original repository.
3. From the branch selector create a branch named `submission-YOUR-USERNAME` from `main`.
4. Select Add file > Create new file. Enter `submissions/YOUR-USERNAME/README.md` as the filename. Copy the content of `templates/PROJECT_README.md` and fill it in, including the shareable prototype link and AI evidence. Commit to your submission branch.
5. Optionally add screenshots or source files via Add file > Upload files inside your own folder. Use the AI_USAGE template if more detail is needed.
6. Open Pull requests > New pull request (or Compare & pull request). Choose the official repository and `main` as base; choose your fork and submission branch as head. Use compare across forks if needed.
7. Fill the PR template, create the pull request, and verify it appears in the official repository. Save the PR URL.

## Option B — Git CLI (coded projects)
Fork the official repository first. Replace YOUR-USERNAME and YOUR-REPO with your actual fork owner and repository name.
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
git switch -c submission-YOUR-USERNAME
mkdir submissions/YOUR-USERNAME
```
Use your editor to create `submissions/YOUR-USERNAME/README.md` from the template. Place your project source inside `submissions/YOUR-USERNAME/project/` and optional screenshots and AI_USAGE.md alongside it. Do not copy a nested `.git` folder, node_modules or secrets. Include setup instructions for coded projects.
```bash
git add submissions/YOUR-USERNAME/
git commit -m "Submit UI Pirates project"
git push -u origin submission-YOUR-USERNAME
```
Open GitHub and follow steps 6–7 of Option A. A push alone is not a submission.

## Final checks
- Prototype opens in a signed-out browser or is explicitly accessible to evaluators.
- README contains AI evidence and explains the interaction or responsive state.
- PR targets the official repository and contains only your own submission.
- No post-deadline edits to the submitted version; preserve a snapshot of external prototypes where possible.

If GitHub or internet access fails, notify the organizer before the deadline and use the backup method announced at briefing. No backup URL is configured in this kit.
