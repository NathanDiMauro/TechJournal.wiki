### Adding a new user
`useradd userName`

### Setting user password
`psswd userName`

### Adding a new group
`groupadd groupName`

### Lsiting directory permissions
`ls -ld directoryName`

### Listing a file's permissions
`ls -l fileName`

### Changing a file/directory's owner
`chown newOwner fileOrDirectoryName`

### Changing a file/directory's group
`chgrp newGroup fileOrDirectoryName`

### Changing a file/directory's permissions
`chmod newPermissions fileOrDirectoryName`
> permissions can be written in two forms
> 1. u+rwx g+rwx o-rwx
> 2. 770
> > Numbers equate to 4=read 2=write 1=exicute add for total for each section UserGroupOwner