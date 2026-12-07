# Google Play upload (maintainers)

> [!NOTE]
> To improve or translate the store texts, see [../README.md](../README.md). This guide is only for the maintainers, who have the key to upload them.

`play_store.dart` uploads the texts and the phone screenshots of `../screenshots/store/<set>/` to Google Play. Each listing uses the set with its same id or, failing that, the first set of its language (e.g. `de-DE` for `de-AT`). Only what differs from the Play Store is uploaded, and it's **sent for review automatically**: run `push --dry-run` first to check what will change.

## Setup (once)

1. In Play Console, open **Users and permissions**. Invite the service account email (`...@...iam.gserviceaccount.com`) and grant it **Manage store presence** for the app you manage.
2. Save its JSON key as `app-marketplaces/play-store/service-account.json` (ignored by git), or set the `PLAY_STORE_KEY` env var to its path. **Never commit it.**
3. Install the dependencies: `cd app-marketplaces/play-store && dart pub get`.

## Usage

From the repository root:

```bash
# Download the current texts of every listing to listings/ (e.g. after editing them
# in the Play Console). Check the changes with `git diff` before committing them
dart run app-marketplaces/play-store/play_store.dart pull

# Show what would change, without uploading anything
dart run app-marketplaces/play-store/play_store.dart push --dry-run

# Upload texts and screenshots of every listing (or only the given ones)
dart run app-marketplaces/play-store/play_store.dart push
dart run app-marketplaces/play-store/play_store.dart push es-ES en-US

# Only texts / only screenshots
dart run app-marketplaces/play-store/play_store.dart push --no-images
dart run app-marketplaces/play-store/play_store.dart push --no-texts
```

Before pushing screenshots, generate and export the images of every set, as only `en-US` is committed.
