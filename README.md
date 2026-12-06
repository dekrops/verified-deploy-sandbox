# verified-deploy-sandbox

A public sandbox for trying Verified's deploy gate (preview): before a workflow job deploys to the
`production` environment, GitHub asks Verified, and Verified answers by a signed rule:

- only code that passed the merge gate deploys to `production`;
- only from the default branch.

The "deploy" here only prints the commit it would ship. Nothing is deployed anywhere.

Test 1: a push straight to main.

Test 3: a pull request merged while it is held.

Test 4: a pull request merged after it passed.
