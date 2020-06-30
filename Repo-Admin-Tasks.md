### Required Status Check

---


Added feature to `master` branch to make sure tests must pass before merging.

Steps:
1. Go to `Settings` tab 
2. Go to Left Navigation Menu and choose `Branches`
3. Under `Branch protection rules`, will list the branches with rules. (If no rules exist, may need to `Add rule`)
4. Under `Protect matching branches`, select `Require status checks to pass before merging` also select `Require branches to be up to date before merging`
5. Lastly, select status checks that should be required

[Source (Github)](https://help.github.com/en/github/administering-a-repository/about-required-status-checks)