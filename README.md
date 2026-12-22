# Second-Change-And-Commit

## Shop feature: merge a branch into `main`

Created `feature/third-change` from `main`, added the Shop page and its Home
navigation link, then fast-forwarded `main` to include the feature branch:

```bash
git switch -c feature/third-change
# Make the Shop page and Home navigation changes
git add Home.html shop.html
git commit -m "Add Shop page with product listings and update navigation"

git switch main
git merge --ff-only feature/third-change
```

## Hello feature: merge through a pull request

Created `feature/hello-and-hi` from the updated `main`, added the Hello page
and Home button, then opened and merged a pull request targeting `main`:

```bash
git switch -c feature/hello-and-hi
git add Hello.html
git commit -m "Add Hello page with welcome message and basic HTML structure"
git add Home.html
git commit -m "Add Hello button to Home page navigation"
git push -u origin feature/hello-and-hi

gh pr create --base main --head feature/hello-and-hi \
  --title "Add Hello page" \
  --body "Add a basic Hello page with a welcome heading and paragraph."
gh pr merge 1 --merge

git switch main
git pull --ff-only origin main
```

The Shop branch was merged directly into local `main`; the Hello branch was
merged into `main` through pull request #1. Both workflows used `main` as the
base branch; there was no `develop` branch in this workflow.
