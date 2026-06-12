# Git Cheatsheet

## GitHub CLI Login (one time)
gh auth login
## Choose: GitHub.com > HTTPS > Yes > Paste token

## Generate token at:
## github.com > Settings > Developer settings > 
## Personal access tokens > Tokens (classic)
## Scopes needed: repo, read:org, workflow

## Create Repository (GitHub CLI)
gh repo create repo-name --public --add-readme --clone

## Clone existing repository
git clone https://github.com/username/repo-name.git

## Git Identity Setup (one time)
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

## Save credentials (one time)
git config --global credential.helper store

## Daily Workflow
git status
git add .
git commit -m "message"
git push

## Branching
git branch
git checkout develop
git checkout -b feature/name
git branch -d name
git push origin --delete name

## Merging
git checkout develop
git merge feature/name

## Get latest code
git pull

## First push of new branch
git push -u origin branchname
