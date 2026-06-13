
# Launch
# if you don't have the repo locally yet, the bundle itself is clonable:
git clone launchpadia-full.bundle launchpadia
cd launchpadia
git checkout claude/tender-hamilton-whkhqd

# point it at GitHub (create the repo first, or use gh):
gh repo create launchpadia --private --source=. --remote=origin
# ...or manually: git remote add origin git@github.com:<you>/launchpadia.git

git push -u origin claude/tender-hamilton-whkhqd
