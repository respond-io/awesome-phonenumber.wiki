The goal of this document is to answer the following questions:
1. Why do we need this repo?
2. What does it do?
3. How are we maintaining and how does this repo work?

# Why

For phone number formatting and validation we have always relied on external libraries (libphonenumber by Google), one such library that we previously relied on [intl-tel-input](https://intl-tel-input.com/) which was extremely slow, and would hang the platform in case someone tried to use the phone field. So we had to find something more reliable and efficient that we can use in it's place. Enter [awesome-phonenumber](https://github.com/grantila/awesome-phonenumber) which is extremely efficient and had the right tools for us to migrate.

But the problem with this library is that it is not always upto date with Google's libphonenumber metadata changes, so we ended up forking it from the original author and releasing it under `@respond-io/` npm package

# What

This repo is responsible for phone number formatting/validation for both FE and BE implementation, both rely on this library to implement their features. At this moment this repo is only responsible for maintaining and updating Google's metadata changes.

# How

Since this repo is a fork of the original library, we just stripped it of some workflows coming from the original author and added some of our own. Currently we have a scheduled workflow that triggers every midnight, fetches the latest details from Google's libphonenumber and builds this project with the newest changes [workflow](https://github.com/respond-io/awesome-phonenumber/blob/master/.github/workflows/fetch_latest_version.yml) the workflow works by comparing the tag from the Google's libphonenumber repo and the version saved in our [version](https://github.com/respond-io/awesome-phonenumber/blob/master/libphonenumber.version) if it detects version mismatch, it sets it to the latest version and rebuilds the code and creates a PR [example](https://github.com/respond-io/awesome-phonenumber/pull/68). Once merged we have a workflow that releases a version. After release each team is responsible for merging the latest version into their own repo.

# Steps to Update Awesome-Phonenumber on the Respond-io-web

1. Get notified on Slack that **[Awesome-Phonenumber](https://github.com/respond-io/awesome-phonenumber)** needs an update, then decide which flight will include the changes.
2. In the **[Awesome-Phonenumber](https://github.com/respond-io/awesome-phonenumber)** repository, merge the changes proposed, and merge the new PR to trigger a new release build, total two PRs.
3. In the **[respond-io-web](https://github.com/respond-io/respond-io-web)** repository, a Dependabot PR will be created once a new package version is detected. Open the PR and change the target branch and merge it.
4. After merging, run a smoke test to ensure phone number validation is still working as expected.
