# Release Process

The **Segment-MoEngage** integration is released through the **Segment Swift Release** workflow
([`segment-swift-release.yml`](https://github.com/moengage/sdk-automation-scripts/blob/master/.github/workflows/segment-swift-release.yml))
in the private `moengage/sdk-automation-scripts` repository, which checks this repository out and
runs the shared MoEngage release pipeline. Trigger it with the `gh` CLI; if `gh` is not
authenticated, run `gh auth login` first. If the workflow fails with a permission error, share the
exact command with **@msoumya-engg-sdk** or **@umangmoe** to run it manually.

> **You do not need to edit the release date or version manually** in [CHANGELOG.md](CHANGELOG.md) or
> [package.json](package.json). The pipeline replaces the unreleased placeholder header with the
> actual date and version, tags the release, and publishes the XCFrameworks/SPM release.

> **Distribution:** this integration is distributed via **Swift Package Manager** and **manual
> XCFramework** integration (see [README.md](README.md)) — it is not published to CocoaPods.

## Pre-flight

Do these before triggering the release:

1. Ensure [CHANGELOG.md](CHANGELOG.md) is up to date under the unreleased header (see
   [CONTRIBUTING.md](CONTRIBUTING.md#changelog)).
2. Create the [developer-docs release-notes entry](https://developers.moengage.com/hc/en-us/articles/13578297907220-iOS-Swift-Changelog)
   for the new version and keep its URL for the `note` input.
3. Decide whether the MoEngage native SDK dependency needs bumping. The compatible range lives in
   [package.json](package.json) (`sdkVerMin` / `sdkVerMax`); pass `sdk-version` only when raising the
   minimum.
4. Ensure `ci.yml` is green on `development`.

## Trigger the release

```bash
gh workflow run segment-swift-release.yml \
  --repo moengage/sdk-automation-scripts \
  --ref master \
  -f ticket="MOEN-XXXXX" \
  -f note="<RELEASE_NOTE_URL>" \
  -f sdk-version="<MIN_NATIVE_SDK_VERSION_OR_OMIT>"
```

- `ticket` — the release ticket id (required).
- `note` — the release-notes URL from pre-flight step 2 (required).
- `sdk-version` — the new minimum native SDK version; **omit** unless bumping the dependency.

## Monitor

```bash
gh run list  --repo moengage/sdk-automation-scripts --workflow segment-swift-release.yml --limit 1
gh run watch <RUN_ID> --repo moengage/sdk-automation-scripts
```

## Verify

```bash
gh release list --repo moengage/MoEngage-Segment-Swift --limit 3
gh release view <VERSION> --repo moengage/MoEngage-Segment-Swift
```

Confirm the new version tag exists and the XCFramework assets are attached to the GitHub release, then
verify SPM resolution from the sample app (`MoEngageSPMApp`).

## Reference

Follow the canonical steps for the latest process:
[iOS SDK release steps — Partner release](https://moengagetrial.atlassian.net/wiki/spaces/MS/pages/3581215076/iOS+SDK+release+steps#Partner-release-steps-(applicable-to-PluginBase%2C-Segment-and-mParticle-SDK)).