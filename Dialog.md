We've updated our bugsplat-crashpad sample with a reference implementation for modifying the crashpad_handler executable and loading a Windows dialog to collect additional information.

## Overview 👀

Here's how it works at a high level:
​
  1. Crashpad opens an exe when it's called with the `--enable-crash-dialog` flag.

  2. The dialog communicates a result back to Crashpad via IPC.

  3. If the user does not consent to share crash info, Crashpad halts and does not write the report to its database or upload the report. If the user consents to sharing, Crashpad writes the user's inputs as annotations that appear on BugSplat in the "Email" and "User Description" fields.
​
## Sample 🧑‍🏫

Here's how you can build Crashpad with support for loading a dialog:

  1. Clone our [bugsplat-crashpad](https://github.com/BugSplat-Git/bugsplat-crashpad) sample

  ```sh
  git clone https://github.com/BugSplat-Git/bugsplat-crashpad
  ```

  2. Run the build script once to ensure that it clones Crashpad and builds the sample executable

  ```sh
  cd bugsplat-crashpad
  .\scripts\build_windows_msvc.ps1
  ```

  3. Update the git origin for third_party\crashpad to point to BugSplat's fork, which contains the crashpad_handler modifications
​
  ```sh
  cd third_party\crashpad
  git remote set-url origin https://github.com/BugSplat-Git/crashpad
  git fetch
  ```

  4. Check out the corresponding dialog branch in bugsplat-crashpad
​
  ```sh
  cd ..\..
  git checkout dialog
  ```

  5. Run the build again

  ```sh
  .\scripts\build_windows_msvc.ps1
  ```

  6. Run the example app. If you did everything correctly, you should see a dialog that looks like this:
​
  <img width="1032" height="499" alt="image" src="https://github.com/user-attachments/assets/0626a34f-14f6-41c8-a5ac-06ff7266572d" />

## Implementation 🏗️

Once you've successfully built our sample, you can copy the modified Crashpad libraries from `third_party\crashpad\out\win-release` and integrate them into your app.
​

Next, to get your dialog to communicate with Crashpad, you'll need to implement the changes shown in our [example dialog](https://github.com/BugSplat-Git/bugsplat-crashpad/blob/a009f9cd15ec57f8f7bd6a2c451f8c76a177b782/src/dialog.cpp#L190-L212). You'll also need to name your dialog `BugSplatCrashpadReporter.exe` and include it in the same directory as `crashpad_handler.exe` so that our forked version of Crashpad can load it.

Finally, you'll need to add `--enable-crash-dialog` to the list of arguments sent to `crashpad_handler.exe` as seen [here](https://github.com/BugSplat-Git/bugsplat-crashpad/blob/a009f9cd15ec57f8f7bd6a2c451f8c76a177b782/src/main.cpp#L130-L133).
​
If you're curious about the changes that were made to add dialog support for Crashpad, you can review them in this [commit](https://github.com/BugSplat-Git/crashpad/commit/d79cb730387f65a8bc8e4ba80f6ef67953aa2568).