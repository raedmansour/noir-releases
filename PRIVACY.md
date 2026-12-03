# NOIR Privacy Policy

This policy describes NOIR for Android TV, including optional Trakt linking in versions that support it.

## Data on your device

NOIR saves local profile names and IDs, settings, saved titles, watch history, and playback resume positions to restore your experience. Watch history and resume positions are kept separately for each profile. NOIR uses Android secure storage through Flutter Secure Storage for saved account credentials. Jellyfin, Stremio, and Seerr connections can be shared across local profiles on the device. Each Trakt link belongs to a single local profile.

## Trakt authorization and sync

Linking Trakt is optional. You sign in with Trakt using a device code or QR code. NOIR does not ask for your Trakt password. After authorization, NOIR keeps the linked account ID, username, account tier indicator, access and refresh tokens, and token expiry in secure storage. It uses the tokens to identify your account, refresh access, and sync watch history for the linked profile.

While linked, NOIR can automatically read recent watch activity and movie and episode history from Trakt. It sends the title or episode identifiers and watch timestamps needed to add watched entries, and uses verified history entry IDs to remove entries when you mark them unwatched. It keeps local records of pending changes and synchronization status. Playback positions are kept on the device and are not sent to Trakt. Trakt handles data it receives under its own privacy policy. [Trakt Privacy Policy](https://app.trakt.tv/privacy)

## Other connected services

If you connect Jellyfin, Stremio, or Seerr, NOIR communicates with the relevant service, server, or enabled add-on for sign-in, library browsing, playback sources, or media requests. NOIR also requests metadata, artwork, and ratings from providers such as TMDB, Fanart.tv, and OMDb. Requests may include search terms or title identifiers as needed for the feature. Each service applies its own data practices. NOIR keeps its profile watch state separate from Jellyfin's server-side watch history.

## Retention, disconnection, and deletion

Local profile data persists across app restarts and has no fixed time-based deletion schedule. To unlink Trakt, select the linked profile and use **Settings → Servers & Accounts → Trakt → Disconnect**. NOIR removes the saved link and tokens, attempts to revoke access with Trakt, and stops synchronization for that link. Disconnecting preserves watch history already saved on the device and leaves history already sent to Trakt in your Trakt account. You can also revoke access or manage that history through Trakt.

You can disconnect other services through **Settings → Servers & Accounts**. To remove an eligible profile and its scoped local data, use **Settings → Profiles → Delete Profile**. Deletion protects the active and last profile and preserves shared connections and adopted legacy data. To remove all NOIR data from this device, clear NOIR's app storage in Android settings. Clearing app storage does not remove data held by connected services.
