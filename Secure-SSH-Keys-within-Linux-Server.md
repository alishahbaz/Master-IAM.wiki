# Securing SSH Keys within a Linux Server

## Steps to Generate and Secure SSH Keys

### 1. **Generate SSH Key Pair**
   - Use `ssh-keygen` to generate a new SSH key.
   - Select RSA algorithm with a key size of 4096 bits.
   - Optionally, provide a comment with the `-C` flag to recognize the key, e.g., `ssh_key`.
   - The key will be saved as `id_rsa` by default.
   - Set a passphrase to add an extra layer of security.

### 2. **Set Permissions on the SSH Key**
   - Secure the private SSH key by setting restrictive file permissions:
     ```bash
     chmod 600 ~/.ssh/id_rsa
     ```
   - This ensures that only the owner can read and write the file, and no other users have access.

### 3. **Copy the SSH Public Key to Remote Server**
   - Use `ssh-copy-id` to copy the public key to the remote server for key-based authentication.
   - Example command:
     ```bash
     ssh-copy-id -i ~/.ssh/id_rsa.pub instructor@localhost
     ```
   - You may be prompted to enter the password for the remote user during the process.

### 4. **Test the SSH Key-Based Authentication**
   - Verify the setup by attempting to SSH into the remote server:
     ```bash
     ssh instructor@localhost
     ```
   - If set up correctly, it should prompt for the passphrase instead of a password.

## Additional Configuration Steps

### 5. **Disable Password Authentication and Root Login**
   - Edit the `sshd_config` file to disable password-based logins and root login:
     ```bash
     sudo nano /etc/ssh/sshd_config
     ```
   - Make the following changes:
     - Set `PermitRootLogin` to `no` to prevent root login via SSH.
     - Set `PasswordAuthentication` to `no` to disallow password-based authentication.
     - Set `UsePAM` to `no` to disable PAM authentication if unnecessary.
     - Optionally, specify `AllowUsers` to restrict access to specific users, e.g., `AllowUsers instructor`.

### 6. **Restart SSH Service**
   - After making changes to `sshd_config`, restart the SSH service:
     ```bash
     sudo systemctl restart sshd
     ```

### 7. **Test the Updated Configuration**
   - Test the login process with the SSH key to ensure everything is working:
     ```bash
     ssh instructor@localhost
     ```
   - The login should now use the SSH key for authentication, bypassing the need for passwords.

## Summary
- Generated and secured an SSH key pair with `ssh-keygen`.
- Set restrictive file permissions for the private key (`chmod 600`).
- Configured SSH key-based authentication for secure access.
- Adjusted SSH settings to disable root login, password authentication, and PAM.
- Restarted SSH service to apply the new configurations.
