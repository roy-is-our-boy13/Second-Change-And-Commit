# Second-Change-And-Commit

## Contact feature: `feature/contact`

Created `feature/contact`, added `contact.html` with a required name, email,
and message form, and added a styled Contact button to the Home navigation.
The form is a template and is not connected to a message-sending service. The
change was committed with:

```bash
git switch -c feature/contact
git add Home.html contact.html
git commit -m "Add contact page and update navigation links"
```

## About feature: `feature/second-change`

Created `feature/second-change` and added `About.html` with site navigation,
an About Us heading, introductory text, a link to the Contact page, and a
footer. The change was committed with:

```bash
git switch -c feature/second-change
git add About.html
git commit -m "Add About page with navigation and content"
```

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
