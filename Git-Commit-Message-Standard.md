## Git Commit Message Standard

First Word | Meaning
-- | --
Add: | Create a capability e.g. feature, test, dependency.
Del: | Remove a capability e.g. feature, test, dependency.
Fix: | Fix an issue e.g. bug, typo, accident, misstatement.
Make: | Change the build process
Start: | Begin doing something; e.g. create a new function.
Stop: | End doing something; e.g. create a new function.
Refactor: | A code change that has no effect to execution e.g. change var name
Norm: | refactoring according to School 42 coding style

## Examples
```bash
git commit -m"Start: is_valid_input()"  
git commit -m"Stop: is_valid_input(), end day commit"  
git commit -m"Add: is_valid_input()"  
git commit -m"Del: putchar(), no need in project"  
```