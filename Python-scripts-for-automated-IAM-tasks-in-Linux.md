
## Python Scripts for Automated IAM Tasks in Linux

### Prerequisites
- Ensure you have the correct version of Python installed:
  ```bash
  python3 --version
  ```

### Creating Users

1. **Create a New Python File**:
   - Use your preferred text editor (e.g., `nano`, `vim`):
     ```bash
     sudo nano create_users.py
     ```

2. **Write the Script**:
   - Import the necessary module and define the subprocess:
     ```python
     import subprocess

     def create_user(username):
         subprocess.run(['sudo', 'useradd', username])

     users = ['user1', 'user2', 'user3', 'user4']

     for user in users:
         create_user(user)
     ```

3. **Save and Exit**:
   - Save the file and exit the editor (`Ctrl+X`, `Y`, `Enter`).

4. **Execute the Script**:
   - Run the script to create users:
     ```bash
     python3 create_users.py
     ```

5. **Verify User Creation**:
   - Check if the users were created:
     ```bash
     id user4
     ```

### Modifying Group Permissions

1. **Create a New Python File**:
   - Use your preferred text editor:
     ```bash
     sudo nano modify_groups.py
     ```

2. **Write the Script**:
   - Import the necessary module and define the subprocess:
     ```python
     import subprocess

     def add_to_group(username, group):
         subprocess.run(['sudo', 'usermod', '-aG', group, username])

     users = ['user1', 'user2']
     group = 'sudo'

     for user in users:
         add_to_group(user, group)
     ```

3. **Save and Exit**:
   - Save the file and exit the editor (`Ctrl+X`, `Y`, `Enter`).

4. **Execute the Script**:
   - Run the script to modify group permissions:
     ```bash
     python3 modify_groups.py
     ```

5. **Verify Group Modification**:
   - Check if the users were added to the group:
     ```bash
     id user1
     ```

### Summary
- **Creating Users**: Automated creation of multiple user accounts.
- **Modifying Groups**: Adding users to specific groups.