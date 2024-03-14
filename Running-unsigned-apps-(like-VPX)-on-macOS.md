## Running unsigned apps on macOS
To run unsigned applications on recent versions of macOS, you'll need to disable Gatekeeper, a security feature that prevents unsigned apps from running. This is similar to Windows users disabling antivirus scanning of their VPX directories. **Boilerplate warning:** by allowing unsigned applications to run, you're potentially exposing your system to unverified and possibly harmful software. Ensure you trust the source of any unsigned application you wish to run.

### Step 1: Open Terminal
Go to your Applications folder, then the Utilities folder, and open Terminal. You can also press Command + Space to open Spotlight, type "Terminal", and press Enter.
### Step 2: Disable Gatekeeper
In the Terminal window, type the following command and then press Enter:

`sudo spctl --master-disable`

You'll be prompted to enter your administrator password. Type your password (it won't be visible) and press Enter. This command disables Gatekeeper and allows you to run any app, regardless of its source.
### Step 3: Allow Apps from Anywhere
Open System Preferences by clicking on the Apple menu in the top left corner of your screen and selecting "System Preferences."

Go to "Security & Privacy."

Under the "General" tab, you should now see the option "Allow apps downloaded from: Anywhere." If you do not see this option immediately, you may need to click the lock icon at the bottom left of the window, enter your administrator password, and then look for the "Anywhere" option again.
### Step 4: Run VPinballX.app once
Go to the folder where you've installed VPinballX.app in the Finder.

Right-click (or Control-click) on the app icon and select "Open."

A warning dialog will appear stating that the app is from an unidentified developer. Click "Open" to run the app.

A VPX message window will open: "This app must be run using command line arguments or double clicking a ".vpx" file." If you get this message, you're good to proceed.
### Step 5: Re-Enable Gatekeeper (Optional but Recommended)
After you've run your unsigned application, it's a good idea to re-enable Gatekeeper for your system's security. Open Terminal again and enter the following command:

`sudo spctl --master-enable`

Enter your administrator password when prompted and press Enter. This command reactivates Gatekeeper and its security protections.