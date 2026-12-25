<img src="images/logo.png" alt="Nocto logo: a tired bat in a night scope" width="128">

# Nocto

A Windows app that remembers where you are in the TV shows and movies on your PC.

Point it at the folders where your shows live. It finds every episode, shows a thumbnail for each one, and plays it in a built-in player. Next time, press **Continue** and carry on from where you stopped.

### [Download Nocto for Windows](https://github.com/Notaweedle/nocto-downloads/releases/latest/download/NoctoApp-win.msi)

For 64-bit Windows 10 and 11. Everything it needs is included.

![Nocto's library, with a show's episodes and which ones are watched](images/library.png)

<img src="images/player.png" alt="The built-in player" width="49%"> <img src="images/movies.png" alt="The Movies view, with watched, started and new movies" width="49%">

## Install it

1. [Download the installer](https://github.com/Notaweedle/nocto-downloads/releases/latest/download/NoctoApp-win.msi) and open it. It installs for your Windows account only and doesn't ask for administrator rights.
2. If Windows says **"Windows protected your PC"**, choose **More info → Run anyway**. Nocto isn't signed with a paid certificate, so Windows doesn't recognise it.
3. Open Nocto, click **Add folder**, and choose the folder that holds your shows or movies.

**Don't want to install it?** Unzip the [portable version](https://github.com/Notaweedle/nocto-downloads/releases/latest/download/NoctoApp-win-Portable.zip) anywhere and run `Nocto.exe`.

## What it does

- **Continue where you stopped**, in every show and movie.
- **Sorts your files into shows, seasons and episodes** by their names, and picks up new downloads on its own.
- **Plays almost anything**, with subtitle and audio tracks it remembers for each show, playback speed and media keys.
- **Plays the next episode** when the credits start, and asks if you're still watching.
- **Shows your history:** what you watched and how much time you spent on it.
- **Old-school ad breaks**, if you want them: pick a folder of commercials and they play where the breaks would have been.
- **Real episode titles and descriptions**, if you add a free [TMDB](https://www.themoviedb.org) token in Settings.

Nocto plays files you already have. It doesn't stream or download shows.

## Updates

When there's a newer version, a bar at the top of the window offers **Update and restart**. Nocto looks when it starts. You can turn that off, or look straight away with **Check now**, in **Settings → Updates**.

What changed in each version is on the [releases page](https://github.com/Notaweedle/nocto-downloads/releases).

## Uninstall it

Remove Nocto in Windows' **Settings → Apps**. Your library, settings and watch history stay in `%APPDATA%\Nocto`, so they're still there if you install it again. Delete that folder too if you want everything gone.

## Which file do I need?

| File | What it's for |
|---|---|
| `NoctoApp-win.msi` | **The installer. Most people want this one.** |
| `NoctoApp-win-Portable.zip` | Nocto without installing it |
| `.nupkg` files, `releases.win.json`, `RELEASES` | Used by Nocto to update itself. You don't need to download them. |
| Source code | Added by GitHub. It only holds this page, not Nocto's code. |

## Licences

Nocto is free, under the MIT licence. It includes [LibVLC](https://github.com/videolan/vlc) for playback and [FFmpeg](https://github.com/FFmpeg/FFmpeg) for thumbnails, both under the LGPL. `LICENSE` and `THIRD-PARTY-NOTICES.md`, in the `current` folder of the app, have the full list and where to find the source code.

This product uses the TMDB API but is not endorsed or certified by TMDB.
