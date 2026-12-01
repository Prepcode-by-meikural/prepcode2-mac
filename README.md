# prepcode2 for Mac

**[Download prepcode2 (Mac, Apple Silicon + Intel)](https://github.com/Prepcode-by-meikural/prepcode2-mac/releases/latest/download/prepcode2_0.1.0_universal.dmg)**

## Install

1. Open the downloaded `.dmg` and drag **prepcode2** into **Applications**.
2. Open **Terminal** and run:

   ```bash
   xattr -cr /Applications/prepcode2.app
   ```

3. Open prepcode2 from Applications.

Step 2 is needed because this build isn't signed by Apple yet, so macOS blocks it
("is damaged" or "can't be opened"). If you see "Operation not permitted", run
`sudo xattr -cr /Applications/prepcode2.app` and enter your Mac password.
