# How do I go about staging and releasing finished versions when I'm done with a project?


At Linum, we follow a rigid CI/CD automation concept which makes it easy for all our team members to upload and propose new app versions to staging. This is part of our efforts to follow a **Fast Testing** strategy. Once the core of a (new) feature is developed, we can and should quickly ship it in our beta tracks to let our test user base find all the new bugs.

The following steps are meant as a check list that you can use to make sure that you build a successful new version. The signing and uploading process is done automatically, so no need to ask us for any keys, passwords, or encryption files - its not like we would hand them to you in the first place.

## Step 1: Finish your project and merge to `development`

- [ ] **Finish your work**. Do not ship a new version if you are aware of runtime issues, even if it is "just" testing. You won't make it past our automated code analysis anyways, and the stores we ship to only accept code that runs well. Additionally, **only create a new version if it makes sense intuitively**. A half-finished feature that cannot be used even in a rudimentary (MVP) way is not worth shipping. In a similar way, if you only changed the color of some button borders, this is not worth making our users update the app yet!

- [ ] **Open a pull request.** This request **should NOT!!!** include incrementing app version numbers yet. You will do that later! Make sure that all test run without errors, ask someone from your team to approve the code changes with the traditional "Der Lachs löppt" message, and auto-merge the request to `development`.

> **Note:** This might be a good time to quickly go over what the `development` branch is used for: It should contain the latest **stable**, **untested** version of our app. This means that the branch could technically have multiple new features added that have not been rolled out to our beta testers yet and, at some point, will be rolled out under the same version code. At some point, when the amount of new stuff justifies an update, **then** we will perform the deployment.

> You think that time has come? Great! Go on with Step 2. If not, you're done here :)

## Step 2: Create and merge "Version Signing Branch"

The term "Signing" may be misleading here, as you are not _actually_ signing the app. However, consider it the final adjustments to the `development` branch before deployment.

- [ ] Create a new branch from `development`. Call it `signing/[insert the new version number here]`

> **Which version number should I use?** At Linum, we use the concept of [Semantic Versioning](https://semver.org/) wherever possible.

- [ ] Change the old app version number to the new one in the following files: 

| File | What you need to edit |
| ---- | --------------------- |
| `pubspec.yaml` | "version" key |
| `SECURITY.md` | Add new version to table, update compatibilities with older versions if necessary |


> **Important!** The app version number has the following format: [versionnumber x.x.x]+[buildnumber] (e.g.: 1.2.1+19). The version number is the version of the app code, while the build number is just a preceding integer which is consecutively incremental (to make sure that each release is unique). For example, it could happen that we try to roll out a "2.0.0" of the app, and since the last rollout had the build number 19, we call the new version "2.0.0+20". However, while the release works in iOS, we encounter issues on Android. After fixing the problem (unrelated to the app code, thus no incrementing the version number), the app version number deployed to the Play Store will be: "2.0.0+21".

- [ ] Update the `README.md` and add the latest changelog

- [ ] Merge the branch to `development` as usual

## Step 3: Open a pull request to `staging`

- [ ] Open a new PR with the base `staging` and compare `development`. With this action, you will automatically trigger the deployment process.

In this phase, there will be some initial code checks which need to pass before moving on. If everything seems alright, the PR **must** be approved by @damattl or @NightmindOfficial before the upload and signing process starts.

After the PR is merged, you have successfully uploaded the new version to our iOS TestFlight program and Android Open Beta tracks - congratulations! 🎉 

However, you are not quite done yet...

## Step 4: Create a GitHub release

This step is important to remember as it is pretty much the only thing which does not happen automatically for you. After the new app version has been merged to `staging`, we should always create a "save point" in the code to mark it - in other words, **creating a release**. To do that, perform the following steps:

- [ ] Go to the "Releases" Page on GitHub and create a new release. The name of the release should **always** match the app version number, e.g. "1.2.3+19"

- [ ] When asked where to link the release, select the `staging` branch and create a new tag with the version number _without the build number_, e.g. "1.2.3"

- [ ] In the description, add the latest changelog (if you like, you can also add the auto-generated changelog, but you should not exclusively rely on it)

- [ ] Publish the new release


Nice, you're done!


# All fun and games - but how do I move the app version from testing to production?

This one is simple - you don't. 😅 

Promoting app versions to `production` is _always_ done in our weekly team meetings if the version satisfies the following items:

- [ ] No security vulnerabilities reported in the testing period

- [ ] Either no bugs reported in the testing period, _or_
- [ ] Bugs reported are not related to the new version, _or_
- [ ] Bugs reportend and related to the new version have been fixed

- [ ] App has been tested / rolled out to at lease 80% of beta users
- [ ] App has been rolled out to Open Beta for at least 2 weeks
- [ ] App has passed all internal tests, especially integration tests


So the last thing to do for you here is to add the release to our agenda...


