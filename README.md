# Zyxel NBG-418N v2: Firmware Update to V1.00(AARP.14)C0

![Zyxel NBG-418N v2](/img/zyxel-nbg-418n-v2-1.png)

## Overview and Security Context

This guide details the process of updating the firmware on the Zyxel NBG-418N v2 home router to version V1.00(AARP.14)C0. This update is essential to patch multiple, known security vulnerabilities identified by Zyxel.

The required firmware version is not easily accessible on the manufacturer's site, necessitating an alternate method to obtain the file.

### Vulnerability Details

- Security Advisory: The NBG-418N v2 home router has a known security issue that requires a firmware update for a fix, as noted in an [official Zyxel security advisory](https://www.zyxel.com/global/en/support/security-advisories/zyxel-security-advisory-for-multiple-vulnerabilities-in-nbg-418n-v2-home-router).

- Required Patch: The necessary firmware version to resolve this vulnerability is V1.00(AARP.14)C0.

- Initial Version: The original firmware version on the device was V1.00(AARP.9)C0.

  ![Verifying the current firmware version (V1.00(AARP.9)C0)](./img/screenshot-1-version-check.png)

  _The firmware version can be checked by logging in and clicking on “Go to Advanced setup”_

## Difficulty Locating the Patch

Attempts to locate the required firmware patch on the official Zyxel website proved difficult. Accessing the "[Patch availability](https://www.zyxel.com/global/en/support/download?model=nbg-418n-v2)" link in the official notice and searching the Download Library for the model "nbg-418n-v2" resulted in no information. Furthermore, searching the "End of Life" page also failed to provide the necessary files.

## Obtaining the Firmware

The required firmware file, V1.00(AARP.14)C0, was successfully located using the Wayback Machine to search for archived [snapshots of the Zyxel download page](http://web.archive.org/web/20240424184749/https://www.zyxel.com/global/en/support/download?model=nbg-418n-v2).

To my surprise, the original Zyxel URL for the ZIP file still works directly: https://download.zyxel.com/NBG-418N_v2/firmware/NBG-418N%20v2_V1.00%28AARP.14%29C0.zip

Download the ZIP file and extract the binary file: **V1.00(AARP.14)C0.bin**.

## Firmware Installation Guide

![Firmware Installation](/img/screenshot-4-firmware-select.png)

1. Log back into the router's interface and click “**Go to Advanced setup.**”

2. Navigate to **Maintenance > Tools > Firmware**.

3. Under the “**Firmware Upgrade**” tab, click “**Choose File**” and select the extracted **V1.00(AARP.14)C0.bin** file.

4. Reset Option: You will see a checkbox: “Automatically reset default after firmware upgraded.”

   - **If you don't want to reset your existing settings, leave this unchecked. (I checked it because I wanted a completely clean configuration.)**

5. Click **Upload**. The router will begin the update.

6. The router will automatically reboot once the update is finished. Wait a few minutes before trying to access it again.

## Verification

After the router reboots, we must confirm the patch was applied and then secure the device.

1. Re-login: Reconnect to the default Wi-Fi and log back in using the default username (admin) and password (1234).
2. New Password: On the first login, the router will prompt you to set a new administrator password. Change this immediately to something strong.
3. Verify Version: Click on “Go to Advanced setup.” The firmware should now show the correct, patched version: V1.00(AARP.14)C0.

   ![Verifying the current firmware version (V1.00(AARP.14)C0)](./img/screenshot-5-version-check.png)

## Final Security Steps

The initial steps taken after patching were focused on securing the network:

1. Change Wi-Fi Network Details:

   - Go to Network > Wireless LAN > General.
   - Change the Wi-Fi SSID and password. The password needs to be at least 15 characters long to be somewhat strong — don't use anything short!

2. Disable WPS:

   - Disabling WPS (Wi-Fi Protected Setup) for security reasons is recommended. Turn it off under Network > Wireless LAN > WPS Station.

3. Change Gateway IP:

   - Change the gateway IP by going to Network > LAN > IP. Setting it to 192.168.3.1 is an example of preventing conflict with an existing network (useful when planning to use this NBG-418N v2 in router mode). The device will restart after applying this change.

4. Connect to Internet:
   - Finally, connect the router to the internet using the WAN port. Done!
