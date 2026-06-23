# Getting Started

## Installation

### macOS

1. Download `Dreamzo-x.y.z.dmg` from the [Releases](../../releases) page.
2. Open the `.dmg` and drag **Dreamzo** into the Applications folder.
3. On first launch, if macOS blocks the app as "damaged" or from an "unidentified developer", remove the quarantine attribute by running this in Terminal:

   ```bash
   xattr -cr /Applications/Dreamzo.app
   ```

   Then open the app again.

### Windows

1. Download `Dreamzo-Setup-x.y.z.exe` from the [Releases](../../releases) page.
2. Run the installer and follow the prompts.
3. Launch **Dreamzo** from the Start menu.

## Workflow

Dreamzo produces a narration-storyboard video in three steps:

1. **Script Parsing** — Upload your script. The AI extracts characters, scenes, and props.
2. **Narration Storyboard** — Generate narration text and split it into storyboard frames. Edit and reorder as needed.
3. **Generation & Preview** — Generate images and audio for each frame, then preview the finished video.

## Configuration

Open **Settings** to configure your AI service providers (LLM, image, TTS, video). Each provider requires its own credentials.
