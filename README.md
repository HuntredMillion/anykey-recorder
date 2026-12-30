# AnyKey Recorder

AnyKey Recorder saves how you do a task on your computer: the pictures of the screen, the keys and clicks, the names of the controls, and what NVDA or VoiceOver says. It works with a screen reader and the keyboard only. It records nothing until you start a task, and recordings stay on your computer until you send them.

## Windows

1. [Download AnyKey-Recorder-Setup.exe](https://github.com/HuntredMillion/anykey-recorder/releases/latest/download/AnyKey-Recorder-Setup.exe) and open it.
2. If Windows says it protected your PC, choose More info, then Run anyway. The installer does not carry a known company's signature.
3. On the last page, keep the NVDA add-on checked, so that what NVDA says is saved.

## Mac, macOS 14 or later

1. Copy this line:

   ```
   curl -fsSL https://github.com/HuntredMillion/anykey-recorder/releases/latest/download/install-mac.sh | bash
   ```

2. Open Terminal, paste the line and press Return. The recorder opens when it is installed.
3. Allow each permission it asks for in System Settings.
4. In VoiceOver Utility, turn on the caption panel, and keep the whole panel on the screen. What VoiceOver says is read from it.

## Known issues

- Speech is saved from NVDA and VoiceOver only, not JAWS.
- On a Mac, only the words that fit in the caption panel are saved.
- The version for Macs with an Intel chip has not been tried on a real one.
- Some controls in Spotify have no name in the recording.
