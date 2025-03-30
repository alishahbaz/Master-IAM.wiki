# Configuring RBAC on a Linux Server

## Group and User Management

### Creating Groups
```sh
sudo groupadd finance
sudo groupadd engineering
```

### Creating Users
```sh
sudo adduser tuser1
# Follow prompts to set a password and user details

sudo adduser tuser2
# Follow prompts to set a password and user details
```

### Adding Users to Groups
```sh
sudo usermod -aG finance tuser1
sudo usermod -aG engineering tuser2
```

## Managing Permissions

### Creating Directories for Groups
```sh
mkdir -p /data/finance
mkdir -p /data/engineering
```

### Assigning Group Ownership
```sh
sudo chown root:finance /data/finance
sudo chown root:engineering /data/engineering
```

### Modifying Permissions

- `chmod 770`: Full access for owner and group, no access for others
```sh
sudo chmod 770 /data/finance
sudo chmod 770 /data/engineering
```

- `chmod 750`: Full access for owner, read/execute for group, no access for others
```sh
sudo chmod 750 /data/finance
```

### Checking Permissions
```sh
ls -ld /data/finance
ls -ld /data/engineering
```

## Advanced Access Control

### Installing ACL (Access Control List)
```sh
sudo apt install acl
```

### Setting ACL Permissions

- Assign read and execute permissions to engineering group
```sh
sudo setfacl -m g:engineering:rx /data/finance
```

### Checking ACL Permissions
```sh
getfacl /data/finance
```

## Summary
- Created user groups (`finance`, `engineering`).
- Added users (`tuser1`, `tuser2`) to respective groups.
- Assigned directory ownership and permissions using `chown` and `chmod`.
- Implemented advanced access controls with ACL (`setfacl`, `getfacl`).
