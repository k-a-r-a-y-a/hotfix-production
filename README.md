# Hotfix Production - Emergency Bug Fix Lab

## Scenario
Production outage occurred while feature development was in progress.

## Workflow

### 1. Stash Unfinished Feature Work
git stash push -m "payment gateway feature"

#Key Commands

git stash  -	 Save unfinished work
git checkout -b hotfix  --Create hotfix branch
git tag -a 	--Mark release version
git stash pop	 --Restore saved work
Best Practices
Always branch from main for hotfixes

Tag every production hotfix

Stash before switching contexts

Test fix before merging
