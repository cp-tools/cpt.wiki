# Browser Configuration

The back end library used to handle and process the various website related functions (`fetch`, `submit`, `list` etc) - [cpt-lib](https://github.com/cp-tools/cpt-lib) - uses an automated browser instance. Refer [here](https://github.com/cp-tools/cpt-lib#which-browsers-are-supported) for details on supported browsers.

Select the browser you **mainly** use, as the session cookies from the browser are extracted and used for user specific functions (submitting solution, accessing private contests etc).

---

Select `browser - set headless browser` in the `cpt config` (or `cpt <website> config` for website specific configurations) menu to load the browser configuration wizard.

### What is the command to start a new browser instance?

This is the shell command to launch the browser. A list of the common values:

- **Linux**:

  ```
  google-chrome
  /usr/bin/google-chrome
  
  chromium
  /usr/bin/chromium
  ```

- **Windows**:

  ```
  'C:\Program Files (x86)\Google\Chrome\Application\chrome.exe'
  'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
  ```

- **MacOS**:

  ```
  '/Applications/Chromium.app/Contents/MacOS/Chromium'
  '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
  ```

Alternatively, you can *copy-paste* the value of **Executable Path** present in page `chrome://version/` (Chromium) or `edge://version/` (Microsoft Edge).



### Where is the default profile of the browser located?

The default profile directory (where cookies and other session data is stored) is commonly present at the following locations (**Ensure you remove the trailing `/Default` from the directory path**): 

- **Linux**:

  ```
  /home/<username>/.config/google-chrome/Default
  ```

- **Windows**:

  ```
  C:\Users\<username>\AppData\Local\Google\Chrome\User Data\Default
  C:\Users\<username>\AppData\Local\Microsoft\Edge\User Data\Default
  ```

- **MacOS**:

  ```
  Users/<username>/Library/Application Support/Google/Chrome/Default
  ```

Alternatively, you can view the profile path of your browser by visiting  page `chrome://version/` (Chromium) or `edge://version/` (Microsoft Edge) - search for the key **Profile Path**.



