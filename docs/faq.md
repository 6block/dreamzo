# FAQ

## The app won't open on macOS ("Dreamzo is damaged" or "unidentified developer")

Remove the quarantine attribute by running this in Terminal:

```bash
xattr -cr /Applications/Dreamzo.app
```

Then open the app again.

## Where are my generated files stored?

Generated images and audio are stored locally on your machine. The exact location is shown in the app's project view.

## Which AI providers are supported?

Dreamzo supports multiple providers for LLM, image generation, text-to-speech, and video. Configure them under **Settings**.

## How do I report a bug?

Open an [Issue](../../issues) with a description of the problem, your platform (macOS/Windows), and the app version.
