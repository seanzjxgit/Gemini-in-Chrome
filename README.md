# Gemini-in-Chrome

## Method for macos

1. Set your chrome language as English, or you can execute the following command:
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

For more convenient use, you can clone this program in /Applications and execute this command: 
    ```
    xattr -dr com.apple.quarantine ~/Chrome-US.app
    ```

## Method for Windows

1. Set your chrome language as English.

2. Check proxy address.

3. In Google Chrome, search `chrome://flags/` and enable `Glic side panel`.

4. Run this command:
    ```Bash
   irm https://raw.githubusercontent.com/appsail/Gemini-in-Chrome/main/install.ps1 | iex
    ```

