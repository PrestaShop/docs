---
title: UI tests
weight: 60
---

# UI Tests

UI tests have been built around PrestaShop in order to be able to verify whether new code changes do break an existing feature.

They work as follow
- setup a docker instance with an installed shop running
- start a browser
- pilot the browser to perform actions on the web interface on the shop: click links, fill form and submit them, read `<div>` content...

These UI tests simulate the behavior of a real user.

## Using UI tests to verify a PRs (Pull Requests)

Anyone can run the UI tests against a PR made on the Core repository. The **UI tests campaigns** workflow is part of the Core repository itself: you launch it from your own fork of PrestaShop, and it runs with the GitHub runners of your account.

To test your own PR:

1. On your fork, open the **Actions** tab and select the **UI tests campaigns** workflow
2. Click on **Run workflow** and select the branch of your PR in **Use workflow from**
3. Select the database and click on **Run workflow**

The workflow tests your branch merged into the target branch of your PR. You can also test the PR of someone else from your fork, by filling its number in **Pull request to test**, or launch the workflow from the command line: the [README of the UI tests](https://github.com/PrestaShop/PrestaShop/blob/develop/tests/UI/README.md#how-to-run-the-campaigns-on-github) describes every use case.

As we support MySQL and MariaDB in our UI tests, you have to launch 2 runs: the first one by selecting "mysql" in the database field, the second one by selecting "mariadb". PRs targeting the `8.2.x` branch are tested with MySQL only.

Keep the `develop` branch of your fork up to date (**Sync fork** button): the workflow is not listed on your fork otherwise.

UI tests will not inform you whether the change in your PR is valid but they will reassure you that your PR did not break one of the features that are being verified by them. So your PR, to the best of our knowledge, and limited by the tests scope, do not introduce an unwanted side-effect that breaks an existing behavior.

## Adding tests results in a PR

After running the tests, please post the link to your job run in your PR to give reviewers the link needed to verify the tests results.

The link will look like this:
```
https://github.com/<your account>/PrestaShop/actions/runs/...
```

### What happens if some of the tests fail?

Some of the UI tests scenario might fail for 3 reasons

1. Knowing failing test

It can happen some of the tests are failing because of a recent code change introduced in the branch. In that case, since your PR is based on the branch it will also cause the tests to fail.

The test will be fixed by [Software Developers in Test](https://www.prestashop-project.org/project-organization/people-and-roles/#software-developers-in-test).

If you think some UI tests are failing on your PR and this is not due to your code changes, please reach out to a Committer or Software Developer in Test for confirmation.

2. Incorrect failure

UI tests are code, and just like code they sometimes fail. Most common failures for UI tests are timeouts, when the piloted browser has been waiting for a `<div>` to be displayed and it does not, simply because the software is too slow. These are random issues.

The workflow runs the failing campaigns again by itself, a few times. If they are still failing, you can relaunch them and check if they do fail again.

3. Your PR does introduce an unwanted side-effect and break an existing behavior

If the tests fail it most likely indicate that the code changes you submitted in your PR introduce an unwanted side-effect that breaks an existing behavior. This is a great news: the issue was detected before the PR is merged. Open the tests logs to understand the scenario that was applied and follow it to reproduce the problem. Once you understand the problem, you can change your PR and fix it. Relaunching the tests after you have updated your PR will allow you to verify the problem is gone.

Scenarios will look like this:
```
BO - Catalog - Categories : Filter and quick edit Categories table
    ✔ should login in BO
    ✔ should go to 'Catalog > Categories' page
    ✔ should reset all filters and get number of Categories in BO
    Filter Categories table
      ✔ should filter by id_category '9'
      ✔ should reset all filters
      ✔ should filter by name 'Accessories'
      ✔ should reset all filters
      ✔ should filter by description 'Items and accessories for your desk'
      ✔ should reset all filters
```
