# Routine live updates

Run in a normal Terminal shell, not at the `sftp>` prompt:

```sh
bash /Users/kylakaplan/Desktop/rssa+/rssa/wordpress/deployment/release.sh
```

This command validates tracked WordPress source, commits any changes with a conventional message, pushes to GitHub, verifies the remote commit, then uploads that exact committed source to USI. With no changes, it reuses the existing commit. Enter your USI password at the SFTP prompt; it is not saved. VPN may be required by USI.

Optionally add a descriptive commit message:

```sh
bash /Users/kylakaplan/Desktop/rssa+/rssa/wordpress/deployment/release.sh "fix(gallery): adjust photo spacing"
```

Run on main. Existing staged changes, unreviewed new WordPress files, a changed GitHub destination, or remote changes missing locally stop the release. Only tracked WordPress files are automatically committed; unrelated uncommitted work stays local. Review and commit new source files separately before the first release that includes them. New deployed files also need to be added to the upload allowlist.

A failed GitHub push stops before SFTP. If SFTP fails afterward, the GitHub backup remains available; the script reports the failure rather than claiming a successful release. Correct the error and rerun. Do not run concurrent releases. If a killed process leaves the release lock, confirm no release is running before removing .git/rssa-release.lock.

For local validation without committing, pushing or connecting, run `bash wordpress/deployment/publish.sh --preview` from the repository root. The lower-level `publish.sh --publish` refuses uploads unless an exact source commit is supplied and verified on GitHub main. Always use the combined release command for normal updates.

The script validates PHP and JavaScript, freezes a local source snapshot, downloads the existing theme and Telegram plugin, stages the allowlisted files, then renames them into place. Each replacement is atomic, but the complete release is not. If an upload or backup fails, the batch stops; if a rename fails, some files may already have been replaced. Keep the terminal output and backup location for recovery. Do not run two deployments simultaneously.

Backups and manifests are private local files in `~/Library/Application Support/RSSA/deployments/`. These are code backups, not database or uploaded-media backups. Nothing is deleted from that backup directory automatically.

Only the custom theme, its bundled images, and the Telegram plugin PHP file are uploaded. WordPress core, wp-config.php, uploads, database content, tokens, demo users, and the importer are excluded. New theme files must be added to the script's explicit allowlist.

After upload, the script checks every allowlisted public asset against the committed source, including images, stylesheets, scripts and content defaults. PHP execution and appearance still require a browser check. CSS and JavaScript URLs use content hashes so subsequent code updates no longer require manual version bumps or a forced refresh.

The Telegram retention change keeps six newest groups including hidden posts. On the next successfully stored Telegram update it deletes older local text and unused photos, preserving tiny message-ID tombstones. Gallery/shared photos are protected; Telegram is not modified. Restoring old code does not restore removed content or media.

For rollback, use the printed deployment folder's `previous-theme` and `previous-telegram` files over SFTP. Database and media recovery require a separate backup.

## Repairing a deployment made with private file permissions

The original uploader used private local copies, which caused SFTP to create unreadable web files. The corrected uploader explicitly sets each staged public code/asset file to 644 before renaming it. Backup directories remain private. To repair a previous upload without uploading files again:

```sh
bash /Users/kylakaplan/Desktop/rssa+/rssa/wordpress/deployment/publish.sh --repair-permissions
```

This changes only the allowlisted deployed files, not directories, wp-config.php, credentials, or uploads.

## One-time unused software cleanup

The live dashboard inventory on 2026-11-06 showed Akismet and Hello Dolly inactive, and Twenty Twenty-Four / Twenty Twenty-Three unused. RSSA is active; Twenty Twenty-Five stays as the default fallback. Run this only while that inventory still applies:

```sh
bash wordpress/deployment/cleanup-unused.sh --archive
```

The script moves only those four items to a unique folder under `/usi_rssa/docs-archive/`, outside the public document root. It does not delete files. It saves the archive path and reverse SFTP commands in the local private deployment backup folder. If any move fails, inspect which moves completed before using the recovery commands. Refresh Site Health afterward.

Automatic updates are a separate issue: the live background-update test reports FTP credentials are required due to file ownership. The RSSA release script does not update WordPress core or its fallback theme. Coordinate a supported update method with USI; do not solve this by making the whole website writable or storing a university password in WordPress. The missing optional Imagick extension and Authorization-header forwarding are also hosting configuration items. The measured 87 ms homepage response did not establish a speed problem; caching is not needed merely to clear this advisory.

## Required GitHub backup policy

Every RSSA source change must be reviewed, committed with a conventional commit message, pushed to origin/main and verified on GitHub. Complete this even when a USI password prompt prevents deployment. Report GitHub and live-site status separately. Do not include database exports, credentials, runtime files or private backups in GitHub.

## Bundled portrait optimisation

Antonina's original JPEG remains in Git for recovery. The public default uses a 960-pixel-wide WebP at quality 82, generated with:

```sh
cwebp -q 82 -m 6 -resize 960 0 -metadata none wordpress/theme/images/antonina-kalinichenko.jpg -o wordpress/theme/images/antonina-kalinichenko.webp
```

The portrait remains uncropped and lazy-loaded. Photos selected in the WordPress editor continue to take precedence over the bundled default.
