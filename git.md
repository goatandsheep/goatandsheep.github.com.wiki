## Cleaning your local workspace

1. `git reset --hard`
2. `git clean -f -d`

## Branching

### Move to new branch

1. Create new branch: `git branch <branch_name>`
2. Move to branch: `git checkout <branch_name>`

### Deleting a branch

#### After merging

1. Merge your changes
2. Push deletion to `remote`: `git push origin -d <branch_name>` (`git push origin --delete <branch_name>`)
3. `git branch -d <branch_name>`

#### Otherwise

1. Clean your local workspace
2. Push forced deletion to `remote`: `git push origin -D <branch_name>` (`git push origin --delete --force <branch_name>`)
3. `git branch -D <branch_name>`