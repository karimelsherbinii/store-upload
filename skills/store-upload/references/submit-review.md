# Submit an iOS build for App Review

There is **no working script** for this yet. `fastlane deliver` was tried for real
(had_app 1.3.24 (34), 2026-12-05) and could not finish non-interactively:

1. It asks "setup deliver?" when the folder has no `fastlane/Deliverfile`. An empty
   `Deliverfile` in a temp folder gets past that.
2. It then stops on the declarations (export compliance, content rights) and on Apple's
   newer **age-rating questions**, which every first submit of a version must answer, and
   crashes because it cannot answer them without a terminal.

The planned replacement is the App Store Connect API with the profile's `.p8` key
(JWT): `POST /v1/reviewSubmissions`, then `POST /v1/reviewSubmissionItems` for the
`appStoreVersion`, then `PATCH` the submission with `submitted: true`. Until that exists
and has run for real, submit from the App Store Connect website.

## Who does it

Submitting is the user's decision. Do it only after the user says yes in chat to this
summary, and do it in the user's own browser:

```
App:      <name> (<bundle id>)
Version:  <X> with build <N>        (the build must have finished processing)
Action:   Submit for App Review (manual release / automatic release after approval)
Account:  profile <P>
```

## Steps on appstoreconnect.apple.com (seen working, 2026-12-05)

1. Apps → the app → in the sidebar under iOS App, **+ Version or Platform** → iOS → type
   the version name. It must equal the build's `CFBundleShortVersionString`.
2. On the version page, **Build** → **Add Build** → pick build N.
   - If the build shows "Missing Compliance", answer export compliance first.
3. Fill anything the page marks as missing: "What's New", screenshots for each required
   size, support URL, and copyright.
4. **Age Rating**: Apple added new mandatory questions (for example Social Media,
   Shared Location, Dating, Messaging and Chat, and user-generated content). Answer them
   from what the app really does:
   - Read the code: chat, location, sharing and posting features.
   - Show the answers to the user before saving.
   - An educational app with none of these answers No/None, and the rating stays 4+.
5. **App Review Information**: a sign-in the reviewer can use if the app needs an
   account. The user provides it, and Claude never invents one. Add notes for anything
   the reviewer cannot reach alone.
6. **Add for Review** → **Submit for Review**. The status becomes "Waiting for Review".

Afterwards, tell the user it usually takes 24–48 hours, and that the result arrives by
email and in App Store Connect.
