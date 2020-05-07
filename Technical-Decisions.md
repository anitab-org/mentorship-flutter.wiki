**Table of Contents**
- ...

**Outstanding decisions to review and discuss:**
- ...
## May 2020 - The CI/Cd work flow.
We successfully set-up Travis CI, with which we now have a pretty good work flow for contributions.
We decided to use both Github actions and Travis. This is how a PR is handled on this repo:
1) We have github actions to check building on PR, the checks conveniently show right below the PR
2) Once we approve this PR and merge it to the develop branch travis will build the app and push it to the apk branch which can be found [here](https://github.com/anitab-org/mentorship-flutter/tree/apk)

The build logs for Github actions can be found [here](https://github.com/anitab-org/mentorship-flutter/actions) and for Travis [here](https://travis-ci.com/github/anitab-org/mentorship-flutter)
We have also setup constraints on when the CI/Cd will be triggered to prevent wasting resources. Refer the below links to see the yml file of both the workflows.
* [Github action](https://github.com/anitab-org/mentorship-flutter/blob/develop/.github/workflows/main.yml)
  1. Add this action to your repo [here](https://github.com/Techno-Disaster/Flutter-Mate)
* [Travis](https://github.com/anitab-org/mentorship-flutter/blob/develop/.travis.yml)
  1. The script used to push the apk to the apk branch can be found [here](https://github.com/anitab-org/mentorship-flutter/blob/develop/generate-apks.sh)


## April 2020 - Use Flutter Beta channel

To prevent any versioning errors between contributor's pull requests(who might be on different flutter channels) in files like the pubspec.lock, we have decided that it is mandatory for everyone to use the Flutter Beta channel, also our CI/Cd are set to beta. (we can get build errors if the contributor is on a different channel and the build environment on a different one). 
We have chosen this channel as it gets good testing, almost equal to the stable channel but also updates a bit faster than stable. You can read more about Flutter update channels [here](https://github.com/flutter/flutter/wiki/Flutter-build-release-channels) to learn how to switch branches you can refer [this](https://flutter.dev/docs/development/tools/sdk/upgrading)

- [Zulip conversation starter](https://anitab-org.zulipchat.com/#narrow/stream/222534-mentorship-system/topic/Flutter.20Channel/near/193929887)

## April 2020 - Transferred flutter project into our organization

[Bartek Pacia](https://github.com/bartekpacia) started building the flutter client for the Mentorship System during Google Code-in 2019, in spare time. After some discussions, the admins decided to onboard the app in the AnitaB.org Open Source organization.

Reasons: #TODO

