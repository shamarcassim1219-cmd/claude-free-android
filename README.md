# Claude Free Android

An Android WebView app shell with an OpenAI-compatible chat client and GitHub Actions APK build.

## Current scope

- Android app project (Java + WebView)
- API settings for base URL, model and API key
- Chat Completions request support for OpenAI-compatible providers
- GitHub Actions workflow builds a debug APK on every push to `main`

## Important compatibility note

The supplied `Claude Free` ZIP is a Chrome Manifest V3 extension. It uses Chrome-only APIs such as `sidePanel`, `debugger`, `tabs`, `scripting`, `downloads`, `offscreen`, and content scripts. Android WebView does not implement those APIs. This repository is therefore a first Android port foundation, not a feature-complete port of the extension. Browser computer-use, Chrome side panel, tab control, CAPTCHA solving, and extension content scripts are not implemented in this starter.

## Build

GitHub Actions: push to `main`, then open the repository's **Actions** tab and download the `claude-free-debug-apk` artifact from the successful run.

Local build requirements: JDK 17 and Gradle 8.7; run `gradle assembleDebug`.

## API key safety

The starter stores the API key in Android WebView local storage. This is local to the app but is not encrypted secret storage. Do not use a shared device, and do not commit API keys to Git. For a production release, move secrets to Android Keystore-backed native storage and add a native network layer.

## Termux: push this project

1. Download and extract the project ZIP on your phone.
2. Install tools: `pkg update && pkg install git unzip`
3. Enter the extracted folder, then run:

```sh
git init
git branch -M main
git add .
git commit -m "Initial Android app project"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/claude-free-android.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub username. If Git asks for a password, use a GitHub Personal Access Token (PAT), not your account password. Keep the token private.
