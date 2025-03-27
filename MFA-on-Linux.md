# Implementing Multi-Factor Authentication (MFA) on a Linux Server

## Prerequisites
- A Linux server (e.g., Ubuntu)
- SSH access to the server
- A user account with `sudo` privileges
- A smartphone with Google Authenticator or a compatible MFA app installed

## Step 1: Accessing the Server
1. Open a terminal (e.g., Microsoft Terminal, PuTTY).
2. Connect to the Linux server via SSH:
   ```sh
   ssh instructor@192.168.127.152
   ```
3. Accept the SSH fingerprint and enter the password when prompted.
4. Once logged in, clear the screen for better visibility:
   ```sh
   clear
   ```

## Step 2: Installing Google Authenticator PAM Module
1. Update package lists and install the required package:
   ```sh
   sudo apt update
   sudo apt install libpam-google-authenticator -y
   ```
2. Clear the screen:
   ```sh
   clear
   ```

## Step 3: Configuring SSH to Use Google Authenticator
1. Open the PAM authentication file:
   ```sh
   sudo nano /etc/pam.d/sshd
   ```
2. Scroll to the bottom and add the following line:
   ```sh
   auth required pam_google_authenticator.so
   ```
3. Save and exit (`CTRL+X`, then `Y`, then `ENTER`).
4. Restart the SSH service:
   ```sh
   sudo systemctl restart sshd.service
   ```

## Step 4: Updating SSH Configuration
1. Open the SSH configuration file:
   ```sh
   sudo nano /etc/ssh/sshd_config
   ```
2. Scroll to the bottom or search for `KbdInteractiveAuthentication` and change its value to `yes`:
   ```sh
   KbdInteractiveAuthentication yes
   ```
3. Save and exit (`CTRL+X`, then `Y`, then `ENTER`).
4. Restart the SSH service again:
   ```sh
   sudo systemctl restart sshd.service
   ```

## Step 5: Setting Up Google Authenticator
1. Run the Google Authenticator setup:
   ```sh
   google-authenticator
   ```
2. Follow the prompts:
   - Select `Yes` for time-based tokens.
   - Scan the displayed QR code or manually enter the secret key in the Google Authenticator app.
   - Enter the generated verification code.
   - Confirm updating the `.google_authenticator` file (`Yes`).
   - Disallow multiple uses of the same token (`Yes`).
   - Permit a time skew (`Yes`).
   - Configure rate limiting (recommended: `No` for testing, `Yes` for production).

## Step 6: Testing MFA Authentication
1. Logout and reattempt SSH login:
   ```sh
   ssh instructor@192.168.127.152
   ```
2. Enter your password when prompted.
3. Enter the MFA verification code from the Google Authenticator app.
4. If successful, you will be logged in.

## Conclusion
This setup enhances security by adding MFA to SSH authentication, preventing unauthorized access even if the password is compromised. This method is free and easy to implement on Ubuntu or other Linux distributions supporting PAM authentication.
