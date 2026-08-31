# Gemini-in-Chrome

## Method for macos

1. Set your chrome language as English(Chinese-Simplified might also be Ok), or you can execute the following command:
    ```Bash
   defaults write com.google.Chrome AppleLanguages '("en-US")'
    ```

3. Check proxy address.

4. In Google Chrome, search `chrome://flags/` and enable `Glic side panel`.

5. Run this command:
    ```Bash
    open -n -a "Google Chrome" --args --variations-override-country=us
    ```

After these steps, you can see Gemini-in-Chrome is open.

5. For better usage, you can download the MacOS application in the main branch. The app named "Chrome-Us.app" is used on the new macbook powershelled by Apple Silicon, which means it may `not work well` on the Intel macbook.

For more convenient use, you can clone this program in /Applications and execute this command: 
    ```
    xattr -dr com.apple.quarantine ~/Chrome-US.app
    ```

## Method for Windows

1. Set your chrome language as English(Chinese-Simplified might also be Ok).

2. Check proxy address.

3. In Google Chrome, search `chrome://flags/` and enable `Glic side panel`.

4. Run this command:
    ```Bash
   irm https://raw.githubusercontent.com/seanzjxgit/Gemini-in-Chrome/main/install.ps1 | iex
    ```
    or dowmload the file named "install.ps1" and run in powershell

5. If there is still some unknown problem, you can try in the following command:
   ```
   Start-Process -FilePath "C:\Program Files\Google\Chrome\Application\chrome.exe" -ArgumentList "--variations-override-country=us"
   ```

   If this command works, please add the parameter " --variations-override-country=us" in the shortcut of Google Chrome

